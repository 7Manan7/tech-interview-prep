# 💻 Classic Machine Coding Case Studies — Deep Dive

A master-level repository of functional scopes, class structures, architectural design patterns, concurrency controls, and production-ready Java implementations for all 20 high-frequency machine coding interview problems.

**Run an example (JDK 17+):** Copy the entire Java block for one case study into a file named after its public class. For example, save the Parking Lot block as `ParkingLotDemo.java` and run `java ParkingLotDemo.java` from that directory. Each block has a `main` method with sample data and prints its results without external dependencies.

---

## 📑 Table of Contents

1. [Booking & Slot Allocation](#1-booking--slot-allocation)
   - [1.1 Parking Lot System](#11-parking-lot-system)
   - [1.2 Movie Ticket Booking (BookMyShow)](#12-movie-ticket-booking-bookmyshow)
   - [1.3 Amazon Locker Management System](#13-amazon-locker-management-system)
   - [1.4 Car Rental System (Zoomcar / Hertz)](#14-car-rental-system)
2. [State & Workflow Machines](#2-state--workflow-machines)
   - [2.1 Vending Machine](#21-vending-machine)
   - [2.2 Elevator Control System](#22-elevator-control-system)
   - [2.3 ATM Cash Dispenser](#23-atm-cash-dispenser)
   - [2.4 Order Management System (OMS)](#24-order-management-system)
3. [Matching, Ledgers & Marketplaces](#3-matching-ledgers--marketplaces)
   - [3.1 Splitwise (Expense Sharing with Debt Simplification)](#31-splitwise)
   - [3.2 Ride-Sharing Service (Uber / Lyft)](#32-ride-sharing-service-uber--lyft)
   - [3.3 Food Delivery System (Swiggy / DoorDash)](#33-food-delivery-system)
   - [3.4 Inventory & Shopping Cart System](#34-inventory--shopping-cart-system)
4. [Board & Turn-Based Games](#4-board--turn-based-games)
   - [4.1 Snake and Ladder](#41-snake-and-ladder)
   - [4.2 Chess Game](#42-chess-game)
   - [4.3 Tic-Tac-Toe (N x N Scalable)](#43-tic-tac-toe)
5. [Core Backend Infrastructure](#5-core-backend-infrastructure)
   - [5.1 Thread-Safe LRU / LFU Cache with TTL](#51-thread-safe-lru--lfu-cache-with-ttl)
   - [5.2 Rate Limiter (Token Bucket & Sliding Window)](#52-rate-limiter)
   - [5.3 In-Memory Pub-Sub Broker](#53-in-memory-pub-sub-broker)
   - [5.4 Logger Framework](#54-logger-framework)
   - [5.5 Delayed Job Scheduler](#55-delayed-job-scheduler)

- [Implementation audit](#implementation-audit)
- [Java-specific terms](#java-glossary)

---

# 1. Booking & Slot Allocation

Focuses on: **Fine-grained resource locking**, **temporary reservations with TTL auto-expiration**, **dynamic pricing strategies**, and **inventory allocation algorithms**.

---

### 1.1 Parking Lot System

#### Problem Overview
Design an automated parking lot management system supporting:
- Multi-floor parking with diverse spot types (`MOTORCYCLE`, `COMPACT`, `LARGE`).
- Concurrent vehicle entry and exit at multiple physical gates without race conditions.
- Pluggable spot allocation algorithms (e.g., nearest to gate, first available).
- Dynamic pricing calculation based on vehicle type and duration.

#### Core Domain Model & Design Patterns
- **Patterns**: `Strategy` (Spot Allocation & Fee Calculation), `Factory` (Vehicle & Spot creation), `Singleton` (ParkingLot catalog).
- **Concurrency**: Lock-free atomic spot occupancy using `AtomicBoolean.compareAndSet(false, true)` to guarantee zero double-allocations under high concurrency.

#### Production-Ready Java Implementation

```java
import java.time.Duration;
import java.time.Instant;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicBoolean;

public class ParkingLotDemo {

    public static void main(String[] args) {
        ParkingLotService lot = new ParkingLotService(new NearestSpotStrategy(), new HourlyFeeStrategy());
        lot.addSpot(new ParkingSpot("F2-01", 2, VehicleType.CAR));
        lot.addSpot(new ParkingSpot("F1-01", 1, VehicleType.CAR));

        Vehicle car = new Vehicle("DEMO-123", VehicleType.CAR);
        ParkingTicket ticket = lot.parkVehicle(car);
        System.out.println("Parked plate: " + lot.parkedVehicle(ticket.spotId()).orElseThrow().licensePlate());
        CATALOG.addSpot(new ParkingSpot("FIRST", 2, VehicleType.CAR));
        CATALOG.addSpot(new ParkingSpot("SECOND", 1, VehicleType.CAR));
        Vehicle catalogCar = new Vehicle("DEMO-456", VehicleType.CAR);
        System.out.println("Catalog first available: " + CATALOG.parkVehicle(catalogCar).spotId());
        System.out.println("Assigned spot: " + ticket.spotId());
        System.out.printf("Exit fee: %.2f%n", lot.exitVehicle(ticket.ticketId(), car.type()));
    }

    public static final ParkingLotService CATALOG =
        new ParkingLotService(new FirstAvailableStrategy(), new HourlyFeeStrategy());

    public static class FirstAvailableStrategy implements ParkingStrategy {
        public Optional<ParkingSpot> findSpot(List<ParkingSpot> spots, Vehicle vehicle) {
            return spots.stream().filter(s -> s.getSupportedType() == vehicle.type() && s.isAvailable()).findFirst();
        }
    }

    public enum VehicleType { MOTORCYCLE, CAR, TRUCK }

    public record Vehicle(String licensePlate, VehicleType type) {}

    public static class ParkingSpot {
        private final String spotId;
        private final int floorNumber;
        private final VehicleType supportedType;
        private final AtomicBoolean occupied = new AtomicBoolean(false);
        private volatile Vehicle currentVehicle;

        public ParkingSpot(String spotId, int floorNumber, VehicleType supportedType) {
            this.spotId = spotId;
            this.floorNumber = floorNumber;
            this.supportedType = supportedType;
        }

        public boolean tryOccupy(Vehicle vehicle) {
            if (vehicle.type() != this.supportedType) return false;
            if (occupied.compareAndSet(false, true)) {
                this.currentVehicle = vehicle;
                return true;
            }
            return false;
        }

        public void vacate() {
            this.currentVehicle = null;
            this.occupied.set(false);
        }

        public boolean isAvailable() { return !occupied.get(); }
        public String getSpotId() { return spotId; }
        public VehicleType getSupportedType() { return supportedType; }
        public int getFloorNumber() { return floorNumber; }
    }

    public record ParkingTicket(String ticketId, String spotId, String licensePlate, Instant entryTime) {}

    public interface ParkingStrategy {
        Optional<ParkingSpot> findSpot(List<ParkingSpot> spots, Vehicle vehicle);
    }

    public static class NearestSpotStrategy implements ParkingStrategy {
        @Override
        public Optional<ParkingSpot> findSpot(List<ParkingSpot> spots, Vehicle vehicle) {
            return spots.stream()
                .filter(s -> s.getSupportedType() == vehicle.type() && s.isAvailable())
                .sorted(Comparator.comparingInt(ParkingSpot::getFloorNumber))
                .findFirst();
        }
    }

    public interface FeeStrategy {
        double calculateFee(VehicleType type, Duration duration);
    }

    public static class HourlyFeeStrategy implements FeeStrategy {
        private static final Map<VehicleType, Double> RATES = Map.of(
            VehicleType.MOTORCYCLE, 10.0,
            VehicleType.CAR, 25.0,
            VehicleType.TRUCK, 50.0
        );

        @Override
        public double calculateFee(VehicleType type, Duration duration) {
            long hours = Math.max(1, (long) Math.ceil(duration.toMinutes() / 60.0));
            return hours * RATES.getOrDefault(type, 20.0);
        }
    }

    public static class ParkingLotService {
        private final List<ParkingSpot> spots = new CopyOnWriteArrayList<>();
        private final Map<String, ParkingTicket> activeTickets = new ConcurrentHashMap<>();
        private final Map<String, ParkingSpot> spotIndex = new ConcurrentHashMap<>();
        private final ParkingStrategy parkingStrategy;
        private final FeeStrategy feeStrategy;

        public ParkingLotService(ParkingStrategy parkingStrategy, FeeStrategy feeStrategy) {
            this.parkingStrategy = parkingStrategy;
            this.feeStrategy = feeStrategy;
        }

        public void addSpot(ParkingSpot spot) {
            spots.add(spot);
            spotIndex.put(spot.getSpotId(), spot);
        }

        public ParkingTicket parkVehicle(Vehicle vehicle) {
            Optional<ParkingSpot> spotOpt = parkingStrategy.findSpot(spots, vehicle);
            if (spotOpt.isEmpty() || !spotOpt.get().tryOccupy(vehicle)) {
                throw new IllegalStateException("No available spot for vehicle: " + vehicle.licensePlate());
            }

            ParkingSpot spot = spotOpt.get();
            String ticketId = "TKT-" + UUID.randomUUID().toString().substring(0, 8);
            ParkingTicket ticket = new ParkingTicket(ticketId, spot.getSpotId(), vehicle.licensePlate(), Instant.now());
            activeTickets.put(ticketId, ticket);
            return ticket;
        }

        public Optional<Vehicle> parkedVehicle(String spotId) {
            return Optional.ofNullable(spotIndex.get(spotId)).map(spot -> spot.currentVehicle);
        }

        public double exitVehicle(String ticketId, VehicleType type) {
            ParkingTicket ticket = activeTickets.remove(ticketId);
            if (ticket == null) throw new IllegalArgumentException("Invalid ticket ID: " + ticketId);

            ParkingSpot spot = spotIndex.get(ticket.spotId());
            if (spot != null) spot.vacate();

            Duration duration = Duration.between(ticket.entryTime(), Instant.now());
            return feeStrategy.calculateFee(type, duration);
        }
    }
}
```

#### Output

```text
Parked plate: DEMO-123
Catalog first available: FIRST
Assigned spot: F1-01
Exit fee: 25.00
```

The exit fee depends on elapsed parking time; this run charged the minimum hourly fee.

#### What the Parking Lot methods do

- `ParkingLotDemo.main(args)` compares nearest-floor parking with the singleton `CATALOG`, which uses `FirstAvailableStrategy`, and prints the parked vehicle's plate.
- `VehicleType`, `Vehicle`, and `ParkingTicket` represent the compatibility category, the vehicle, and the ticket respectively. `ParkingSpot.tryOccupy()` checks type and claims the spot with compare-and-set; `vacate()` clears the vehicle and frees the spot. Spot getters expose identity, floor, type, and availability.
- `ParkingStrategy.findSpot()` selects a candidate without claiming it. `NearestSpotStrategy` chooses the lowest compatible floor; `FirstAvailableStrategy` chooses the first compatible open spot in registration order. `FeeStrategy.calculateFee()` is implemented by `HourlyFeeStrategy` with vehicle-specific rates and a one-hour minimum.
- `ParkingLotService.addSpot()` updates the list and index. `parkVehicle()` claims a spot and issues a ticket; `parkedVehicle()` reads the spot's current vehicle. `exitVehicle()` consumes the ticket, frees the spot, and prices the stay. A candidate lost to a concurrent caller is not retried.

---

### 1.2 Movie Ticket Booking (BookMyShow)

#### Problem Overview
Design a distributed movie ticket booking system handling:
- High concurrency during blockbuster opening sales where thousands contest the same seat.
- **Temporary Seat Locking (TTL)**: When user initiates checkout, reserve seats for 5–10 minutes.
- Automatic release on expiration without deadlocks or double-allocation.
- Atomic multi-seat reservation (all requested seats or none).

#### Core Domain Model & Design Patterns
- **Patterns**: `State` (Seat status: `AVAILABLE`, `TEMPORARILY_LOCKED`, `BOOKED`), `Strategy` (Dynamic seat pricing by tier: Silver, Gold, Platinum).
- **Concurrency**: Fine-grained keyed locks per seat using `ConcurrentHashMap<String, LockMetadata>`. Uses atomic check-and-reserve across all seats in the batch with rollback on partial failure.

#### Production-Ready Java Implementation

```java
import java.time.Duration;
import java.time.Instant;
import java.util.*;
import java.util.concurrent.*;

public class BookMyShowDemo {

    public static void main(String[] args) {
        try (BookingService booking = new BookingService(Duration.ofMinutes(10))) {
            runBooking(booking);
        }
        try (BookingService booking = new BookingService(Duration.ZERO)) {
            booking.registerShow("PREVIEW", List.of(new Seat("P1", 1, 1, SeatType.PLATINUM)));
            System.out.println("Platinum seat quote: " + booking.quote("PREVIEW", List.of("P1")));
            booking.selectSeats("PREVIEW", List.of("P1"), "user-1");
            System.out.println("Background holds removed: " + booking.expired.get(5, TimeUnit.SECONDS));
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException(e);
        } catch (ExecutionException | TimeoutException e) {
            throw new IllegalStateException(e);
        }
    }

    private static void runBooking(BookingService booking) {
        String showId = "SHOW-1";
        booking.registerShow(showId, List.of(new Seat("A1", 1, 1, SeatType.SILVER),
            new Seat("A2", 1, 2, SeatType.GOLD), new Seat("A3", 1, 3, SeatType.PLATINUM)));
        List<String> seats = List.of("A1", "A2");
            System.out.println("Silver + Gold quote: " + booking.quote(showId, seats));
        System.out.println("Available seat: " + booking.status(showId, "A1"));
        booking.fund("user-1", 40);

        boolean reserved = booking.selectSeats(showId, seats, "user-1");
        System.out.println("Reserved " + seats + ": " + reserved);
        if (reserved) {
            System.out.println("Held seat: " + booking.status(showId, "A1"));
            try {
                booking.checkout(showId, seats, "user-1", 1);
            } catch (IllegalArgumentException e) {
                System.out.println(e.getMessage());
            }
            System.out.println("Conflicting reservation accepted: "
                + booking.selectSeats(showId, List.of("A2", "A3"), "user-2"));
            System.out.println("Booking confirmed: " + booking.checkout(showId, seats, "user-1", 30.00));
            System.out.println("Confirmed seat: " + booking.status(showId, "A1"));
            System.out.println("Wallet balance: " + booking.balance("user-1"));
        }
    }

    public enum SeatType {
        SILVER(10), GOLD(20), PLATINUM(30);
        private final int price;
        SeatType(int price) { this.price = price; }
    }
    public enum SeatStatus { AVAILABLE, TEMPORARILY_LOCKED, BOOKED }

    public record Seat(String seatId, int row, int col, SeatType type) {}

    public record LockMetadata(String lockedByUserId, Instant expiresAt) {
        public boolean isExpired() {
            return Instant.now().isAfter(expiresAt);
        }
    }

    public static class SeatLockManager {
        private final ConcurrentHashMap<String, LockMetadata> seatLocks = new ConcurrentHashMap<>();
        private final Set<String> permanentlyBookedSeats = ConcurrentHashMap.newKeySet();

        /**
         * Atomically attempts to lock a batch of seats. If ANY seat is locked or booked,
         * aborts the operation and acquires nothing.
         */
        public synchronized boolean acquireSeats(String showId, List<String> seatIds, String userId, Duration ttl) {
            // Step 1: Validate none of the requested seats are permanently booked or actively locked
            for (String seatId : seatIds) {
                String key = showKey(showId, seatId);
                if (permanentlyBookedSeats.contains(key)) return false;

                LockMetadata lock = seatLocks.get(key);
                if (lock != null && !lock.isExpired() && !lock.lockedByUserId().equals(userId)) {
                    return false; // Actively locked by another user
                }
            }

            // Step 2: Acquire locks for all seats
            Instant expiry = Instant.now().plus(ttl);
            for (String seatId : seatIds) {
                String key = showKey(showId, seatId);
                seatLocks.put(key, new LockMetadata(userId, expiry));
            }
            return true;
        }

        public synchronized boolean confirmBooking(String showId, List<String> seatIds, String userId) {
            // Verify caller owns active locks on all seats
            for (String seatId : seatIds) {
                String key = showKey(showId, seatId);
                LockMetadata lock = seatLocks.get(key);
                if (lock == null || lock.isExpired() || !lock.lockedByUserId().equals(userId)) {
                    return false;
                }
            }

            // Transition from temporarily locked to permanently booked
            for (String seatId : seatIds) {
                String key = showKey(showId, seatId);
                seatLocks.remove(key);
                permanentlyBookedSeats.add(key);
            }
            return true;
        }

        public synchronized void releaseSeats(String showId, List<String> seatIds, String userId) {
            for (String seatId : seatIds) {
                String key = showKey(showId, seatId);
                LockMetadata lock = seatLocks.get(key);
                if (lock != null && lock.lockedByUserId().equals(userId)) {
                    seatLocks.remove(key);
                }
            }
        }

        public synchronized int removeExpired() {
            int before = seatLocks.size();
            seatLocks.values().removeIf(LockMetadata::isExpired);
            return before - seatLocks.size();
        }

        public synchronized SeatStatus status(String showId, String seatId) {
            String key = showKey(showId, seatId);
            if (permanentlyBookedSeats.contains(key)) return SeatStatus.BOOKED;
            LockMetadata lock = seatLocks.get(key);
            return lock != null && !lock.isExpired() ? SeatStatus.TEMPORARILY_LOCKED : SeatStatus.AVAILABLE;
        }

        private String showKey(String showId, String seatId) {
            return showId + ":" + seatId;
        }
    }

    public static class BookingService implements AutoCloseable {
        private final SeatLockManager lockManager = new SeatLockManager();
        private final Duration lockTtl;
        private final Map<String, Map<String, Seat>> shows = new ConcurrentHashMap<>();
        private final Map<String, Integer> wallets = new HashMap<>();
        private final ScheduledExecutorService cleaner = Executors.newSingleThreadScheduledExecutor();
        private final CompletableFuture<Integer> expired = new CompletableFuture<>();

        public BookingService(Duration lockTtl) {
            this.lockTtl = lockTtl;
            cleaner.scheduleWithFixedDelay(() -> {
                int removed = lockManager.removeExpired();
                if (removed > 0) expired.complete(removed);
            }, 25, 25, TimeUnit.MILLISECONDS);
        }

        public void registerShow(String showId, List<Seat> seats) {
            Map<String, Seat> catalog = new HashMap<>();
            for (Seat seat : seats) {
                if (catalog.putIfAbsent(seat.seatId(), seat) != null) throw new IllegalArgumentException("Duplicate seat.");
            }
            if (shows.putIfAbsent(showId, Map.copyOf(catalog)) != null) throw new IllegalArgumentException("Duplicate show.");
        }

        public int quote(String showId, List<String> seatIds) {
            Map<String, Seat> seats = shows.getOrDefault(showId, Map.of());
            if (seatIds.isEmpty() || new HashSet<>(seatIds).size() != seatIds.size() || !seats.keySet().containsAll(seatIds)) {
                throw new IllegalArgumentException("Select distinct seats registered for this show.");
            }
            return seatIds.stream().mapToInt(id -> seats.get(id).type().price).sum();
        }

        public SeatStatus status(String showId, String seatId) {
            quote(showId, List.of(seatId));
            return lockManager.status(showId, seatId);
        }

        @Override public void close() { cleaner.shutdownNow(); }

        public boolean selectSeats(String showId, List<String> seatIds, String userId) {
            quote(showId, seatIds);
            return lockManager.acquireSeats(showId, seatIds, userId, lockTtl);
        }

        public synchronized void fund(String userId, int amount) {
            if (amount <= 0) throw new IllegalArgumentException("Funding must be positive.");
            wallets.merge(userId, amount, Math::addExact);
        }

        public synchronized int balance(String userId) { return wallets.getOrDefault(userId, 0); }

        public synchronized String checkout(String showId, List<String> seatIds, String userId, double paymentAmount) {
            int price = quote(showId, seatIds);
            if (paymentAmount != price) {
                throw new IllegalArgumentException("Payment must match the seat quote.");
            }
            int balance = balance(userId);
            if (balance < price) throw new IllegalStateException("Insufficient wallet balance.");
            boolean confirmed = lockManager.confirmBooking(showId, seatIds, userId);
            if (!confirmed) {
                throw new IllegalStateException("Seat reservation expired or unavailable.");
            }
            wallets.put(userId, balance - price);
            return "BKG-" + UUID.randomUUID().toString().substring(0, 8);
        }
    }
}
```

#### Output

```text
Silver + Gold quote: 30
Available seat: AVAILABLE
Reserved [A1, A2]: true
Held seat: TEMPORARILY_LOCKED
Payment must match the seat quote.
Conflicting reservation accepted: false
Booking confirmed: BKG-c9ed9530
Confirmed seat: BOOKED
Wallet balance: 10
Platinum seat quote: 30
Background holds removed: 1
```

The booking ID is randomly generated and changes between runs.

#### What the BookMyShow methods do

- `BookMyShowDemo.main(args)` exercises available, held, and booked status, rejects a conflicting hold and incorrect payment, checks the wallet debit, and waits for a short-lived hold to be removed by the background worker.
- `Seat` stores the seat identifier and coordinates with a `SeatType` price; `SeatStatus` distinguishes available, held, and booked. `LockMetadata.isExpired()` compares the hold deadline with the clock.
- `SeatLockManager.acquireSeats()`, `confirmBooking()`, and `releaseSeats()` act on whole batches under the manager lock; `showKey()` scopes a seat to its show. `status()` derives state from the managed collections. `removeExpired()` physically removes expired holds under that same lock.
- `BookingService.registerShow()` creates a seat catalog; `quote()` validates distinct registered seats and sums their tier prices. `selectSeats()` requests a hold and `status()` validates and exposes the manager's state. `fund()` and `balance()` manage demo wallets. Synchronized `checkout()` validates the quote and balance, confirms the hold, and debits only a successful booking. `close()` stops the cleanup executor.

---

### 1.3 Amazon Locker Management System

#### Problem Overview
Design an automated parcel locker network (e.g., Amazon Locker, InPost) that manages:
- Compartments of multiple physical sizes (`SMALL`, `MEDIUM`, `LARGE`, `XLARGE`).
- Package dimension mapping ensuring a package is allocated to the smallest compartment that safely accommodates it.
- Delivery deposit, generating an immutable, cryptographic 6-digit PIN/OTP code with 72-hour customer pickup window.
- Automatic return-to-depot flow when user pickup TTL expires.

#### Core Domain Model & Design Patterns
- **Patterns**: `Strategy` (Best-Fit Compartment Allocation), `Observer` (Customer delivery SMS & pickup expiry notifications).
- **Extensibility**: Compartment size matching uses rank-based comparison (`SMALL(1) <= MEDIUM(2) <= LARGE(3) <= XLARGE(4)`).

#### Production-Ready Java Implementation

```java
import java.security.SecureRandom;
import java.time.Duration;
import java.time.Instant;
import java.util.*;
import java.util.concurrent.*;

public class AmazonLockerDemo {

    public static void main(String[] args) {
        try (LockerService lockers = new LockerService()) {
            runDemo(lockers);
        }
    }

    private static void runDemo(LockerService lockers) {
        lockers.addListener((ticket, returned) ->
            System.out.println((returned ? "Returned to depot: " : "Deposited: ") + ticket.packageId()));
        lockers.registerCompartment(new Compartment("L1", LockerSize.LARGE));
        Compartment medium = new Compartment("M1", LockerSize.MEDIUM);
        lockers.registerCompartment(medium);
        medium.setMaintenance(true);
        System.out.println("Compartment status: " + medium.getStatus());
        medium.setMaintenance(false);

        LockerTicket ticket = lockers.deposit("PKG-1", LockerSize.MEDIUM);
        System.out.println("Assigned compartment: " + ticket.compartmentId());
        System.out.println("Picked up package: " + lockers.pickup(ticket.otpCode()));
        lockers.deposit("PKG-2", LockerSize.MEDIUM, Duration.ZERO);
        System.out.println("Depot queue: " + lockers.awaitReturn());
    }

    public enum LockerSize {
        SMALL(1), MEDIUM(2), LARGE(3), XLARGE(4);

        private final int capacityRank;
        LockerSize(int rank) { this.capacityRank = rank; }

        public boolean canFit(LockerSize packageSize) {
            return this.capacityRank >= packageSize.capacityRank;
        }
    }

    public enum CompartmentStatus { AVAILABLE, OCCUPIED, MAINTENANCE }

    public static class Compartment {
        private final String compartmentId;
        private final LockerSize size;
        private volatile CompartmentStatus status = CompartmentStatus.AVAILABLE;
        private volatile String currentPackageId;

        public Compartment(String id, LockerSize size) {
            this.compartmentId = id;
            this.size = size;
        }

        public synchronized boolean depositPackage(String packageId) {
            if (status != CompartmentStatus.AVAILABLE) return false;
            this.currentPackageId = packageId;
            this.status = CompartmentStatus.OCCUPIED;
            return true;
        }

        public synchronized String retrievePackage() {
            if (status != CompartmentStatus.OCCUPIED) return null;
            String pkg = this.currentPackageId;
            this.currentPackageId = null;
            this.status = CompartmentStatus.AVAILABLE;
            return pkg;
        }

        public synchronized void setMaintenance(boolean maintenance) {
            if (status == CompartmentStatus.OCCUPIED) throw new IllegalStateException("Compartment occupied.");
            status = maintenance ? CompartmentStatus.MAINTENANCE : CompartmentStatus.AVAILABLE;
        }

        public String getCompartmentId() { return compartmentId; }
        public LockerSize getSize() { return size; }
        public CompartmentStatus getStatus() { return status; }
    }

    public record LockerTicket(
        String ticketId,
        String compartmentId,
        String packageId,
        String otpCode,
        Instant expiresAt
    ) {
        public boolean isExpired() { return Instant.now().isAfter(expiresAt); }
    }

    public interface LockerListener {
        void onEvent(LockerTicket ticket, boolean returned);
    }

    public static class LockerService implements AutoCloseable {
        private final List<LockerListener> listeners = new CopyOnWriteArrayList<>();
        private final ScheduledExecutorService returns = Executors.newSingleThreadScheduledExecutor();
        private final BlockingQueue<String> depot = new LinkedBlockingQueue<>();

        public void addListener(LockerListener listener) { listeners.add(listener); }

        public String awaitReturn() {
            try {
                String parcel = depot.poll(5, TimeUnit.SECONDS);
                if (parcel == null) throw new IllegalStateException("Depot return timed out.");
                return parcel;
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                throw new IllegalStateException(e);
            }
        }

        @Override public void close() { returns.shutdownNow(); }
        private final List<Compartment> compartments = new CopyOnWriteArrayList<>();
        private final Map<String, LockerTicket> activeByOtp = new ConcurrentHashMap<>();
        private final SecureRandom random = new SecureRandom();

        public void registerCompartment(Compartment compartment) {
            compartments.add(compartment);
        }

        public LockerTicket deposit(String packageId, LockerSize packageSize) {
            return deposit(packageId, packageSize, Duration.ofDays(3));
        }

        public synchronized LockerTicket deposit(String packageId, LockerSize packageSize, Duration window) {
            // Find smallest available compartment that accommodates packageSize
            Compartment target = compartments.stream()
                .filter(c -> c.getStatus() == CompartmentStatus.AVAILABLE && c.getSize().canFit(packageSize))
                .min(Comparator.comparing(Compartment::getSize))
                .orElseThrow(() -> new IllegalStateException("No compartment available for size: " + packageSize));

            if (!target.depositPackage(packageId)) throw new IllegalStateException("Compartment unavailable.");

            String otp;
            do {
                otp = String.format("%06d", random.nextInt(1_000_000));
            } while (activeByOtp.containsKey(otp));
            Instant expiry = Instant.now().plus(window);
            String ticketId = "LCK-" + UUID.randomUUID().toString().substring(0, 8);

            LockerTicket ticket = new LockerTicket(ticketId, target.getCompartmentId(), packageId, otp, expiry);
            activeByOtp.put(otp, ticket);
            returns.schedule(() -> returnToDepot(ticket, target), window.toNanos(), TimeUnit.NANOSECONDS);
            for (LockerListener listener : listeners) listener.onEvent(ticket, false);
            return ticket;
        }

        private synchronized void returnToDepot(LockerTicket ticket, Compartment compartment) {
            if (!activeByOtp.remove(ticket.otpCode(), ticket)) return;
            String parcel = compartment.retrievePackage();
            try {
                for (LockerListener listener : listeners) listener.onEvent(ticket, true);
            } finally {
                depot.add(parcel);
            }
        }

        public synchronized String pickup(String otp) {
            LockerTicket ticket = activeByOtp.get(otp);
            if (ticket == null) throw new IllegalArgumentException("Invalid OTP code.");
            if (ticket.isExpired()) {
                throw new IllegalStateException("Pickup window expired. Package scheduled for return to warehouse.");
            }

            Compartment comp = compartments.stream()
                .filter(c -> c.getCompartmentId().equals(ticket.compartmentId()))
                .findFirst()
                .orElseThrow();

            activeByOtp.remove(otp);
            return comp.retrievePackage();
        }
    }
}
```

#### Output

```text
Compartment status: MAINTENANCE
Deposited: PKG-1
Assigned compartment: M1
Picked up package: PKG-1
Deposited: PKG-2
Returned to depot: PKG-2
Depot queue: PKG-2
```

#### What the Amazon Locker methods do

- `AmazonLockerDemo.main(args)` toggles maintenance, picks up one parcel, and waits for another to expire and enter the simulated depot queue.
- `LockerSize.canFit()` compares ranked sizes. `CompartmentStatus` distinguishes available, occupied, and maintenance. `Compartment.depositPackage()` and `retrievePackage()` lock the compartment while changing occupancy; `setMaintenance()` cannot take an occupied compartment out of service. The getters expose ID, size, and current status.
- `LockerTicket` carries the assigned compartment, parcel ID, pickup code, and deadline. `isExpired()` checks that deadline.
- `LockerService.registerCompartment()` and `addListener()` register compartments and callbacks. `deposit()` chooses the best fit, issues a code, schedules a return, and calls `LockerListener.onEvent()`; the default window is three days. `pickup()` and `returnToDepot()` share the service lock so only one can consume the ticket. `awaitReturn()` reads a parcel ID from the simulated depot queue; `close()` stops the worker.

---

### 1.4 Car Rental System (Zoomcar / Hertz)

#### Problem Overview
Design an enterprise car rental management platform supporting:
- Vehicle inventory categorized by segment (`SEDAN`, `SUV`, `HATCHBACK`, `LUXURY`).
- Flexible dynamic pricing with stackable add-ons (Base Rental, Full Insurance Coverage, GPS Navigation, Roadside Assistance, Child Safety Seat).
- Vehicle lifecycle state transitions (`AVAILABLE`, `RESERVED`, `RENTED`, `UNDER_MAINTENANCE`).
- Overlap-free reservation date scheduling.

#### Core Domain Model & Design Patterns
- **Patterns**: `Decorator` pattern to dynamically compose price add-ons cleanly without exploding inheritance hierarchies; `State` pattern to prevent illegal lifecycle transitions.

#### Production-Ready Java Implementation

```java
import java.time.LocalDate;
import java.time.temporal.ChronoUnit;
import java.util.*;

public class CarRentalDemo {

    public static void main(String[] args) {
        Vehicle car = new Vehicle("CAR-1", "Demo Sedan", VehicleType.SEDAN);
        RentalPackage pkg = new RoadsideAddon(new ChildSeatAddon(new GpsAddon(new InsuranceAddon(new BaseRental(car.getType())))));
        LocalDate start = LocalDate.of(2026, 7, 1);
        RentalService rentals = new RentalService();
        Reservation reservation = rentals.reserve(car, "customer-1", start, start.plusDays(3), pkg);
        try {
            rentals.reserve(car, "customer-2", start.plusDays(2), start.plusDays(4), pkg);
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
        rentals.reserve(car, "customer-2", start.plusDays(3), start.plusDays(4), pkg);
        rentals.pickUp(car, reservation, start);
        System.out.println(car.getModel() + " status: " + car.getStatus());
        car.updateStatus(VehicleStatus.AVAILABLE);
        car.updateStatus(VehicleStatus.MAINTENANCE);
        System.out.println("After return: " + car.getStatus());
        car.updateStatus(VehicleStatus.AVAILABLE);

        System.out.println("Reserved " + reservation.vehicleId() + ": " + pkg.getDescription());
        System.out.printf("Three-day total: %.2f%n", reservation.totalCost());
    }

    public enum VehicleType { HATCHBACK, SEDAN, SUV, LUXURY }
    public enum VehicleStatus { AVAILABLE, RESERVED, RENTED, MAINTENANCE }

    public static class Vehicle {
        private final String vehicleId;
        private final String model;
        private final VehicleType type;
        private VehicleStatus status = VehicleStatus.AVAILABLE;

        public Vehicle(String vehicleId, String model, VehicleType type) {
            this.vehicleId = vehicleId;
            this.model = model;
            this.type = type;
        }

        public synchronized void updateStatus(VehicleStatus newStatus) {
            boolean allowed = switch (status) {
                case AVAILABLE -> newStatus == VehicleStatus.RESERVED || newStatus == VehicleStatus.MAINTENANCE;
                case RESERVED -> newStatus == VehicleStatus.RENTED || newStatus == VehicleStatus.AVAILABLE;
                case RENTED, MAINTENANCE -> newStatus == VehicleStatus.AVAILABLE;
            };
            if (!allowed) throw new IllegalStateException("Invalid vehicle status transition.");
            this.status = newStatus;
        }

        public String getVehicleId() { return vehicleId; }
        public VehicleType getType() { return type; }
        public String getModel() { return model; }
        public synchronized VehicleStatus getStatus() { return status; }
    }

    // Decorator Pattern for Stackable Add-on Pricing
    public interface RentalPackage {
        double getCostPerDay();
        String getDescription();
    }

    public static class BaseRental implements RentalPackage {
        private final VehicleType vehicleType;

        public BaseRental(VehicleType vehicleType) {
            this.vehicleType = vehicleType;
        }

        @Override
        public double getCostPerDay() {
            return switch (vehicleType) {
                case HATCHBACK -> 35.0;
                case SEDAN -> 50.0;
                case SUV -> 80.0;
                case LUXURY -> 150.0;
            };
        }

        @Override
        public String getDescription() {
            return vehicleType + " Base Rental";
        }
    }

    public static abstract class RentalAddonDecorator implements RentalPackage {
        protected final RentalPackage wrapped;
        public RentalAddonDecorator(RentalPackage wrapped) { this.wrapped = wrapped; }
    }

    public static class InsuranceAddon extends RentalAddonDecorator {
        public InsuranceAddon(RentalPackage wrapped) { super(wrapped); }
        @Override public double getCostPerDay() { return wrapped.getCostPerDay() + 15.0; }
        @Override public String getDescription() { return wrapped.getDescription() + " + Full Insurance"; }
    }

    public static class GpsAddon extends RentalAddonDecorator {
        public GpsAddon(RentalPackage wrapped) { super(wrapped); }
        @Override public double getCostPerDay() { return wrapped.getCostPerDay() + 5.0; }
        @Override public String getDescription() { return wrapped.getDescription() + " + GPS Navigation"; }
    }

    public static class ChildSeatAddon extends RentalAddonDecorator {
        public ChildSeatAddon(RentalPackage wrapped) { super(wrapped); }
        @Override public double getCostPerDay() { return wrapped.getCostPerDay() + 8.0; }
        @Override public String getDescription() { return wrapped.getDescription() + " + Child Safety Seat"; }
    }

    public static class RoadsideAddon extends RentalAddonDecorator {
        public RoadsideAddon(RentalPackage wrapped) { super(wrapped); }
        @Override public double getCostPerDay() { return wrapped.getCostPerDay() + 7.0; }
        @Override public String getDescription() { return wrapped.getDescription() + " + Roadside Assistance"; }
    }

    public record Reservation(
        String reservationId,
        String vehicleId,
        String customerId,
        LocalDate startDate,
        LocalDate endDate,
        RentalPackage rentalPackage,
        double totalCost
    ) {}

    public static class RentalService {
        private final Map<String, List<Reservation>> calendar = new HashMap<>();

        public synchronized void pickUp(Vehicle vehicle, Reservation reservation, LocalDate date) {
            if (!calendar.getOrDefault(vehicle.getVehicleId(), List.of()).contains(reservation)
                    || date.isBefore(reservation.startDate()) || !date.isBefore(reservation.endDate())) {
                throw new IllegalArgumentException("No reservation for this pickup date.");
            }
            synchronized (vehicle) {
                vehicle.updateStatus(VehicleStatus.RESERVED);
                vehicle.updateStatus(VehicleStatus.RENTED);
            }
        }

        public synchronized Reservation reserve(Vehicle vehicle, String customerId, LocalDate start, LocalDate end, RentalPackage pkg) {
            if (vehicle.getStatus() == VehicleStatus.MAINTENANCE) {
                throw new IllegalStateException("Vehicle " + vehicle.getVehicleId() + " is currently unavailable.");
            }
            long days = ChronoUnit.DAYS.between(start, end);
            if (days <= 0) throw new IllegalArgumentException("Reservation duration must be at least 1 day.");

            double totalCost = days * pkg.getCostPerDay();
            List<Reservation> reservations = calendar.computeIfAbsent(vehicle.getVehicleId(), ignored -> new ArrayList<>());
            if (reservations.stream().anyMatch(r -> start.isBefore(r.endDate()) && r.startDate().isBefore(end))) {
                throw new IllegalStateException("Reservation dates overlap.");
            }
            Reservation reservation = new Reservation(
                "RES-" + UUID.randomUUID().toString().substring(0, 8),
                vehicle.getVehicleId(),
                customerId,
                start,
                end,
                pkg,
                totalCost
            );
            reservations.add(reservation);
            return reservation;
        }
    }
}
```

#### Output

```text
Reservation dates overlap.
Demo Sedan status: RENTED
After return: MAINTENANCE
Reserved CAR-1: SEDAN Base Rental + Full Insurance + GPS Navigation + Child Safety Seat + Roadside Assistance
Three-day total: 255.00
```

#### What the Car Rental methods do

- `CarRentalDemo.main(args)` builds a package with insurance, GPS, child seat, and roadside assistance; rejects overlapping dates; accepts adjacent dates; and exercises pickup, return, and maintenance.
- `VehicleType` categorizes inventory and `VehicleStatus` describes its current lifecycle. `Vehicle.getVehicleId()`, `getModel()`, `getType()`, and `getStatus()` expose vehicle details. Synchronized `updateStatus()` rejects invalid lifecycle transitions.
- `RentalPackage` defines `getCostPerDay()` and `getDescription()`. `BaseRental` supplies the tier rate. `RentalAddonDecorator` wraps a package, and `InsuranceAddon`, `GpsAddon`, `ChildSeatAddon`, and `RoadsideAddon` extend both its description and daily price.
- `Reservation` records the rental ID, vehicle, customer, dates, package, and total. Synchronized `RentalService.reserve()` validates dates and prevents overlaps for the same vehicle. `pickUp()` checks the reservation and date, then locks the vehicle while moving it to `RENTED`.

---

# 2. State & Workflow Machines

Focuses on: **Formal State Machines (FSM)**, **Chain of Responsibility**, **event-driven lifecycle progression**, and **multi-agent dispatching algorithms**.

---

### 2.1 Vending Machine

#### Problem Overview
Design a coin-operated vending machine managing:
- Multiple item shelves with codes, prices, and stock inventory.
- State transitions: `Idle` → `HasCoin` → `Dispensing` → `SoldOut`.
- Coin insertions, selection validation, coin return/cancellation at any point before dispensing, and exact change calculation.

#### Core Domain Model & Design Patterns
- **Patterns**: `State` pattern encapsulating state-dependent operations into discrete classes (`IdleState`, `HasCoinState`, `DispensingState`, `SoldOutState`). Prevents monolithic nested `if-else` / `switch` structures.

#### Production-Ready Java Implementation

```java
import java.util.*;

public class VendingMachineDemo {

    public static void main(String[] args) {
        VendingMachine machine = new VendingMachine();
        machine.getInventory().addItem(new Item("A1", "Granola bar", 40), 1);
        machine.insertCoin(Coin.QUARTER);
        machine.insertCoin(Coin.QUARTER);
        machine.selectItem("A1");

        System.out.println("Machine state: " + machine.state.getClass().getSimpleName());
        try {
            machine.insertCoin(Coin.DIME);
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
        machine.restock(new Item("A1", "Granola bar", 40), 1);
        machine.insertCoin(Coin.DIME);
        System.out.println("Refunded coins: " + machine.refund());
    }

    public enum Coin {
        PENNY(1), NICKEL(5), DIME(10), QUARTER(25);
        private final int valueInCents;
        Coin(int value) { this.valueInCents = value; }
        public int getValue() { return valueInCents; }
    }

    public record Item(String code, String name, int priceInCents) {}

    public static class Inventory {
        private final Map<String, Item> items = new HashMap<>();
        private final Map<String, Integer> counts = new HashMap<>();

        public void addItem(Item item, int count) {
            items.put(item.code(), item);
            counts.put(item.code(), count);
        }

        public Item getItem(String code) { return items.get(code); }
        public boolean hasStock(String code) { return counts.getOrDefault(code, 0) > 0; }
        public boolean hasAnyStock() { return counts.values().stream().anyMatch(count -> count > 0); }
        public void deductStock(String code) { counts.put(code, counts.get(code) - 1); }
    }

    public interface VendingState {
        void insertCoin(VendingMachine machine, Coin coin);
        void selectItem(VendingMachine machine, String itemCode);
        void dispense(VendingMachine machine);
        List<Coin> refund(VendingMachine machine);
    }

    public static class IdleState implements VendingState {
        @Override
        public void insertCoin(VendingMachine machine, Coin coin) {
            machine.addBalance(coin.getValue());
            machine.setState(new HasCoinState());
        }
        @Override public void selectItem(VendingMachine m, String code) {
            throw new IllegalStateException("Insert coins before selecting an item.");
        }
        @Override public void dispense(VendingMachine m) {
            throw new IllegalStateException("No active transaction.");
        }
        @Override public List<Coin> refund(VendingMachine m) {
            return Collections.emptyList();
        }
    }

    public static class HasCoinState implements VendingState {
        @Override
        public void insertCoin(VendingMachine machine, Coin coin) {
            machine.addBalance(coin.getValue());
        }

        @Override
        public void selectItem(VendingMachine machine, String itemCode) {
            Item item = machine.getInventory().getItem(itemCode);
            if (item == null) throw new IllegalArgumentException("Unknown item code: " + itemCode);
            if (!machine.getInventory().hasStock(itemCode)) {
                throw new IllegalStateException("Item " + item.name() + " is out of stock.");
            }
            if (machine.getBalance() < item.priceInCents()) {
                throw new IllegalStateException("Insufficient balance. Remaining: " + (item.priceInCents() - machine.getBalance()) + "c");
            }
            machine.planChange(machine.getBalance() - item.priceInCents());
            machine.setSelectedCode(itemCode);
            machine.setState(new DispensingState());
            machine.dispense();
        }

        @Override
        public void dispense(VendingMachine machine) {
            throw new IllegalStateException("Select an item first.");
        }

        @Override
        public List<Coin> refund(VendingMachine machine) {
            machine.resetBalance();
            machine.setState(new IdleState());
            return machine.returnInsertedCoins();
        }
    }

    public static class DispensingState implements VendingState {
        @Override public void insertCoin(VendingMachine m, Coin c) { throw new IllegalStateException("Currently dispensing."); }
        @Override public void selectItem(VendingMachine m, String c) { throw new IllegalStateException("Currently dispensing."); }

        @Override
        public void dispense(VendingMachine machine) {
            String code = machine.getSelectedCode();
            Item item = machine.getInventory().getItem(code);
            machine.getInventory().deductStock(code);

            int changeDue = machine.getBalance() - item.priceInCents();
            List<Coin> change = machine.payWithChange(changeDue);
            machine.resetBalance();
            machine.setSelectedCode(null);

            System.out.println("Dispensed: " + item.name());
            if (changeDue > 0) {
                System.out.println("Returning change: " + change);
            }
            machine.setState(machine.getInventory().hasAnyStock() ? new IdleState() : new SoldOutState());
        }

        @Override public List<Coin> refund(VendingMachine m) { throw new IllegalStateException("Cannot refund during dispensing."); }
    }

    public static class SoldOutState extends IdleState {
        @Override public void insertCoin(VendingMachine machine, Coin coin) {
            throw new IllegalStateException("Machine is sold out.");
        }
    }

    public static class VendingMachine {
        private VendingState state = new IdleState();
        private final Inventory inventory = new Inventory();
        private final List<Coin> inserted = new ArrayList<>();
        private final List<Coin> changeFloat = new ArrayList<>(List.of(Coin.DIME, Coin.NICKEL));
        private int balance = 0;

        public void restock(Item item, int count) {
            inventory.addItem(item, count);
            if (state instanceof SoldOutState && inventory.hasAnyStock()) setState(new IdleState());
        }

        private List<Coin> returnInsertedCoins() {
            List<Coin> refund = List.copyOf(inserted);
            inserted.clear();
            return refund;
        }

        private List<Coin> planChange(int cents) {
            List<Coin> available = new ArrayList<>(changeFloat);
            available.addAll(inserted);
            List<Coin> change = new ArrayList<>();
            if (!findChange(available, 0, cents, change)) throw new IllegalStateException("Exact change unavailable.");
            return change;
        }

        private boolean findChange(List<Coin> available, int index, int cents, List<Coin> change) {
            if (cents == 0) return true;
            if (cents < 0 || index == available.size()) return false;
            Coin coin = available.get(index);
            change.add(coin);
            if (findChange(available, index + 1, cents - coin.getValue(), change)) return true;
            change.remove(change.size() - 1);
            return findChange(available, index + 1, cents, change);
        }

        private List<Coin> payWithChange(int cents) {
            List<Coin> change = planChange(cents);
            changeFloat.addAll(inserted);
            inserted.clear();
            for (Coin coin : change) changeFloat.remove(coin);
            return change;
        }
        private String selectedCode;

        public void setState(VendingState state) { this.state = state; }
        public Inventory getInventory() { return inventory; }
        public int getBalance() { return balance; }
        public void addBalance(int cents) { this.balance += cents; }
        public void resetBalance() { this.balance = 0; }
        public String getSelectedCode() { return selectedCode; }
        public void setSelectedCode(String code) { this.selectedCode = code; }

        public void insertCoin(Coin coin) {
            state.insertCoin(this, coin);
            inserted.add(coin);
        }
        public void selectItem(String code) { state.selectItem(this, code); }
        public void dispense() { state.dispense(this); }
        public List<Coin> refund() { return state.refund(this); }

    }
}
```

#### Output

```text
Dispensed: Granola bar
Returning change: [DIME]
Machine state: SoldOutState
Machine is sold out.
Refunded coins: [DIME]
```

#### What the Vending Machine methods do

- `VendingMachineDemo.main(args)` buys the last item and receives a physical coin breakdown, then restocks and exercises a separate refund.
- `Coin.getValue()` interprets denominations in cents; `Item` stores a code, name, and price. `Inventory.addItem()`, `getItem()`, `hasStock()`, `hasAnyStock()`, and `deductStock()` track selection and availability.
- `VendingState` is the contract for coin insertion, selection, dispensing, and refund. `IdleState` waits for the first coin; `HasCoinState` validates the selection, plans change before dispensing, or refunds the inserted coins. `DispensingState` applies the change plan and deducts the item. `SoldOutState` rejects new coins until restocked.
- `VendingMachine` delegates operations to its state. `restock()` resets a sold-out machine; `planChange()` and `findChange()` search only available coins; `payWithChange()` updates the coin float and `returnInsertedCoins()` refunds the original coins. The machine is driven on one thread.

---

### 2.2 Elevator Control System

#### Problem Overview
Design a multi-elevator bank control system in a modern high-rise building:
- Support internal car floor requests (passengers selecting target floor).
- Support external hall calls (passengers pressing UP or DOWN button on a floor).
- Implement the **SCAN / LOOK algorithm** (elevator serves all requests in current direction until none remain, then reverses).
- Efficient multi-car dispatching: pick the optimal elevator for an external request based on proximity, direction, and load.

#### Core Domain Model & Design Patterns
- **Scheduling Algorithm**: Dual Priority Queue representation per elevator car:
  - `upRequests` (`PriorityQueue<Integer>` min-heap): floors above current floor when moving UP.
  - `downRequests` (`PriorityQueue<Integer>` max-heap): floors below current floor when moving DOWN.
- **Patterns**: `State` (Direction: `UP`, `DOWN`, `IDLE`; Door: `OPEN`, `CLOSED`), `Strategy` (Dispatch algorithm).

#### Production-Ready Java Implementation

```java
import java.util.*;

public class ElevatorDemo {

    public static void main(String[] args) {
        ElevatorCar car1 = new ElevatorCar(1);
        ElevatorCar car2 = new ElevatorCar(2);
        ElevatorDispatcher dispatcher = new ElevatorDispatcher(List.of(car1, car2), new LoadAwareDispatch());

        car1.addRequest(7);
        car1.step();
        car1.setLoad(8);
        System.out.println("Door after stop: " + car1.getDoorState());
        ElevatorCar assigned = dispatcher.dispatchHallCall(5, Direction.DOWN);
        System.out.println("Assigned elevator: " + assigned.getId());
        assigned.step();
        System.out.println("Arrived at floor " + assigned.getCurrentFloor());
        assigned.addRequest(2);
        assigned.step();
        System.out.println("Passenger dropped off at floor " + assigned.getCurrentFloor());
    }

    public enum Direction { UP, DOWN, IDLE }
    public enum DoorState { OPEN, CLOSED }

    public static class ElevatorCar {
        private final int id;
        private int currentFloor = 1;
        private Direction direction = Direction.IDLE;
        private volatile int load;
        private DoorState doorState = DoorState.CLOSED;

        // Min-heap for UP requests (serves nearest floor first)
        private final PriorityQueue<Integer> upRequests = new PriorityQueue<>();
        // Max-heap for DOWN requests (serves highest floor first)
        private final PriorityQueue<Integer> downRequests = new PriorityQueue<>(Collections.reverseOrder());

        public ElevatorCar(int id) { this.id = id; }

        public synchronized void addRequest(int targetFloor) {
            if (targetFloor == currentFloor) {
                openAndCloseDoor();
                return;
            }

            if (targetFloor > currentFloor) {
                upRequests.add(targetFloor);
                if (direction == Direction.IDLE) direction = Direction.UP;
            } else {
                downRequests.add(targetFloor);
                if (direction == Direction.IDLE) direction = Direction.DOWN;
            }
        }

        public synchronized void step() {
            if (direction == Direction.UP) {
                if (!upRequests.isEmpty()) {
                    currentFloor = upRequests.poll();
                    openAndCloseDoor();
                }
                if (upRequests.isEmpty()) {
                    direction = downRequests.isEmpty() ? Direction.IDLE : Direction.DOWN;
                }
            } else if (direction == Direction.DOWN) {
                if (!downRequests.isEmpty()) {
                    currentFloor = downRequests.poll();
                    openAndCloseDoor();
                }
                if (downRequests.isEmpty()) {
                    direction = upRequests.isEmpty() ? Direction.IDLE : Direction.UP;
                }
            }
        }

        private void openAndCloseDoor() {
            doorState = DoorState.OPEN;
            // Passenger ingress/egress simulation
            doorState = DoorState.CLOSED;
        }

        public int calculateSuitability(int floor, Direction requestedDirection) {
            int distance = Math.abs(currentFloor - floor);
            if (direction == Direction.IDLE) return distance;
            if (direction == requestedDirection) {
                if (direction == Direction.UP && floor >= currentFloor) return distance;
                if (direction == Direction.DOWN && floor <= currentFloor) return distance;
            }
            return distance + 100; // Penalty for moving in opposite direction
        }

        public void setLoad(int passengers) {
            if (passengers < 0) throw new IllegalArgumentException("Invalid passenger count.");
            load = passengers;
        }

        public synchronized DoorState getDoorState() { return doorState; }

        public int getId() { return id; }
        public int getCurrentFloor() { return currentFloor; }
        public Direction getDirection() { return direction; }
    }

    public interface DispatchStrategy {
        int score(ElevatorCar car, int floor, Direction direction);
    }

    public static class LoadAwareDispatch implements DispatchStrategy {
        @Override public int score(ElevatorCar car, int floor, Direction direction) {
            return car.calculateSuitability(floor, direction) + car.load;
        }
    }

    public static class ElevatorDispatcher {
        private final List<ElevatorCar> elevators;
        private final DispatchStrategy strategy;

        public ElevatorDispatcher(List<ElevatorCar> elevators, DispatchStrategy strategy) {
            this.elevators = List.copyOf(elevators);
            this.strategy = strategy;
        }

        public synchronized ElevatorCar dispatchHallCall(int floor, Direction direction) {
            ElevatorCar bestCar = elevators.stream()
                .min(Comparator.comparingInt(car -> strategy.score(car, floor, direction)))
                .orElseThrow();

            bestCar.addRequest(floor);
            return bestCar;
        }
    }
}
```

#### Output

```text
Door after stop: CLOSED
Assigned elevator: 2
Arrived at floor 5
Passenger dropped off at floor 2
```

#### What the Elevator methods do

- `ElevatorDemo.main(args)` places one car near the hall call but gives it a heavier load, reads its door state, then serves the call and passenger destination.
- `Direction` and `DoorState` label car movement and doors. `ElevatorCar.addRequest()` queues a stop or opens and closes the door at the current floor. `step()` serves the next directional stop. These methods and `getDoorState()` lock the car; `setLoad()` updates the volatile passenger count.
- `ElevatorCar.calculateSuitability()` scores proximity and direction. `DispatchStrategy.score()` defines the pluggable score; `LoadAwareDispatch` adds the passenger count. `ElevatorDispatcher.dispatchHallCall()` serializes selection and submits the stop to the lowest-scoring car.

---

### 2.3 ATM Cash Dispenser

#### Problem Overview
Design a self-service ATM cash dispenser handling:
- Customer debit card authentication and account balance verification.
- Dispensing currency notes of various denominations (\$100, \$50, \$20, \$10).
- Dynamically managing internal physical note counts for each cassette.
- Rejecting requests that cannot be fulfilled with exact denominations or when total cash balance is insufficient.

#### Core Domain Model & Design Patterns
- **Patterns**: `Chain of Responsibility` pattern where each denomination dispenser handles as many notes of its denomination as possible, then passes the remainder to the next node in the chain.

#### Production-Ready Java Implementation

```java
import java.util.*;

public class AtmCashDispenserDemo {

    public static void main(String[] args) {
        AtmService atm = new AtmService();
        atm.addAccount("CARD-1", "1234", 20_000);
        try {
            atm.withdrawCash("CARD-1", "0000", 180);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
        for (int rejectedAmount : List.of(20_010, 19_000)) {
            try {
                atm.withdrawCash("CARD-1", "1234", rejectedAmount);
            } catch (IllegalStateException e) {
                System.out.println(e.getMessage());
            }
        }
        int amount = 180;
        System.out.println("Withdrawal amount: " + amount);
        System.out.println("Dispensed notes (denomination=count): " + atm.withdrawCash("CARD-1", "1234", amount));
    }

    public static abstract class CashDispenser {
        protected final int denomination;
        protected int availableNotes;
        protected CashDispenser nextDispenser;

        public CashDispenser(int denomination, int initialNotes) {
            this.denomination = denomination;
            this.availableNotes = initialNotes;
        }

        public void setNextDispenser(CashDispenser next) {
            this.nextDispenser = next;
        }

        public boolean plan(int amount, Map<Integer, Integer> notes) {
            if (amount == 0) return true;
            if (amount > totalCash()) return false;
            for (int count = Math.min(amount / denomination, availableNotes); count >= 0; count--) {
                if (count > 0) notes.put(denomination, count);
                int remainder = amount - count * denomination;
                if (remainder == 0 || nextDispenser != null && nextDispenser.plan(remainder, notes)) return true;
                notes.remove(denomination);
            }
            return false;
        }

        private long totalCash() {
            return (long) denomination * availableNotes + (nextDispenser == null ? 0 : nextDispenser.totalCash());
        }

        public void dispense(Map<Integer, Integer> notes) {
            availableNotes -= notes.getOrDefault(denomination, 0);
            if (nextDispenser != null) nextDispenser.dispense(notes);
        }
    }

    public static class Dispenser100 extends CashDispenser { public Dispenser100(int count) { super(100, count); } }
    public static class Dispenser50 extends CashDispenser { public Dispenser50(int count) { super(50, count); } }
    public static class Dispenser20 extends CashDispenser { public Dispenser20(int count) { super(20, count); } }
    public static class Dispenser10 extends CashDispenser { public Dispenser10(int count) { super(10, count); } }

    public static class AtmService {
        private final CashDispenser dispenserChain;
        private record Account(String pin, int balance) {}
        private final Map<String, Account> accounts = new HashMap<>();

        public synchronized void addAccount(String card, String pin, int balance) {
            if (balance < 0 || accounts.putIfAbsent(card, new Account(pin, balance)) != null) {
                throw new IllegalArgumentException("Invalid or duplicate account.");
            }
        }

        public AtmService() {
            CashDispenser d100 = new Dispenser100(50);
            CashDispenser d50 = new Dispenser50(50);
            CashDispenser d20 = new Dispenser20(100);
            CashDispenser d10 = new Dispenser10(100);

            d100.setNextDispenser(d50);
            d50.setNextDispenser(d20);
            d20.setNextDispenser(d10);
            this.dispenserChain = d100;
        }

        public synchronized Map<Integer, Integer> withdrawCash(String card, String pin, int amount) {
            if (amount <= 0 || amount % 10 != 0) {
                throw new IllegalArgumentException("Amount must be a positive multiple of 10.");
            }
            Account account = accounts.get(card);
            if (account == null || !account.pin().equals(pin)) throw new IllegalArgumentException("Card authentication failed.");
            if (account.balance() < amount) throw new IllegalStateException("Insufficient account balance.");
            Map<Integer, Integer> dispensed = new LinkedHashMap<>();
            if (!dispenserChain.plan(amount, dispensed)) throw new IllegalStateException("ATM cannot dispense exact cash.");
            dispenserChain.dispense(dispensed);
            accounts.put(card, new Account(pin, account.balance() - amount));
            return dispensed;
        }
    }
}
```

#### Output

```text
Card authentication failed.
Insufficient account balance.
ATM cannot dispense exact cash.
Withdrawal amount: 180
Dispensed notes (denomination=count): {100=1, 50=1, 20=1, 10=1}
```

#### What the ATM Cash Dispenser methods do

- `AtmCashDispenserDemo.main(args)` uses a demo card, shows PIN, balance, and cash-supply rejections, and then withdraws successfully.
- `CashDispenser` models a cassette. `setNextDispenser()` links cassettes. `totalCash()` sums remaining capacity; `plan()` tries note combinations without changing counts, backtracking if a remainder cannot be supplied. `dispense()` applies an already validated plan.
- `Dispenser100`, `Dispenser50`, `Dispenser20`, and `Dispenser10` fix the denominations. `AtmService.addAccount()` registers a simulated `Account`. Synchronized `withdrawCash()` checks the PIN, balance, and note plan before updating both the cassettes and account. This is an in-memory example, not a banking integration.

---

### 2.4 Order Management System (OMS)

#### Problem Overview
Design a production order fulfillment engine handling:
- Multi-step order lifecycle: `CREATED` → `PAYMENT_PENDING` → `PAID` → `PACKING` → `SHIPPED` → `DELIVERED` (with terminal states `CANCELLED`, `REFUNDED`).
- Validation preventing illegal state transitions (e.g., an order cannot transition from `CREATED` directly to `SHIPPED`).
- Event-driven notifications decoupling downstream actions (Inventory Reserve, SMS Confirmation, Analytics Logging).

#### Core Domain Model & Design Patterns
- **Patterns**: `Rich Enum / State Machine` for transition validation; `Observer` pattern to keep notification logic separate from the order. This demo calls listeners synchronously on the thread that changes the status.

#### Production-Ready Java Implementation

```java
import java.util.*;
import java.util.concurrent.CopyOnWriteArrayList;

public class OrderManagementDemo {

    public static void main(String[] args) {
        Order order = new Order("ORD-1", List.of(new OrderLineItem("SKU-1", 2, 12.50)));
        order.addListener(new StatusLogListener());
        order.addListener(new ShippingNotificationListener((id, message) -> System.out.println("SMS " + id + ": " + message)));
        order.addListener(new InventoryReservationListener(Map.of("SKU-1", 3), order.getItems()));

        for (OrderStatus status : List.of(OrderStatus.PAYMENT_PENDING, OrderStatus.PAID,
                OrderStatus.PACKING, OrderStatus.SHIPPED, OrderStatus.DELIVERED)) {
            order.transitionTo(status);
        }
        order.transitionTo(OrderStatus.REFUNDED);
        Order cancelled = new Order("ORD-2", List.of());
        cancelled.addListener(new StatusLogListener());
        cancelled.transitionTo(OrderStatus.CANCELLED);
    }

    public enum OrderStatus {
        CREATED {
            @Override public boolean canTransitionTo(OrderStatus next) { return next == PAYMENT_PENDING || next == CANCELLED; }
        },
        PAYMENT_PENDING {
            @Override public boolean canTransitionTo(OrderStatus next) { return next == PAID || next == CANCELLED; }
        },
        PAID {
            @Override public boolean canTransitionTo(OrderStatus next) { return next == PACKING || next == REFUNDED; }
        },
        PACKING {
            @Override public boolean canTransitionTo(OrderStatus next) { return next == SHIPPED || next == CANCELLED; }
        },
        SHIPPED {
            @Override public boolean canTransitionTo(OrderStatus next) { return next == DELIVERED; }
        },
        DELIVERED {
            @Override public boolean canTransitionTo(OrderStatus next) { return next == REFUNDED; }
        },
        CANCELLED {
            @Override public boolean canTransitionTo(OrderStatus next) { return false; }
        },
        REFUNDED {
            @Override public boolean canTransitionTo(OrderStatus next) { return false; }
        };

        public abstract boolean canTransitionTo(OrderStatus next);
    }

    public record OrderLineItem(String sku, int quantity, double unitPrice) {}

    @FunctionalInterface
    public interface OrderLifecycleListener {
        void onStatusChanged(String orderId, OrderStatus from, OrderStatus to);
    }

    public static class StatusLogListener implements OrderLifecycleListener {
        @Override
        public void onStatusChanged(String orderId, OrderStatus from, OrderStatus to) {
            System.out.println(orderId + ": " + from + " -> " + to);
        }
    }

    public interface SmsGateway {
        void send(String orderId, String message);
    }

    public static class InventoryReservationListener implements OrderLifecycleListener {
        private final Map<String, Integer> stock;
        private final List<OrderLineItem> items;

        public InventoryReservationListener(Map<String, Integer> stock, List<OrderLineItem> items) {
            this.stock = new HashMap<>(stock);
            this.items = List.copyOf(items);
        }

        @Override public synchronized void onStatusChanged(String orderId, OrderStatus from, OrderStatus to) {
            Map<String, Integer> requested = new HashMap<>();
            for (OrderLineItem item : items) requested.merge(item.sku(), item.quantity(), Integer::sum);
            if (to == OrderStatus.PAID) {
                if (requested.entrySet().stream().anyMatch(item -> stock.getOrDefault(item.getKey(), 0) < item.getValue())) {
                    System.out.println("Inventory reservation declined for " + orderId);
                    return;
                }
                requested.forEach((sku, quantity) -> stock.computeIfPresent(sku, (key, count) -> count - quantity));
                System.out.println("Inventory reserved for " + orderId + ": " + requested);
            }
        }
    }

    public static class ShippingNotificationListener implements OrderLifecycleListener {
        private final SmsGateway sms;

        public ShippingNotificationListener(SmsGateway sms) { this.sms = sms; }
        @Override
        public void onStatusChanged(String orderId, OrderStatus from, OrderStatus to) {
            if (to == OrderStatus.SHIPPED) {
                sms.send(orderId, "Order has shipped.");
            }
        }
    }

    public static class Order {
        private final String orderId;
        private final List<OrderLineItem> items;
        private OrderStatus status = OrderStatus.CREATED;
        private final List<OrderLifecycleListener> listeners = new CopyOnWriteArrayList<>();

        public Order(String orderId, List<OrderLineItem> items) {
            this.orderId = orderId;
            this.items = List.copyOf(items);
        }

        public void addListener(OrderLifecycleListener listener) {
            listeners.add(listener);
        }

        public synchronized void transitionTo(OrderStatus newStatus) {
            if (!this.status.canTransitionTo(newStatus)) {
                throw new IllegalStateException("Illegal state transition from " + this.status + " to " + newStatus);
            }
            OrderStatus oldStatus = this.status;
            this.status = newStatus;

            for (OrderLifecycleListener listener : listeners) {
                listener.onStatusChanged(orderId, oldStatus, newStatus);
            }
        }

        public String getOrderId() { return orderId; }
        public OrderStatus getStatus() { return status; }
        public List<OrderLineItem> getItems() { return items; }
    }
}
```

#### Output

```text
ORD-1: CREATED -> PAYMENT_PENDING
ORD-1: PAYMENT_PENDING -> PAID
Inventory reserved for ORD-1: {SKU-1=2}
ORD-1: PAID -> PACKING
ORD-1: PACKING -> SHIPPED
SMS ORD-1: Order has shipped.
ORD-1: SHIPPED -> DELIVERED
ORD-1: DELIVERED -> REFUNDED
ORD-2: CREATED -> CANCELLED
```

#### What the OMS methods do

- `OrderManagementDemo.main(args)` registers logging, inventory, and SMS listeners, runs the normal fulfillment path, refunds the delivered order, and cancels a second order.
- `OrderStatus.canTransitionTo(next)` defines allowed transitions for each status. `OrderLineItem` holds a SKU, quantity, and unit price. `Order` copies its items and exposes ID, status, and items through its getters.
- `Order.addListener()` registers future callbacks. Synchronized `transitionTo()` validates the next status, applies it, and invokes `OrderLifecycleListener.onStatusChanged()`; invalid transitions do not change state or notify.
- `StatusLogListener` logs every transition. `InventoryReservationListener` checks the entire requested quantity and reserves demo stock on `PAID`. `ShippingNotificationListener` calls `SmsGateway.send()` on `SHIPPED`; the demo gateway prints the simulated SMS without contacting a provider.

Callbacks run while holding the order lock. Keep them short and see [Java-specific terms](#java-glossary) for the relevant Java constructs.

---

# 3. Matching, Ledgers & Marketplaces

Focuses on: **Graph debt minimization algorithms**, **spatial matching**, **Facade orchestration**, and **fine-grained inventory reservations**.

---

### 3.1 Splitwise (Expense Sharing with Debt Simplification)

#### Problem Overview
Design an expense sharing and ledger tracking platform (like Splitwise):
- Support multiple split types: `EQUAL`, `EXACT` dollar amounts, and `PERCENT` splits.
- Maintain net balance ledgers between users across individual and group expenses.
- **Debt Simplification Algorithm**: Suggest a short list of settlement payments using a greedy algorithm. It does not guarantee the minimum possible number of payments.

#### Core Domain Model & Design Patterns
- **Patterns**: `Strategy` (Split computation selected by `SplitType`). Balance update notifications are outside this snippet.
- **Algorithm**: Net balance reduction with dual PriorityQueues (`Debtors` ascending min-heap, `Creditors` descending max-heap). Reduces up to $N(N - 1)$ pairwise debts to at most $N - 1$ total transactions.

#### Production-Ready Java Implementation

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.*;

public class SplitwiseDemo {

    public static void main(String[] args) {
        ExpenseService expenses = new ExpenseService();
        User alice = new User("Alice", "Alice", "alice@example.com");
        User bob = new User("Bob", "Bob", "bob@example.com");
        User cara = new User("Cara", "Cara", "cara@example.com");

        printSplits(SplitType.EQUAL, expenses.addExpense(alice, 10.00, SplitType.EQUAL, List.of(
            new Share(alice, 0), new Share(bob, 0), new Share(cara, 0))));
        printSplits(SplitType.EXACT, expenses.addExpense(bob, 8.00, SplitType.EXACT, List.of(
            new Share(bob, 3.25), new Share(cara, 4.75))));
        printSplits(SplitType.PERCENT, expenses.addExpense(cara, 10.01, SplitType.PERCENT, List.of(
            new Share(alice, 50), new Share(bob, 25), new Share(cara, 25))));

        Map<String, Long> balances = expenses.computeNetBalances();
        Map<String, BigDecimal> dollars = new TreeMap<>();
        balances.forEach((userId, cents) -> dollars.put(userId, BigDecimal.valueOf(cents, 2)));
        System.out.println("Net balances: " + dollars);
        for (DebtSimplifier.Transaction payment : DebtSimplifier.simplifyDebts(balances)) {
            System.out.println(payment.fromUser() + " pays " + payment.toUser() + " "
                + BigDecimal.valueOf(payment.cents(), 2));
        }
    }

    private static void printSplits(SplitType type, List<Split> splits) {
        StringJoiner amounts = new StringJoiner(", ");
        for (Split split : splits) {
            amounts.add(split.userId() + "=" + BigDecimal.valueOf(split.cents(), 2));
        }
        System.out.println(type + ": " + amounts);
    }

    public record User(String userId, String name, String email) {}

    public record Share(User user, double value) {}

    public record Split(String userId, long cents) {}

    public enum SplitType {
        EQUAL, EXACT, PERCENT;

        public List<Split> allocate(double totalAmount, List<Share> shares) {
            long totalCents = toCents(totalAmount);
            if (totalCents == 0 || shares.isEmpty()) {
                throw new IllegalArgumentException("A positive expense and at least one participant are required.");
            }
            Set<String> userIds = new HashSet<>();
            for (Share share : shares) {
                if (!userIds.add(Objects.requireNonNull(share.user().userId()))) {
                    throw new IllegalArgumentException("Duplicate participant: " + share.user().userId());
                }
            }

            long[] cents = switch (this) {
                case EQUAL -> equalShares(totalCents, shares);
                case EXACT -> exactShares(totalCents, shares);
                case PERCENT -> percentShares(totalCents, shares);
            };
            List<Split> splits = new ArrayList<>(shares.size());
            for (int i = 0; i < shares.size(); i++) {
                splits.add(new Split(shares.get(i).user().userId(), cents[i]));
            }
            return List.copyOf(splits);
        }

        private static long[] equalShares(long totalCents, List<Share> shares) {
            int count = shares.size();
            long[] cents = new long[count];
            for (int i = 0; i < count; i++) {
                if (shares.get(i).value() != 0) {
                    throw new IllegalArgumentException("Equal splits take participants only; use zero for each value.");
                }
                cents[i] = totalCents / count + (i < totalCents % count ? 1 : 0);
            }
            return cents;
        }

        private static long[] exactShares(long totalCents, List<Share> shares) {
            long[] cents = new long[shares.size()];
            long remaining = totalCents;
            for (int i = 0; i < shares.size(); i++) {
                cents[i] = toCents(shares.get(i).value());
                remaining -= cents[i];
                if (remaining < 0) break;
            }
            if (remaining != 0) {
                throw new IllegalArgumentException("Exact shares must add up to the expense total.");
            }
            return cents;
        }

        private static long[] percentShares(long totalCents, List<Share> shares) {
            List<BigDecimal> percentages = shares.stream().map(share -> nonNegativeDecimal(share.value())).toList();
            BigDecimal sum = percentages.stream().reduce(BigDecimal.ZERO, BigDecimal::add);
            if (sum.compareTo(BigDecimal.valueOf(100)) != 0) {
                throw new IllegalArgumentException("Percentage shares must add up to 100.");
            }

            long[] cents = new long[shares.size()];
            long remaining = totalCents;
            List<BigDecimal> remainders = new ArrayList<>();
            List<Integer> order = new ArrayList<>();
            for (int i = 0; i < shares.size(); i++) {
                BigDecimal quota = percentages.get(i).multiply(BigDecimal.valueOf(totalCents)).movePointLeft(2);
                cents[i] = quota.setScale(0, RoundingMode.DOWN).longValueExact();
                remaining -= cents[i];
                remainders.add(quota.subtract(BigDecimal.valueOf(cents[i])));
                order.add(i);
            }
            order.sort(Comparator.comparing(remainders::get).reversed());
            for (int i = 0; i < remaining; i++) {
                cents[order.get(i)]++;
            }
            return cents;
        }

        private static long toCents(double amount) {
            try {
                return nonNegativeDecimal(amount).movePointRight(2).longValueExact();
            } catch (ArithmeticException e) {
                throw new IllegalArgumentException("Amounts must fit in whole cents.", e);
            }
        }

        private static BigDecimal nonNegativeDecimal(double value) {
            if (!Double.isFinite(value) || value < 0) {
                throw new IllegalArgumentException("Share values and totals must be finite and non-negative.");
            }
            return BigDecimal.valueOf(value);
        }
    }

    public static class DebtSimplifier {
        public record Transaction(String fromUser, String toUser, long cents) {}

        /**
         * Solves the Min-Cash-Flow problem greedily using dual heaps.
         * Runs in O(V log V) time where V is the number of users.
         */
        public static List<Transaction> simplifyDebts(Map<String, Long> netBalances) {
            // Debtors: sorted by balance ascending (most negative first)
            PriorityQueue<Map.Entry<String, Long>> debtors =
                new PriorityQueue<>(Comparator.comparingLong(Map.Entry<String, Long>::getValue)
                    .thenComparing(Map.Entry::getKey));

            // Creditors: sorted by balance descending (highest positive first)
            PriorityQueue<Map.Entry<String, Long>> creditors =
                new PriorityQueue<>(Comparator.comparingLong(Map.Entry<String, Long>::getValue).reversed()
                    .thenComparing(Map.Entry::getKey));

            for (Map.Entry<String, Long> entry : netBalances.entrySet()) {
                if (entry.getValue() < 0) debtors.add(new AbstractMap.SimpleEntry<>(entry));
                else if (entry.getValue() > 0) creditors.add(new AbstractMap.SimpleEntry<>(entry));
            }

            List<Transaction> transactions = new ArrayList<>();
            while (!debtors.isEmpty() && !creditors.isEmpty()) {
                var debtor = debtors.poll();
                var creditor = creditors.poll();

                long debit = -debtor.getValue();
                long credit = creditor.getValue();
                long settledAmount = Math.min(debit, credit);

                transactions.add(new Transaction(debtor.getKey(), creditor.getKey(), settledAmount));

                if (debit > settledAmount) {
                    debtor.setValue(-(debit - settledAmount));
                    debtors.add(debtor);
                }
                if (credit > settledAmount) {
                    creditor.setValue(credit - settledAmount);
                    creditors.add(creditor);
                }
            }
            return transactions;
        }
    }

    public static class ExpenseService {
        private final Map<String, Map<String, Long>> pairwiseBalance = new HashMap<>();

        public synchronized List<Split> addExpense(User payer, double totalAmount, SplitType type, List<Share> shares) {
            String paidBy = Objects.requireNonNull(payer.userId());
            List<Split> splits = type.allocate(totalAmount, shares);
            for (Split split : splits) {
                if (split.userId().equals(paidBy) || split.cents() == 0) continue;
                adjustBalance(split.userId(), paidBy, split.cents());
            }
            return splits;
        }

        private void adjustBalance(String debtor, String creditor, long cents) {
            pairwiseBalance.putIfAbsent(debtor, new HashMap<>());
            pairwiseBalance.get(debtor).merge(creditor, cents, Long::sum);

            pairwiseBalance.putIfAbsent(creditor, new HashMap<>());
            pairwiseBalance.get(creditor).merge(debtor, -cents, Long::sum);
        }

        public synchronized Map<String, Long> computeNetBalances() {
            Map<String, Long> net = new HashMap<>();
            for (var outer : pairwiseBalance.entrySet()) {
                for (var inner : outer.getValue().entrySet()) {
                    net.merge(inner.getKey(), inner.getValue(), Long::sum);
                }
            }
            return net;
        }
    }
}
```

#### Output

```text
EQUAL: Alice=3.34, Bob=3.33, Cara=3.33
EXACT: Bob=3.25, Cara=4.75
PERCENT: Alice=5.01, Bob=2.50, Cara=2.50
Net balances: {Alice=1.65, Bob=-1.08, Cara=-0.57}
Bob pays Alice 1.08
Cara pays Alice 0.57
```

#### What the Splitwise methods do

- `SplitwiseDemo.main(args)` records one expense per split type, then prints net balances and suggested settlements. `printSplits(type, splits)` formats the allocated cents as dollar amounts.
- `User` stores a user ID, name, and email. `Share` pairs a participant with an input value; `Split` pairs a user ID with their allocated cents.
- `SplitType.allocate(totalAmount, shares)` validates the total and participants before calculating shares. `equalShares()` divides whole cents evenly and gives any leftover cents to the first participants in input order. `exactShares()` accepts dollar amounts only if they add up to the total in cents. `percentShares()` requires percentages to add up to 100, rounds each quota down to cents, then gives the leftover cents to the largest fractional remainders, breaking ties in input order. `toCents()` and `nonNegativeDecimal()` reject fractional-cent, negative, or non-finite money inputs.
- `ExpenseService.addExpense(payer, totalAmount, type, shares)` calculates all splits before updating the ledger, skips the payer's own share, and returns the allocation. `adjustBalance(debtor, creditor, cents)` records opposite amounts for the two users. `computeNetBalances()` sums the ledger into positive creditor and negative debtor totals. Both public ledger methods synchronize on the same service.
- `DebtSimplifier.simplifyDebts(netBalances)` matches the largest remaining debtor and creditor with two priority queues, then requeues any unsettled balance. Each `Transaction` record says who pays whom and how much; the method proposes payments without applying them to the expense ledger.

---

### 3.2 Ride-Sharing Service (Uber / Lyft)

#### Problem Overview
Design a distributed ride-hailing backend supporting:
- Rider trip requests with pickup and drop coordinates.
- Spatial driver matching (e.g., nearest available driver, highest-rated driver within a 5 km radius).
- Dynamic pricing calculation based on base fare, distance, and real-time demand surge multiplier.
- Trip lifecycle: `REQUESTED` → `ACCEPTED` → `DRIVER_ARRIVED` → `IN_TRIP` → `COMPLETED` → `CANCELLED`.

#### Core Domain Model & Design Patterns
- **Patterns**: `Strategy` (Driver matching and surge pricing), `Decorator` (Toll roads, night-shift airport surcharges), `Observer` (Live location and trip progress events).

#### Production-Ready Java Implementation

```java
import java.util.*;
import java.util.concurrent.*;

public class UberDemo {

    public static void main(String[] args) {
        RideDispatchService rides = new RideDispatchService(new HighestRatedNearby());
        rides.registerDriver(new Driver("driver-1", new Location(40.01, -74.00), 4.8));
        rides.registerDriver(new Driver("driver-2", new Location(40.04, -74.00), 4.9));

        Location pickup = new Location(40.00, -74.00);
        Location drop = new Location(40.03, -74.00);
        Driver offline = new Driver("driver-3", pickup, 5.0);
        offline.setOffline(true);
        rides.registerDriver(offline);
        rides.addListener((trip, status) -> System.out.println(trip.riderId() + ": " + status));
        Trip trip = rides.requestRide("rider-1", pickup, drop, 3, new AirportSurcharge(new TollFare(new BaseFare(), 2.0)));
        System.out.printf("Assigned driver: %s; fare: %.2f%n", trip.driverId(), trip.fare());
        for (TripStatus status : List.of(TripStatus.DRIVER_ARRIVED, TripStatus.IN_TRIP)) trip.advance(status);
        trip.updateLocation(drop);
        System.out.println("Updated trip location: " + trip.location());
        trip.advance(TripStatus.COMPLETED);
        rides.requestRide("rider-2", pickup, drop, 1, new BaseFare()).advance(TripStatus.CANCELLED);
    }

    public record Location(double latitude, double longitude) {
        public double distanceTo(Location other) {
            // Simplified Euclidean approximation for demo; use Haversine in production
            double dx = this.latitude - other.latitude;
            double dy = this.longitude - other.longitude;
            return Math.sqrt(dx * dx + dy * dy) * 111.0; // km
        }
    }

    public enum DriverStatus { AVAILABLE, ON_TRIP, OFFLINE }

    public static class Driver {
        private final String driverId;
        private Location location;
        private double rating;
        private volatile DriverStatus status = DriverStatus.AVAILABLE;

        public Driver(String id, Location loc, double rating) {
            this.driverId = id;
            this.location = loc;
            this.rating = rating;
        }

        public synchronized boolean tryAssign() {
            if (status == DriverStatus.AVAILABLE) {
                status = DriverStatus.ON_TRIP;
                return true;
            }
            return false;
        }

        public synchronized void setOffline(boolean offline) {
            if (status == DriverStatus.ON_TRIP) throw new IllegalStateException("Driver is on a trip.");
            status = offline ? DriverStatus.OFFLINE : DriverStatus.AVAILABLE;
        }

        private synchronized void finishTrip() { status = DriverStatus.AVAILABLE; }

        public String getDriverId() { return driverId; }
        public Location getLocation() { return location; }
        public double getRating() { return rating; }
        public DriverStatus getStatus() { return status; }
    }

    public interface DriverMatchingStrategy {
        Optional<Driver> match(Location pickup, List<Driver> availableDrivers);
    }

    public static class NearestDriverStrategy implements DriverMatchingStrategy {
        @Override
        public Optional<Driver> match(Location pickup, List<Driver> availableDrivers) {
            return availableDrivers.stream()
                .filter(d -> d.getStatus() == DriverStatus.AVAILABLE)
                .min(Comparator.comparingDouble(d -> d.getLocation().distanceTo(pickup)));
        }
    }

    public static class HighestRatedNearby implements DriverMatchingStrategy {
        @Override public Optional<Driver> match(Location pickup, List<Driver> drivers) {
            return drivers.stream().filter(d -> d.getStatus() == DriverStatus.AVAILABLE
                && d.getLocation().distanceTo(pickup) <= 5).max(Comparator.comparingDouble(Driver::getRating));
        }
    }

    public interface Fare {
        double price(Location pickup, Location drop, double surge);
    }

    public static class BaseFare implements Fare {
        @Override public double price(Location pickup, Location drop, double surge) {
            return PricingEngine.calculateFare(pickup, drop, surge);
        }
    }

    public record TollFare(Fare base, double toll) implements Fare {
        @Override public double price(Location pickup, Location drop, double surge) {
            return base.price(pickup, drop, surge) + toll;
        }
    }

    public record AirportSurcharge(Fare base) implements Fare {
        @Override public double price(Location pickup, Location drop, double surge) {
            return base.price(pickup, drop, surge) + 3;
        }
    }

    public static class PricingEngine {
        private static final double BASE_FARE = 5.0;
        private static final double PER_KM_RATE = 2.0;

        public static double calculateFare(Location pickup, Location drop, double surgeMultiplier) {
            double distanceKm = pickup.distanceTo(drop);
            return (BASE_FARE + (distanceKm * PER_KM_RATE)) * surgeMultiplier;
        }
    }

    public enum TripStatus { REQUESTED, ACCEPTED, DRIVER_ARRIVED, IN_TRIP, COMPLETED, CANCELLED }

    public interface TripListener {
        void onStatus(Trip trip, TripStatus status);
    }

    public static class Trip {
        private final String riderId;
        private final Driver driver;
        private final double fare;
        private final List<TripListener> listeners;
        private TripStatus status = TripStatus.REQUESTED;
        private Location location;

        private Trip(String riderId, Driver driver, double fare, Location pickup, List<TripListener> listeners) {
            this.riderId = riderId;
            this.driver = driver;
            this.fare = fare;
            this.location = pickup;
            this.listeners = listeners;
        }

        public String riderId() { return riderId; }
        public String driverId() { return driver.getDriverId(); }
        public double fare() { return fare; }
        public synchronized Location location() { return location; }

        public synchronized void updateLocation(Location location) {
            if (status != TripStatus.IN_TRIP) throw new IllegalStateException("Trip not in progress.");
            this.location = location;
            notifyListeners();
        }

        public synchronized void advance(TripStatus next) {
            boolean allowed = switch (status) {
                case REQUESTED -> next == TripStatus.ACCEPTED || next == TripStatus.CANCELLED;
                case ACCEPTED -> next == TripStatus.DRIVER_ARRIVED || next == TripStatus.CANCELLED;
                case DRIVER_ARRIVED -> next == TripStatus.IN_TRIP || next == TripStatus.CANCELLED;
                case IN_TRIP -> next == TripStatus.COMPLETED;
                case COMPLETED, CANCELLED -> false;
            };
            if (!allowed) throw new IllegalStateException("Invalid trip transition.");
            status = next;
            if (next == TripStatus.COMPLETED || next == TripStatus.CANCELLED) driver.finishTrip();
            notifyListeners();
        }

        private void notifyListeners() {
            for (TripListener listener : listeners) listener.onStatus(this, status);
        }
    }

    public static class RideDispatchService {
        private final List<Driver> drivers = new CopyOnWriteArrayList<>();
        private final DriverMatchingStrategy matchingStrategy;

        public RideDispatchService(DriverMatchingStrategy matchingStrategy) {
            this.matchingStrategy = matchingStrategy;
        }

        private final List<TripListener> listeners = new CopyOnWriteArrayList<>();

        public void addListener(TripListener listener) { listeners.add(listener); }

        public void registerDriver(Driver driver) { drivers.add(driver); }

        public synchronized Trip requestRide(String riderId, Location pickup, Location drop, int waitingRiders, Fare pricing) {
            long available = drivers.stream().filter(d -> d.getStatus() == DriverStatus.AVAILABLE).count();
            double surge = Math.max(1, waitingRiders / (double) Math.max(1, available));
            double fare = pricing.price(pickup, drop, surge);
            Optional<Driver> matchedDriver = matchingStrategy.match(pickup, drivers);
            if (matchedDriver.isEmpty() || !matchedDriver.get().tryAssign()) {
                throw new IllegalStateException("No available drivers nearby. Please try again.");
            }

            Trip trip = new Trip(riderId, matchedDriver.orElseThrow(), fare, pickup, List.copyOf(listeners));
            trip.notifyListeners();
            trip.advance(TripStatus.ACCEPTED);
            return trip;
        }
    }
}
```

#### Output

```text
rider-1: REQUESTED
rider-1: ACCEPTED
Assigned driver: driver-2; fare: 22.49
rider-1: DRIVER_ARRIVED
rider-1: IN_TRIP
rider-1: IN_TRIP
Updated trip location: Location[latitude=40.03, longitude=-74.0]
rider-1: COMPLETED
rider-2: REQUESTED
rider-2: ACCEPTED
rider-2: CANCELLED
```

#### What the Ride-Sharing methods do

- `UberDemo.main(args)` excludes an offline driver, matches the highest-rated driver within five kilometers, prices toll and airport add-ons, and demonstrates location updates, completion, and cancellation.
- `Location.distanceTo()` approximates straight-line distance. `DriverStatus` distinguishes available, on-trip, and offline; synchronized `Driver.tryAssign()`, `setOffline()`, and `finishTrip()` manage those transitions. Driver getters expose identification, rating, location, and status.
- `DriverMatchingStrategy.match()` defines matching; `NearestDriverStrategy` selects by distance, and `HighestRatedNearby` selects by rating inside its radius. `Fare.price()` is implemented by `BaseFare`, which delegates to `PricingEngine.calculateFare()`, and decorated by `TollFare` and `AirportSurcharge`.
- `RideDispatchService.registerDriver()` and `addListener()` configure supply and callbacks. `requestRide()` derives surge from waiting riders and available drivers and assigns one driver. `Trip.advance()` validates a `TripStatus` transition and releases the driver on completion or cancellation; `updateLocation()` accepts live locations only during a trip. `TripListener.onStatus()` receives both kinds of update.

---

### 3.3 Food Delivery System (Swiggy / DoorDash)

#### Problem Overview
Design a high-throughput food ordering platform supporting:
- Restaurant menu listings and order cart construction.
- Atomic checkout orchestration across inventory check, payment gateway, kitchen order firing, and courier assignment.
- Real-time order progress updates via the Observer pattern.

#### Core Domain Model & Design Patterns
- **Patterns**: `Facade` (`FoodOrderFacade`) encapsulating complex subsystem interactions into a clean client entry point; `Observer` for customer push notifications.

#### Production-Ready Java Implementation

```java
import java.util.*;
import java.util.concurrent.CopyOnWriteArrayList;

public class FoodDeliveryDemo {

    public static void main(String[] args) {
        FoodOrderFacade foodOrders = new FoodOrderFacade();
        List<CartItem> cart = List.of(
            new CartItem(new FoodItem("F1", "Rice bowl", 10.50), 2),
            new CartItem(new FoodItem("F2", "Iced tea", 3.00), 1)
        );

        for (CartItem line : cart) foodOrders.restaurantService.addMenuItem("restaurant-1", line.item(), line.quantity());
        System.out.println("Menu items: " + foodOrders.restaurantService.menu("restaurant-1").size());
        foodOrders.paymentService.fund("customer-1", 24.00);
        foodOrders.addObserver((customer, order, status) -> System.out.println(customer + " " + order + ": " + status));
        try {
            foodOrders.placeOrder("customer-1", "restaurant-1", cart);
        } catch (IllegalStateException e) {
            System.out.println("Rolled back: " + e.getMessage());
        }
        foodOrders.deliveryService.register("restaurant-1", new Courier("courier-far", 3.0));
        foodOrders.deliveryService.register("restaurant-1", new Courier("courier-near", 1.0));
        FoodOrderFacade.OrderConfirmation confirmation = foodOrders.placeOrder("customer-1", "restaurant-1", cart);
        System.out.printf("Order %s assigned to %s; total: %.2f%n",
            confirmation.orderId(), confirmation.courierId(), confirmation.totalAmount());
    }

    public record FoodItem(String id, String name, double price) {}
    public record CartItem(FoodItem item, int quantity) {}

    public interface CustomerObserver {
        void onStatus(String customerId, String orderId, String status);
    }

    public static class RestaurantService {
        private record MenuStock(FoodItem item, int quantity) {}
        private final Map<String, Map<String, MenuStock>> menus = new HashMap<>();

        public void addMenuItem(String restaurantId, FoodItem item, int quantity) {
            menus.computeIfAbsent(restaurantId, key -> new HashMap<>()).put(item.id(), new MenuStock(item, quantity));
        }

        public List<FoodItem> menu(String restaurantId) {
            return menus.getOrDefault(restaurantId, Map.of()).values().stream().map(MenuStock::item).toList();
        }

        public double reserve(String restaurantId, List<CartItem> cart, Map<String, Integer> held) {
            if (cart.isEmpty()) throw new IllegalArgumentException("Cart is empty.");
            Map<String, MenuStock> menu = menus.getOrDefault(restaurantId, Map.of());
            for (CartItem line : cart) {
                if (line.quantity() <= 0) throw new IllegalArgumentException("Invalid quantity.");
                held.merge(line.item().id(), line.quantity(), Math::addExact);
            }
            double total = 0;
            for (var entry : held.entrySet()) {
                MenuStock item = menu.get(entry.getKey());
                if (item == null || item.quantity() < entry.getValue()) throw new IllegalStateException("Selected items are out of stock.");
                total += item.item().price() * entry.getValue();
            }
            adjust(restaurantId, held, -1);
            return total;
        }

        public void adjust(String restaurantId, Map<String, Integer> held, int direction) {
            held.forEach((id, quantity) -> menus.get(restaurantId).computeIfPresent(id,
                (key, stock) -> new MenuStock(stock.item(), stock.quantity() + direction * quantity)));
        }

        public void fireKitchenOrder(String restaurantId, String orderId, List<CartItem> items) {
            System.out.println("Kitchen preparing order " + orderId + " for restaurant " + restaurantId);
        }
    }

    public static class PaymentService {
        private final Map<String, Double> balances = new HashMap<>();

        public void fund(String customerId, double amount) { balances.merge(customerId, amount, Double::sum); }

        public boolean processPayment(String customerId, double amount) {
            if (!(amount > 0) || !Double.isFinite(amount) || balances.getOrDefault(customerId, 0.0) < amount) return false;
            fund(customerId, -amount);
            return true;
        }
    }

    public record Courier(String id, double distanceKm) {}

    public static class DeliveryPartnerService {
        private final Map<String, List<Courier>> nearby = new HashMap<>();

        public void register(String restaurantId, Courier courier) {
            nearby.computeIfAbsent(restaurantId, key -> new ArrayList<>()).add(courier);
        }

        public String assignNearestCourier(String restaurantId) {
            List<Courier> candidates = nearby.getOrDefault(restaurantId, List.of());
            Courier nearest = candidates.stream().min(Comparator.comparingDouble(Courier::distanceKm))
                .orElseThrow(() -> new IllegalStateException("No courier available."));
            candidates.remove(nearest);
            return nearest.id();
        }
    }

    // Facade Pattern unifying checkout workflows
    public static class FoodOrderFacade {
        private final RestaurantService restaurantService = new RestaurantService();
        private final PaymentService paymentService = new PaymentService();
        private final DeliveryPartnerService deliveryService = new DeliveryPartnerService();

        public record OrderConfirmation(String orderId, String courierId, double totalAmount) {}

        private final List<CustomerObserver> observers = new CopyOnWriteArrayList<>();

        public void addObserver(CustomerObserver observer) { observers.add(observer); }

        public synchronized OrderConfirmation placeOrder(String customerId, String restaurantId, List<CartItem> cart) {
            Map<String, Integer> held = new HashMap<>();
            double total = restaurantService.reserve(restaurantId, cart, held);
            boolean paid = false;
            String courierId;
            try {
                paid = paymentService.processPayment(customerId, total);
                if (!paid) throw new IllegalStateException("Payment processing failed.");
                courierId = deliveryService.assignNearestCourier(restaurantId);
            } catch (RuntimeException e) {
                if (paid) paymentService.fund(customerId, total);
                restaurantService.adjust(restaurantId, held, 1);
                throw e;
            }
            String orderId = "ORD-" + UUID.randomUUID().toString().substring(0, 8);
            notifyCustomer(customerId, orderId, "CONFIRMED");
            restaurantService.fireKitchenOrder(restaurantId, orderId, cart);
            notifyCustomer(customerId, orderId, "PREPARING");
            notifyCustomer(customerId, orderId, "COURIER_ASSIGNED");
            return new OrderConfirmation(orderId, courierId, total);
        }

        private void notifyCustomer(String customerId, String orderId, String status) {
            for (CustomerObserver observer : observers) {
                try {
                    observer.onStatus(customerId, orderId, status);
                } catch (RuntimeException e) {
                    System.err.println("Customer notification failed: " + e.getMessage());
                }
            }
        }
    }
}
```

#### Output

```text
Menu items: 2
Rolled back: No courier available.
customer-1 ORD-385ab8ef: CONFIRMED
Kitchen preparing order ORD-385ab8ef for restaurant restaurant-1
customer-1 ORD-385ab8ef: PREPARING
customer-1 ORD-385ab8ef: COURIER_ASSIGNED
Order ORD-385ab8ef assigned to courier-near; total: 24.00
```

The order ID is randomly generated. Courier IDs are fixed in this example.

#### What the Food Delivery methods do

- `FoodDeliveryDemo.main(args)` lists menu items and attempts a checkout without couriers, then retries with couriers. The successful retry demonstrates that the first attempt returned both the stock and payment.
- `FoodItem` stores a menu entry, `CartItem` a selected quantity, and `RestaurantService.MenuStock` a menu item with available quantity. `addMenuItem()` and `menu()` expose the restaurant catalog. `reserve()` validates grouped quantities and deducts stock, `adjust()` can restore it, and `fireKitchenOrder()` prints a kitchen ticket.
- `PaymentService.fund()` updates demo balances; `processPayment()` debits a funded account. `DeliveryPartnerService.register()` stores `Courier` candidates by restaurant; `assignNearestCourier()` chooses and removes the closest one.
- `FoodOrderFacade.addObserver()` registers customer callbacks. Synchronized `placeOrder()` reserves, charges, and allocates a courier; it restores stock and funds if checkout fails before confirmation. `notifyCustomer()` calls `CustomerObserver.onStatus()` for confirmation, preparation, and courier assignment; the returned `OrderConfirmation` contains order, courier, and total.

---

### 3.4 Inventory & Shopping Cart System

#### Problem Overview
Design an e-commerce shopping cart and inventory engine handling:
- Multi-item shopping carts with dynamic coupon stacking (e.g., 20% off plus \$5 seasonal voucher).
- **Flash Sale Concurrency**: Prevent overselling stock under massive concurrent checkout waves.
- Temporary inventory reservations with automatic TTL release if checkout is abandoned.

#### Core Domain Model & Design Patterns
- **Patterns**: `Decorator` pattern for layered discount calculation; Atomic stock decrement via `AtomicInteger` or Compare-And-Swap.

#### Production-Ready Java Implementation

```java
import java.time.Duration;
import java.time.Instant;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class InventoryCartDemo {

    public static void main(String[] args) {
        try (ProductInventory inventory = new ProductInventory("SKU-1", 5)) {
            runCart(inventory);
        }
    }

    private static void runCart(ProductInventory inventory) {
        Cart cart = new Cart();
        cart.add(new CartLine(inventory.getSku(), 2, 25.00));
        inventory.reserve("EXPIRES", 1, Duration.ofMillis(50));
        System.out.println("Released expired " + inventory.getSku() + " units: " + inventory.awaitExpiry());
        String reservationId = "RES-1";
        if (inventory.reserve(reservationId, 2, Duration.ofMinutes(10))) {
            System.out.println("Stock after reservation: " + inventory.getStock());
            CartPriceCalculator pricing =
                new FixedCouponDiscountDecorator(new PercentageDiscountDecorator(new BaseCartPrice(), 0.20), 5.00);
            System.out.printf("Total after 20%% off and a 5.00 voucher: %.2f%n", pricing.calculateTotal(cart.subtotal()));
            inventory.commit(reservationId);
            System.out.println("Stock after checkout: " + inventory.getStock());
        }
    }

    public record CartLine(String sku, int quantity, double unitPrice) {}

    public static class Cart {
        private final List<CartLine> lines = new ArrayList<>();
        public void add(CartLine line) {
            if (line.quantity() <= 0 || !Double.isFinite(line.unitPrice()) || line.unitPrice() < 0) {
                throw new IllegalArgumentException("Invalid cart line.");
            }
            lines.add(line);
        }
        public double subtotal() { return lines.stream().mapToDouble(line -> line.quantity() * line.unitPrice()).sum(); }
    }

    public static class ProductInventory implements AutoCloseable {
        private final ScheduledExecutorService sweeper = Executors.newSingleThreadScheduledExecutor();
        private final CompletableFuture<Integer> firstExpiry = new CompletableFuture<>();
        private final String sku;
        private final AtomicInteger availableStock;
        private final ConcurrentHashMap<String, ReservationMetadata> activeReservations = new ConcurrentHashMap<>();

        public record ReservationMetadata(int quantity, Instant expiresAt) {
            public boolean isExpired() { return Instant.now().isAfter(expiresAt); }
        }

        public ProductInventory(String sku, int initialStock) {
            this.sku = sku;
            this.availableStock = new AtomicInteger(initialStock);
            sweeper.scheduleWithFixedDelay(this::releaseExpired, 25, 25, TimeUnit.MILLISECONDS);
        }

        public String getSku() { return sku; }

        public int awaitExpiry() {
            return firstExpiry.orTimeout(5, TimeUnit.SECONDS).join();
        }

        @Override public void close() { sweeper.shutdownNow(); }

        private synchronized void releaseExpired() {
            int released = 0;
            Iterator<ReservationMetadata> it = activeReservations.values().iterator();
            while (it.hasNext()) {
                ReservationMetadata reservation = it.next();
                if (reservation.isExpired()) {
                    it.remove();
                    released += reservation.quantity();
                }
            }
            if (released > 0) {
                availableStock.addAndGet(released);
                firstExpiry.complete(released);
            }
        }

        public synchronized boolean reserve(String reservationId, int quantity, Duration ttl) {
            if (quantity <= 0 || ttl.isNegative() || ttl.isZero() || activeReservations.containsKey(reservationId)) {
                throw new IllegalArgumentException("Invalid or duplicate reservation.");
            }
            Instant expiresAt = Instant.now().plus(ttl);
            while (true) {
                int current = availableStock.get();
                if (current < quantity) return false;
                if (availableStock.compareAndSet(current, current - quantity)) {
                    activeReservations.put(reservationId, new ReservationMetadata(quantity, expiresAt));
                    return true;
                }
            }
        }

        public synchronized void commit(String reservationId) {
            ReservationMetadata reservation = activeReservations.remove(reservationId);
            if (reservation == null) throw new IllegalStateException("No live reservation.");
            if (reservation.isExpired()) {
                availableStock.addAndGet(reservation.quantity());
                throw new IllegalStateException("Reservation expired.");
            }
        }

        public synchronized void rollback(String reservationId) {
            ReservationMetadata meta = activeReservations.remove(reservationId);
            if (meta != null) {
                availableStock.addAndGet(meta.quantity());
            }
        }

        public int getStock() { return availableStock.get(); }
    }

    // Decorator for Cart Discount Rules
    public interface CartPriceCalculator {
        double calculateTotal(double subtotal);
    }

    public static class BaseCartPrice implements CartPriceCalculator {
        @Override public double calculateTotal(double subtotal) { return subtotal; }
    }

    public static class PercentageDiscountDecorator implements CartPriceCalculator {
        private final CartPriceCalculator wrapped;
        private final double discountPercent; // e.g. 0.15 for 15%

        public PercentageDiscountDecorator(CartPriceCalculator wrapped, double discountPercent) {
            this.wrapped = wrapped;
            this.discountPercent = discountPercent;
        }

        @Override
        public double calculateTotal(double subtotal) {
            double current = wrapped.calculateTotal(subtotal);
            return current * (1.0 - discountPercent);
        }
    }

    public static class FixedCouponDiscountDecorator implements CartPriceCalculator {
        private final CartPriceCalculator wrapped;
        private final double fixedDeduction;

        public FixedCouponDiscountDecorator(CartPriceCalculator wrapped, double fixedDeduction) {
            this.wrapped = wrapped;
            this.fixedDeduction = fixedDeduction;
        }

        @Override
        public double calculateTotal(double subtotal) {
            double current = wrapped.calculateTotal(subtotal);
            return Math.max(0.0, current - fixedDeduction);
        }
    }
}
```

#### Output

```text
Released expired SKU-1 units: 1
Stock after reservation: 3
Total after 20% off and a 5.00 voucher: 35.00
Stock after checkout: 3
```

#### What the Inventory and Shopping Cart methods do

- `InventoryCartDemo.main(args)` builds a cart line, waits for a short hold to return stock, and prices and commits a separate checkout.
- `CartLine` stores SKU, quantity, and unit price. `Cart.add()` validates and stores lines; `subtotal()` totals their extended prices. `ProductInventory.getSku()` identifies the stocked product.
- `ProductInventory.reserve()` validates quantity, ID, and lifetime before deducting stock. `ReservationMetadata.isExpired()` checks the deadline. `releaseExpired()` periodically removes expired holds and restores stock. Synchronization makes expiry, `commit()`, and `rollback()` mutually exclusive; an expired reservation cannot be committed. `awaitExpiry()` demonstrates actual background restoration, `getStock()` reads available units, and `close()` stops cleanup.
- `CartPriceCalculator.calculateTotal()` defines the pricing contract. `BaseCartPrice` returns the subtotal; `PercentageDiscountDecorator` and `FixedCouponDiscountDecorator` apply stacked rules in wrapper order.

---

# 4. Board & Turn-Based Games

Focuses on: **Turn-based player queue state machines**, **Polymorphic move validation**, **Command pattern for undo/redo**, and **$O(1)$ board win evaluation algorithms**.

---

### 4.1 Snake and Ladder

#### Problem Overview
Design a modular, extensible Snake and Ladder game supporting:
- Configurable board size (default 1 to 100) with dynamic snakes (`start > end`) and ladders (`start < end`).
- Multi-player turn management using a cyclic FIFO queue.
- Pluggable dice rolling strategy (fair 6-sided dice, multi-dice, or rigged dice for testing).
- Rules: Exact roll required to reach cell 100; consecutive 6s rules (optional).

#### Core Domain Model & Design Patterns
- **Patterns**: `Strategy` (Dice rolling), `Queue` (Cyclic player turns).

#### Production-Ready Java Implementation

```java
import java.util.*;
import java.util.concurrent.ThreadLocalRandom;

public class SnakeAndLadderDemo {

    public static void main(String[] args) {
        System.out.println("Two standard dice rolled: " + new MultiDice(2, new StandardDice()).roll());
        Player alice = new Player("Alice");
        Player bob = new Player("Bob");
        Deque<Integer> rolls = new ArrayDeque<>(List.of(3, 4, 5, 6, 5));
        SnakeAndLadderGame game = new SnakeAndLadderGame(
            100, List.of(new Jump(3, 90), new Jump(4, 1)), List.of(alice, bob), rolls::removeFirst);

        while (!game.isGameOver()) {
            game.playTurn();
            System.out.printf("Positions: Alice=%d, Bob=%d%n", alice.getPosition(), bob.getPosition());
        }
        Player tester = new Player("Tester");
        Player next = new Player("Next");
        Deque<Integer> sixes = new ArrayDeque<>(List.of(6, 6, 6, 2));
        SnakeAndLadderGame bonus = new SnakeAndLadderGame(100, List.of(), List.of(tester, next), sixes::removeFirst, true);
        for (int i = 0; i < 4; i++) bonus.playTurn();
        System.out.println("Position after three consecutive sixes: " + tester.getPosition());
        System.out.println("Next player's position: " + next.getPosition());
    }

    public record Jump(int start, int end) {
        public Jump {
            if (start == end) throw new IllegalArgumentException("Jump start and end cannot be identical.");
        }
        public boolean isSnake() { return start > end; }
        public boolean isLadder() { return start < end; }
    }

    public static class Player {
        private final String name;
        private int position = 0;

        public Player(String name) { this.name = name; }
        public String getName() { return name; }
        public int getPosition() { return position; }
        public void setPosition(int position) { this.position = position; }
    }

    public interface DiceStrategy {
        int roll();
    }

    public static class StandardDice implements DiceStrategy {
        @Override public int roll() {
            return ThreadLocalRandom.current().nextInt(1, 7);
        }
    }

    public record MultiDice(int count, DiceStrategy die) implements DiceStrategy {
        public MultiDice {
            if (count < 1) throw new IllegalArgumentException("At least one die is required.");
        }

        @Override public int roll() {
            int sum = 0;
            for (int i = 0; i < count; i++) sum += die.roll();
            return sum;
        }
    }

    public static class SnakeAndLadderGame {
        private final int boardSize;
        private final Map<Integer, Integer> jumps = new HashMap<>();
        private final Deque<Player> players = new ArrayDeque<>();
        private final DiceStrategy dice;
        private Player winner = null;
        private final boolean bonusSixes;
        private int consecutiveSixes;

        public SnakeAndLadderGame(int boardSize, List<Jump> jumpList, List<Player> playerList, DiceStrategy dice) {
            this(boardSize, jumpList, playerList, dice, false);
        }

        public SnakeAndLadderGame(int boardSize, List<Jump> jumpList, List<Player> playerList, DiceStrategy dice, boolean bonusSixes) {
            this.boardSize = boardSize;
            this.bonusSixes = bonusSixes;
            for (Jump j : jumpList) jumps.put(j.start(), j.end());
            players.addAll(playerList);
            this.dice = dice;
        }

        public boolean isGameOver() { return winner != null; }

        public void playTurn() {
            if (isGameOver()) throw new IllegalStateException("Game is already over. Winner: " + winner.getName());

            Player current = players.pollFirst();
            int roll = dice.roll();
            if (bonusSixes && roll == 6 && ++consecutiveSixes == 3) {
                consecutiveSixes = 0;
                players.addLast(current);
                return;
            }
            int nextPos = current.getPosition() + roll;

            if (nextPos <= boardSize) {
                // Check snake or ladder jump
                if (jumps.containsKey(nextPos)) {
                    nextPos = jumps.get(nextPos);
                }
                current.setPosition(nextPos);

                if (current.getPosition() == boardSize) {
                    winner = current;
                    System.out.println("🎉 Player " + current.getName() + " wins the game!");
                    return;
                }
            }
            if (bonusSixes && roll == 6) {
                players.addFirst(current);
            } else {
                consecutiveSixes = 0;
                players.addLast(current);
            }
        }

        public Player getWinner() { return winner; }
    }
}
```

#### Output

```text
Two standard dice rolled: 9
Positions: Alice=90, Bob=0
Positions: Alice=90, Bob=1
Positions: Alice=95, Bob=1
Positions: Alice=95, Bob=7
🎉 Player Alice wins the game!
Positions: Alice=100, Bob=7
Position after three consecutive sixes: 12
Next player's position: 2
```

The two-dice roll is random; the scripted game and bonus-rule example are repeatable.

#### What the Snake and Ladder methods do

- `SnakeAndLadderDemo.main(args)` rolls two dice, runs the original scripted game, and separately demonstrates the optional three-sixes rule.
- `Jump` holds the start and end and rejects identical squares; `isSnake()` and `isLadder()` classify direction. `Player` owns a name and mutable board position, with basic getters and `setPosition()`.
- `DiceStrategy.roll()` defines a source of rolls. `StandardDice` uses a fair six-sided roll; `MultiDice` sums the configured number of rolls. The demo also uses method references for scripted rolls.
- `SnakeAndLadderGame.playTurn()` applies the exact-finish and jump rules and rotates the players. With bonus sixes enabled, the first two consecutive sixes give extra rolls; the third forfeits its move. `isGameOver()` and `getWinner()` expose the result.

---

### 4.2 Chess Game

#### Problem Overview
Design an extensible object-oriented Chess game engine:
- 8 × 8 grid of spots with two players (`WHITE` and `BLACK`).
- Polymorphic movement rules for each piece type: `King`, `Queen`, `Rook`, `Bishop`, `Knight`, `Pawn`.
- **Command Pattern**: Encapsulate every move as a command object to support move history logging, undo/redo, and replay features.

#### Core Domain Model & Design Patterns
- **Patterns**: `Command` (Move execution & undo), `Strategy` / Subclass Polymorphism (`Piece.canMove()`), `State` (`Check`, `Checkmate`, `Stalemate`).

#### Production-Ready Java Implementation

```java
import java.util.*;

public class ChessDemo {

    public static void main(String[] args) {
        Piece[][] board = new Piece[8][8];
        Knight knight = new Knight(Color.WHITE);
        Rook rook = new Rook(Color.BLACK);
        board[0][1] = knight;
        board[2][2] = rook;

        MoveCommand move = new MoveCommand(board, new Spot(0, 1), new Spot(2, 2));
        MoveHistory history = new MoveHistory();
        if (history.play(move)) {
            System.out.println("White knight captured black rook: " + rook.isKilled());
            history.undo();
            System.out.println("Black rook restored: " + (board[2][2] == rook && !rook.isKilled()));
            System.out.println("Capture replayed: " + history.redo());
        }

        Piece[][] checkBoard = new Piece[8][8];
        checkBoard[0][4] = new King(Color.WHITE);
        checkBoard[7][4] = new Rook(Color.BLACK);
        checkBoard[4][4] = new Bishop(Color.WHITE);
        System.out.println("Blocked rook check: " + isInCheck(checkBoard, Color.WHITE));
        checkBoard[4][4] = null;
        System.out.println("Open rook check: " + isInCheck(checkBoard, Color.WHITE));
        checkBoard[0][4] = null;
        checkBoard[1][0] = new Pawn(Color.WHITE);
        checkBoard[5][0] = new Queen(Color.WHITE);
        System.out.println("Pawn advances: " + history.play(new MoveCommand(checkBoard, new Spot(1, 0), new Spot(3, 0))));
        System.out.println("Queen moves diagonally: " + history.play(new MoveCommand(checkBoard, new Spot(5, 0), new Spot(6, 1))));
        checkBoard[0][4] = new King(Color.WHITE);
        System.out.println("King steps out of check: " + history.play(new MoveCommand(checkBoard, new Spot(0, 4), new Spot(0, 3))));
        System.out.println("Invalid destination allowed: " + history.play(new MoveCommand(checkBoard, new Spot(0, 3), new Spot(8, 3))));
        checkBoard[3][6] = new Bishop(Color.BLACK);
        System.out.println("Bishop moves diagonally: " + history.play(new MoveCommand(checkBoard, new Spot(3, 6), new Spot(2, 5))));
    }

    public enum Color { WHITE, BLACK }

    public record Spot(int row, int col) {
        public boolean isValid() { return row >= 0 && row < 8 && col >= 0 && col < 8; }
    }

    public static abstract class Piece {
        private final Color color;
        private boolean killed = false;

        public Piece(Color color) { this.color = color; }
        public Color getColor() { return color; }
        public boolean isKilled() { return killed; }
        public void setKilled(boolean killed) { this.killed = killed; }

        public abstract boolean canMove(Spot start, Spot end, Piece destinationPiece);
    }

    public static class Rook extends Piece {
        public Rook(Color color) { super(color); }
        @Override
        public boolean canMove(Spot start, Spot end, Piece destinationPiece) {
            if (destinationPiece != null && destinationPiece.getColor() == getColor()) return false;
            return start.row() == end.row() || start.col() == end.col();
        }
    }

    public static class Knight extends Piece {
        public Knight(Color color) { super(color); }
        @Override
        public boolean canMove(Spot start, Spot end, Piece destinationPiece) {
            if (destinationPiece != null && destinationPiece.getColor() == getColor()) return false;
            int dr = Math.abs(start.row() - end.row());
            int dc = Math.abs(start.col() - end.col());
            return (dr == 1 && dc == 2) || (dr == 2 && dc == 1);
        }
    }

    public static class King extends Piece {
        public King(Color color) { super(color); }
        @Override public boolean canMove(Spot start, Spot end, Piece target) {
            return (target == null || target.getColor() != getColor())
                && Math.max(Math.abs(start.row() - end.row()), Math.abs(start.col() - end.col())) == 1;
        }
    }

    public static class Bishop extends Piece {
        public Bishop(Color color) { super(color); }
        @Override public boolean canMove(Spot start, Spot end, Piece target) {
            return (target == null || target.getColor() != getColor())
                && Math.abs(start.row() - end.row()) == Math.abs(start.col() - end.col());
        }
    }

    public static class Queen extends Piece {
        public Queen(Color color) { super(color); }
        @Override public boolean canMove(Spot start, Spot end, Piece target) {
            int rows = Math.abs(start.row() - end.row());
            int cols = Math.abs(start.col() - end.col());
            return (target == null || target.getColor() != getColor()) && (rows == 0 || cols == 0 || rows == cols);
        }
    }

    public static class Pawn extends Piece {
        public Pawn(Color color) { super(color); }
        @Override public boolean canMove(Spot start, Spot end, Piece target) {
            int direction = getColor() == Color.WHITE ? 1 : -1;
            int rows = end.row() - start.row();
            int cols = Math.abs(end.col() - start.col());
            if (target != null) return target.getColor() != getColor() && rows == direction && cols == 1;
            int home = getColor() == Color.WHITE ? 1 : 6;
            return cols == 0 && (rows == direction || start.row() == home && rows == 2 * direction);
        }
    }

    private static boolean clearPath(Piece[][] board, Spot start, Spot end) {
        int dr = Integer.compare(end.row(), start.row());
        int dc = Integer.compare(end.col(), start.col());
        for (int row = start.row() + dr, col = start.col() + dc;
                row != end.row() || col != end.col(); row += dr, col += dc) {
            if (board[row][col] != null) return false;
        }
        return true;
    }

    private static boolean canReach(Piece[][] board, Spot start, Spot end) {
        if (!start.isValid() || !end.isValid() || start.equals(end)) return false;
        Piece piece = board[start.row()][start.col()];
        return piece != null && piece.canMove(start, end, board[end.row()][end.col()])
            && (piece instanceof Knight || clearPath(board, start, end));
    }

    public static boolean isInCheck(Piece[][] board, Color color) {
        for (int row = 0; row < 8; row++) {
            for (int col = 0; col < 8; col++) {
                if (!(board[row][col] instanceof King king) || king.getColor() != color) continue;
                Spot target = new Spot(row, col);
                for (int r = 0; r < 8; r++) {
                    for (int c = 0; c < 8; c++) {
                        Piece enemy = board[r][c];
                        if (enemy != null && enemy.getColor() != color && canReach(board, new Spot(r, c), target)) return true;
                    }
                }
            }
        }
        return false;
    }

    public static class MoveHistory {
        private final Deque<ChessCommand> past = new ArrayDeque<>();
        private final Deque<ChessCommand> future = new ArrayDeque<>();

        public boolean play(ChessCommand command) {
            if (!command.execute()) return false;
            past.push(command);
            future.clear();
            return true;
        }

        public boolean undo() {
            if (past.isEmpty()) return false;
            ChessCommand command = past.pop();
            command.undo();
            future.push(command);
            return true;
        }

        public boolean redo() {
            if (future.isEmpty() || !future.peek().execute()) return false;
            past.push(future.pop());
            return true;
        }
    }

    // Command Pattern for Undoable Moves
    public interface ChessCommand {
        boolean execute();
        void undo();
    }

    public static class MoveCommand implements ChessCommand {
        private final Piece[][] board;
        private final Spot start;
        private final Spot end;
        private Piece capturedPiece;

        public MoveCommand(Piece[][] board, Spot start, Spot end) {
            this.board = board;
            this.start = start;
            this.end = end;
        }

        @Override
        public boolean execute() {
            if (!canReach(board, start, end)) return false;
            Piece moving = board[start.row()][start.col()];

            capturedPiece = board[end.row()][end.col()];
            if (capturedPiece instanceof King) return false;

            if (capturedPiece != null) capturedPiece.setKilled(true);
            board[end.row()][end.col()] = moving;
            board[start.row()][start.col()] = null;
            if (isInCheck(board, moving.getColor())) {
                undo();
                return false;
            }
            return true;
        }

        @Override
        public void undo() {
            Piece moved = board[end.row()][end.col()];
            board[start.row()][start.col()] = moved;
            board[end.row()][end.col()] = capturedPiece;
            if (capturedPiece != null) capturedPiece.setKilled(false);
        }
    }
}
```

#### Output

```text
White knight captured black rook: true
Black rook restored: true
Capture replayed: true
Blocked rook check: false
Open rook check: true
Pawn advances: true
Queen moves diagonally: true
King steps out of check: true
Invalid destination allowed: false
Bishop moves diagonally: true
```

#### What the Chess methods do

- `ChessDemo.main(args)` captures and restores a piece, redoes the capture, demonstrates blocked and open lines of check, exercises movement for the new pieces, and rejects an off-board move.
- `Color` identifies the two sides. `Spot.isValid()` checks board coordinates. `Piece` exposes color and capture state and defines `canMove()`: `Rook` moves orthogonally; `Bishop` diagonally; `Queen` either way; `Knight` jumps in an L; `King` moves one square; `Pawn` moves forward and captures diagonally.
- `canReach()` validates coordinates, geometry, and intervening squares through `clearPath()`; knights skip that path check. `isInCheck()` checks whether an enemy attacks the selected king. The demo does not implement special moves or a full checkmate/stalemate engine.
- `ChessCommand` defines `execute()` and `undo()`. `MoveCommand` applies a valid move, rolls it back if it leaves the mover in check, and restores any captured piece on undo. `MoveHistory.play()` records successful moves, `undo()` reverses the last move, and `redo()` replays the most recently undone move.

---

### 4.3 Tic-Tac-Toe (N x N Scalable)

#### Problem Overview
Design a generalized N × N Tic-Tac-Toe game engine:
- Scalable to any grid dimension N (e.g., 3 × 3, 5 × 5, 1000 × 1000).
- Support two players (`X` and `O`).
- **$O(1)$ Win Verification**: Check whether a player has won in constant time without inspecting all $N^2$ cells or running loops across rows/columns.

#### Core Domain Model & Design Patterns
- **Algorithm**: Maintain integer frequency arrays for row and column sums, and two integer variables for the main and anti-diagonals.
  - Player 1 places `+1`, Player 2 places `-1`.
  - Win condition: When any row, col, diag, or anti-diag sum reaches $+N$ (Player 1) or $-N$ (Player 2).

#### Production-Ready Java Implementation

```java
import java.util.HashSet;
import java.util.Set;

public class TicTacToeDemo {

    public static void main(String[] args) {
        TicTacToeEngine game = new TicTacToeEngine(3);
        game.makeMove(0, 0, PlayerPiece.X);
        try {
            game.makeMove(0, 0, PlayerPiece.O);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
        try {
            game.makeMove(0, 1, PlayerPiece.X);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
        game.makeMove(1, 0, PlayerPiece.O);
        game.makeMove(0, 1, PlayerPiece.X);
        game.makeMove(1, 1, PlayerPiece.O);
        int result = game.makeMove(0, 2, PlayerPiece.X);
        System.out.println("Game result: " + switch (result) {
            case 1 -> "X wins";
            case 2 -> "O wins";
            case -1 -> "draw";
            default -> "in progress";
        });
    }

    public enum PlayerPiece {
        X(1), O(-1);
        private final int value;
        PlayerPiece(int value) { this.value = value; }
        public int getValue() { return value; }
    }

    public static class TicTacToeEngine {
        private final int size;
        private final int[] rowSums;
        private final int[] colSums;
        private int diagSum = 0;
        private int antiDiagSum = 0;
        private long totalMoves = 0;
        private final Set<Long> occupied = new HashSet<>();
        private PlayerPiece next = PlayerPiece.X;
        private boolean isFinished = false;

        public TicTacToeEngine(int size) {
            if (size < 1) throw new IllegalArgumentException("Board size must be positive.");
            this.size = size;
            this.rowSums = new int[size];
            this.colSums = new int[size];
        }

        /**
         * Validates and records a move. Returns:
         * 1 if Player X wins,
         * 2 if Player O wins,
         * 0 if the game continues,
         * -1 if the game is a draw.
         * Uses a fixed number of win counters per move and a hash set of occupied squares.
         */
        public int makeMove(int row, int col, PlayerPiece piece) {
            if (isFinished) throw new IllegalStateException("Game already finished.");
            if (row < 0 || row >= size || col < 0 || col >= size) {
                throw new IllegalArgumentException("Coordinate out of bounds.");
            }

            if (piece != next) throw new IllegalArgumentException("It is " + next + "'s turn.");
            if (!occupied.add((long) row * size + col)) throw new IllegalArgumentException("Square already occupied.");
            next = piece == PlayerPiece.X ? PlayerPiece.O : PlayerPiece.X;
            int val = piece.getValue();
            rowSums[row] += val;
            colSums[col] += val;

            if (row == col) diagSum += val;
            if (row + col == size - 1) antiDiagSum += val;

            totalMoves++;
            int target = val * size;

            if (rowSums[row] == target || colSums[col] == target || diagSum == target || antiDiagSum == target) {
                isFinished = true;
                return piece == PlayerPiece.X ? 1 : 2;
            }

            if (totalMoves == (long) size * size) {
                isFinished = true;
                return -1; // Draw
            }

            return 0; // In progress
        }
    }
}
```

#### Output

```text
Square already occupied.
It is O's turn.
Game result: X wins
```

#### What the Tic-Tac-Toe methods do

- `TicTacToeDemo.main(args)` demonstrates rejection of an occupied square and an out-of-turn move before completing an X win.
- `PlayerPiece.getValue()` maps X and O to plus and minus one. `TicTacToeEngine` validates the board size, tracks the next piece and occupied squares, and maintains row, column, and diagonal counters.
- `makeMove()` rejects invalid, repeated, or out-of-order moves without changing the board, then updates the counters to determine a win, draw, or continuation. The win check still reads a fixed number of counters; occupancy storage grows with the number of moves.

---

# 5. Core Backend Infrastructure

Focuses on: **Thread safety**, **low-latency concurrency primitives**, **asynchronous task buffering**, and **distributed systems building blocks**.

---

### 5.1 Thread-Safe LRU / LFU Cache with TTL

#### Problem Overview
Design a high-throughput, in-memory generic cache:
- $O(1)$ time complexity for both `get(key)` and `put(key, value)`.
- Evict Least Recently Used (LRU) entry when cache capacity is exceeded.
- **Time-to-Live (TTL)** support: Expire entries after a specified duration.
- High concurrent read throughput using `ReentrantReadWriteLock`.

#### Core Domain Model & Design Patterns
- **Data Structures**: Hash map for $O(1)$ key lookups + custom Doubly Linked List for $O(1)$ node promotion and eviction.
- **Concurrency**: `ReentrantReadWriteLock` allows concurrent reader threads while serializing writes.

#### Production-Ready Java Implementation

```java
import java.time.Duration;
import java.time.Instant;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.locks.ReentrantReadWriteLock;

public class ThreadSafeLruCache<K, V> implements AutoCloseable {

    public static void main(String[] args) throws InterruptedException {
        try (ThreadSafeLruCache<String, String> cache = new ThreadSafeLruCache<>(2)) {
            runLru(cache);
        }
        LfuCache<String, String> lfu = new LfuCache<>(2);
        lfu.put("a", "Alpha");
        lfu.put("b", "Beta");
        lfu.get("a");
        lfu.get("a");
        lfu.get("b");
        lfu.put("c", "Gamma");
        System.out.println("LFU kept frequently used a: " + lfu.get("a"));
        System.out.println("b after LFU eviction: " + lfu.get("b"));
    }

    private static void runLru(ThreadSafeLruCache<String, String> cache) {
        cache.put("a", "Alpha", null);
        cache.put("b", "Beta", null);
        System.out.println("Access a: " + cache.get("a"));
        System.out.println("Read-only access to MRU a: " + cache.get("a"));
        cache.put("c", "Gamma", null);
        System.out.println("b after LRU eviction: " + cache.get("b"));

        cache.put("short-lived", "Temporary", Duration.ofMillis(50));
        System.out.println("Background expiry removed entries: " + cache.firstExpiry.orTimeout(5, TimeUnit.SECONDS).join());
        System.out.println("short-lived after TTL: " + cache.get("short-lived"));
    }

    private static class Node<K, V> {
        K key;
        V value;
        Instant expiresAt;
        Node<K, V> prev;
        Node<K, V> next;

        Node(K key, V value, Instant expiresAt) {
            this.key = key;
            this.value = value;
            this.expiresAt = expiresAt;
        }

        boolean isExpired() {
            return expiresAt != null && Instant.now().isAfter(expiresAt);
        }
    }

    private final int capacity;
    private final Map<K, Node<K, V>> map = new HashMap<>();
    private final Node<K, V> head = new Node<>(null, null, null);
    private final Node<K, V> tail = new Node<>(null, null, null);
    private final ReentrantReadWriteLock rwLock = new ReentrantReadWriteLock();

    private final ScheduledExecutorService sweeper = Executors.newSingleThreadScheduledExecutor();
    private final CompletableFuture<Integer> firstExpiry = new CompletableFuture<>();

    public ThreadSafeLruCache(int capacity) {
        if (capacity < 1) throw new IllegalArgumentException("Capacity must be positive.");
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
        sweeper.scheduleWithFixedDelay(this::removeExpired, 25, 25, TimeUnit.MILLISECONDS);
    }

    private void removeExpired() {
        rwLock.writeLock().lock();
        try {
            int removed = 0;
            Iterator<Node<K, V>> nodes = map.values().iterator();
            while (nodes.hasNext()) {
                Node<K, V> node = nodes.next();
                if (node.isExpired()) {
                    removeNode(node);
                    nodes.remove();
                    removed++;
                }
            }
            if (removed > 0) firstExpiry.complete(removed);
        } finally {
            rwLock.writeLock().unlock();
        }
    }

    @Override public void close() { sweeper.shutdownNow(); }

    public V get(K key) {
        rwLock.readLock().lock();
        try {
            Node<K, V> node = map.get(key);
            if (node == null) return null;
            if (node == head.next && !node.isExpired()) return node.value;
        } finally {
            rwLock.readLock().unlock();
        }
        rwLock.writeLock().lock();
        try {
            Node<K, V> node = map.get(key);
            if (node == null) return null;
            if (node.isExpired()) {
                removeNode(node);
                map.remove(key);
                return null;
            }
            moveToHead(node);
            return node.value;
        } finally {
            rwLock.writeLock().unlock();
        }
    }

    public void put(K key, V value, Duration ttl) {
        rwLock.writeLock().lock();
        try {
            Instant expiry = ttl != null ? Instant.now().plus(ttl) : null;
            Node<K, V> existing = map.get(key);
            if (existing != null) {
                existing.value = value;
                existing.expiresAt = expiry;
                moveToHead(existing);
                return;
            }

            if (map.size() >= capacity) {
                Node<K, V> lru = tail.prev;
                removeNode(lru);
                map.remove(lru.key);
            }

            Node<K, V> newNode = new Node<>(key, value, expiry);
            map.put(key, newNode);
            addFirst(newNode);
        } finally {
            rwLock.writeLock().unlock();
        }
    }

    private void addFirst(Node<K, V> node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }

    private void removeNode(Node<K, V> node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void moveToHead(Node<K, V> node) {
        removeNode(node);
        addFirst(node);
    }
    public static class LfuCache<K, V> {
        private record Entry<V>(V value, long frequency) {}
        private final int capacity;
        private final Map<K, Entry<V>> entries = new LinkedHashMap<>();

        public LfuCache(int capacity) {
            if (capacity < 1) throw new IllegalArgumentException("Capacity must be positive.");
            this.capacity = capacity;
        }

        public synchronized V get(K key) {
            Entry<V> entry = entries.remove(key);
            if (entry == null) return null;
            entries.put(key, new Entry<>(entry.value(), entry.frequency() + 1));
            return entry.value();
        }

        public synchronized void put(K key, V value) {
            Entry<V> existing = entries.remove(key);
            if (existing == null && entries.size() == capacity) {
                K victim = entries.entrySet().stream()
                    .min(Comparator.comparingLong(entry -> entry.getValue().frequency())).orElseThrow().getKey();
                entries.remove(victim);
            }
            entries.put(key, new Entry<>(value, existing == null ? 1 : existing.frequency() + 1));
        }
    }
}
```

#### Output

```text
Access a: Alpha
Read-only access to MRU a: Alpha
b after LRU eviction: null
Background expiry removed entries: 1
short-lived after TTL: null
LFU kept frequently used a: Alpha
b after LFU eviction: null
```

#### What the LRU Cache methods do

- `ThreadSafeLruCache.main(args)` demonstrates LRU eviction, an already-MRU read, background TTL removal, and LFU retaining an older but more frequently accessed entry.
- `ThreadSafeLruCache` combines a map and a doubly linked list of `Node` values. `Node.isExpired()` checks a deadline. `get()` takes the shared read lock for misses and live MRU hits, then rechecks under the write lock if a promotion or removal is needed. `put()` updates the map and recency order under the write lock.
- `addFirst()`, `removeNode()`, and `moveToHead()` maintain the list. `removeExpired()` scans and removes expired nodes under the write lock; `close()` stops the scheduled sweep.
- `LfuCache` uses `Entry` records for values and access counts. Its synchronized `get()` counts hits; `put()` scans for the lowest frequency when full, breaking ties in favor of evicting the oldest entry at that frequency. The standalone LFU example does not use TTL.

---

### 5.2 Rate Limiter (Token Bucket & Sliding Window)

#### Problem Overview
Design a thread-safe in-memory rate limiter supporting:
- **Token Bucket Algorithm**: Smooth continuous token refilling with burst tolerance up to bucket capacity.
- **Sliding Window Log Algorithm**: Exact request rate enforcement over a sliding time window.

#### Core Domain Model & Design Patterns
- **Patterns**: `Strategy` (Token Bucket vs Sliding Window).
- **Concurrency**: Fine-grained `ReentrantLock` with monotonic clock (`System.nanoTime()`) calculations.

#### Production-Ready Java Implementation

```java
import java.util.*;
import java.util.concurrent.ConcurrentLinkedQueue;
import java.util.concurrent.locks.ReentrantLock;

public class RateLimiterDemo {

    public static void main(String[] args) throws InterruptedException {
        RateLimiter bucket = new TokenBucketRateLimiter(2, 1.0);
        RateLimiter window = new SlidingWindowLogRateLimiter(2, 1000);

        List<Boolean> bucketResults = List.of(bucket.allowRequest(), bucket.allowRequest(), bucket.allowRequest());
        List<Boolean> windowResults = List.of(window.allowRequest(), window.allowRequest(), window.allowRequest());
        System.out.println("Token bucket: " + bucketResults);
        System.out.println("Sliding window: " + windowResults);
        Thread.sleep(1100);
        System.out.println("Token bucket after refill: " + bucket.allowRequest());
        System.out.println("Sliding window after expiry: " + window.allowRequest());
    }

    public interface RateLimiter {
        boolean allowRequest();
    }

    /**
     * Token Bucket Rate Limiter
     */
    public static class TokenBucketRateLimiter implements RateLimiter {
        private final long capacity;
        private final double refillTokensPerNano;
        private double availableTokens;
        private long lastRefillNanoTime;
        private final ReentrantLock lock = new ReentrantLock();

        public TokenBucketRateLimiter(long capacity, double tokensPerSecond) {
            this.capacity = capacity;
            this.refillTokensPerNano = tokensPerSecond / 1_000_000_000.0;
            this.availableTokens = capacity;
            this.lastRefillNanoTime = System.nanoTime();
        }

        @Override
        public boolean allowRequest() {
            lock.lock();
            try {
                refill();
                if (availableTokens >= 1.0) {
                    availableTokens -= 1.0;
                    return true;
                }
                return false;
            } finally {
                lock.unlock();
            }
        }

        private void refill() {
            long now = System.nanoTime();
            long elapsedNanos = now - lastRefillNanoTime;
            double tokensToAdd = elapsedNanos * refillTokensPerNano;
            this.availableTokens = Math.min(capacity, this.availableTokens + tokensToAdd);
            this.lastRefillNanoTime = now;
        }
    }

    /**
     * Sliding Window Log Rate Limiter
     */
    public static class SlidingWindowLogRateLimiter implements RateLimiter {
        private final int maxRequests;
        private final long windowNanos;
        private final Queue<Long> requestTimestamps = new ConcurrentLinkedQueue<>();
        private final ReentrantLock lock = new ReentrantLock();

        public SlidingWindowLogRateLimiter(int maxRequests, long windowMillis) {
            this.maxRequests = maxRequests;
            this.windowNanos = windowMillis * 1_000_000L;
        }

        @Override
        public boolean allowRequest() {
            lock.lock();
            try {
                long now = System.nanoTime();
                long boundary = now - windowNanos;

                while (!requestTimestamps.isEmpty() && requestTimestamps.peek() <= boundary) {
                    requestTimestamps.poll();
                }

                if (requestTimestamps.size() < maxRequests) {
                    requestTimestamps.add(now);
                    return true;
                }
                return false;
            } finally {
                lock.unlock();
            }
        }
    }
}
```

#### Output

```text
Token bucket: [true, true, false]
Sliding window: [true, true, false]
Token bucket after refill: true
Sliding window after expiry: true
```

Results depend on elapsed time between requests. This run made all three requests in quick succession.

#### What the Rate Limiter methods do

- `RateLimiterDemo.main(args)` sends a burst to both limiters, waits for recovery, and tries both again.
- `RateLimiter.allowRequest()` is the decision contract. `TokenBucketRateLimiter.refill()` derives available tokens from elapsed monotonic time; `allowRequest()` protects refill and token consumption with one lock.
- `SlidingWindowLogRateLimiter.allowRequest()` removes old timestamps, checks the remaining count, and records an accepted request under one lock. The queue is concurrent, but the lock keeps the whole admission decision atomic.

---

### 5.3 In-Memory Pub-Sub Broker

#### Problem Overview
Design a high-throughput, in-memory topic-based publish-subscribe broker (like Kafka / RabbitMQ):
- Multiple topics with broadcast to consumer groups.
- Independent offset tracking per consumer group.
- Asynchronous non-blocking message publishing and concurrent dispatching.

#### Core Domain Model & Design Patterns
- **Patterns**: `Observer` pattern, `Producer-Consumer` pattern using bounded `BlockingQueue`.
- **Concurrency**: `ConcurrentHashMap<String, Topic>` and atomic offsets via `AtomicLong`.

#### Production-Ready Java Implementation

```java
import java.time.Instant;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicLong;

public class PubSubBrokerDemo {

    public static void main(String[] args) {
        try (Broker broker = new Broker()) {
            Topic orders = broker.createTopic("orders", 4);
            Topic payments = broker.createTopic("payments", 4);
            CountDownLatch delivered = new CountDownLatch(3);
            Map<String, ConsumerGroup> groups = new TreeMap<>();
            for (var entry : Map.of("orders-a", orders, "orders-b", orders, "payments-a", payments).entrySet()) {
                ConsumerGroup group = new ConsumerGroup(entry.getKey(), entry.getValue().capacity);
                groups.put(group.getGroupId(), group);
                group.addSubscriber(new Subscriber() {
                    @Override public String getId() { return entry.getKey(); }

                    @Override public void onMessage(Message message) {
                        System.out.println(entry.getValue().topicName + "/" + getId() + ": " + message.payload());
                        delivered.countDown();
                    }
                });
                entry.getValue().registerConsumerGroup(group);
            }
            broker.publish("orders", new Message("MSG-1", "Order created", Instant.now()));
            broker.publish("payments", new Message("MSG-2", "Payment received", Instant.now()));
            if (!delivered.await(5, TimeUnit.SECONDS)) throw new IllegalStateException("Delivery timed out.");
            groups.forEach((id, group) -> System.out.println(id + " offset: " + group.getOffset()));
            showBackpressure(broker);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException(e);
        }
    }

    private static void showBackpressure(Broker broker) throws InterruptedException {
        Topic topic = broker.createTopic("bounded", 1);
        ConsumerGroup group = new ConsumerGroup("slow", 1);
        CountDownLatch started = new CountDownLatch(1);
        CountDownLatch release = new CountDownLatch(1);
        group.addSubscriber(new Subscriber() {
            @Override public String getId() { return "slow-subscriber"; }
            @Override public void onMessage(Message message) {
                started.countDown();
                try {
                    release.await();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            }
        });
        topic.registerConsumerGroup(group);
        try {
            topic.publish(new Message("1", "In progress", Instant.now()));
            if (!started.await(5, TimeUnit.SECONDS)) throw new IllegalStateException("Subscriber did not start.");
            topic.publish(new Message("2", "Queued", Instant.now()));
            try {
                topic.publish(new Message("3", "Rejected", Instant.now()));
                throw new AssertionError("Accepted a message with a full inbox.");
            } catch (IllegalStateException e) {
                System.out.println("Backpressure: " + e.getMessage());
            }
        } finally {
            release.countDown();
        }
    }

    public record Message(String messageId, String payload, Instant timestamp) {}

    public interface Subscriber {
        String getId();
        void onMessage(Message message);
    }

    public static class ConsumerGroup {
        private final String groupId;
        private final List<Subscriber> subscribers = new CopyOnWriteArrayList<>();
        private final AtomicLong offset = new AtomicLong(0);
        private final BlockingQueue<Message> inbox;
        private boolean registered;

        public ConsumerGroup(String groupId, int capacity) {
            this.groupId = groupId;
            this.inbox = new ArrayBlockingQueue<>(capacity);
        }
        public void addSubscriber(Subscriber sub) { subscribers.add(sub); }
        public List<Subscriber> getSubscribers() { return subscribers; }
        public AtomicLong getOffset() { return offset; }
        public String getGroupId() { return groupId; }
    }

    public static class Topic implements AutoCloseable {
        private final String topicName;
        private final int capacity;
        private final Map<String, ConsumerGroup> consumerGroups = new HashMap<>();
        private final ExecutorService dispatcherPool = Executors.newCachedThreadPool();
        private volatile boolean running = true;

        public Topic(String name, int capacity) {
            if (capacity < 1) throw new IllegalArgumentException("Capacity must be positive.");
            this.topicName = name;
            this.capacity = capacity;
        }

        public synchronized void registerConsumerGroup(ConsumerGroup group) {
            synchronized (group) {
                if (!running || group.registered || consumerGroups.containsKey(group.getGroupId())) {
                    throw new IllegalStateException("Cannot register this consumer group.");
                }
                group.registered = true;
                consumerGroups.put(group.getGroupId(), group);
                dispatcherPool.submit(() -> dispatchToGroup(group));
            }
        }

        public synchronized void publish(Message message) {
            Objects.requireNonNull(message);
            if (!running) throw new IllegalStateException("Topic closed.");
            if (consumerGroups.values().stream().anyMatch(group -> group.inbox.remainingCapacity() == 0)) {
                throw new IllegalStateException("A consumer inbox is full.");
            }
            for (ConsumerGroup group : consumerGroups.values()) group.inbox.add(message);
        }

        private void dispatchToGroup(ConsumerGroup group) {
            try {
                while (running || !group.inbox.isEmpty()) {
                    Message message = group.inbox.poll(50, TimeUnit.MILLISECONDS);
                    if (message == null) continue;
                    long offset = group.getOffset().getAndIncrement();
                    List<Subscriber> subscribers = List.copyOf(group.getSubscribers());
                    if (subscribers.isEmpty()) continue;
                    Subscriber subscriber = subscribers.get((int) (offset % subscribers.size()));
                    try {
                        subscriber.onMessage(message);
                    } catch (RuntimeException e) {
                        System.err.println("Subscriber " + subscriber.getId() + " failed: " + e.getMessage());
                    }
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }

        @Override public void close() {
            synchronized (this) {
                running = false;
                dispatcherPool.shutdown();
            }
            try {
                if (!dispatcherPool.awaitTermination(5, TimeUnit.SECONDS)) dispatcherPool.shutdownNow();
            } catch (InterruptedException e) {
                dispatcherPool.shutdownNow();
                Thread.currentThread().interrupt();
            }
        }
    }

    public static class Broker implements AutoCloseable {
        private final Map<String, Topic> topics = new HashMap<>();

        public Topic createTopic(String name, int capacity) {
            if (topics.containsKey(name)) throw new IllegalArgumentException("Duplicate topic.");
            Topic topic = new Topic(name, capacity);
            topics.put(topic.topicName, topic);
            return topic;
        }

        public void publish(String name, Message message) {
            Topic topic = topics.get(name);
            if (topic == null) throw new IllegalArgumentException("Unknown topic: " + name);
            topic.publish(message);
        }

        @Override public void close() { topics.values().forEach(Topic::close); }
    }
}
```

#### Output

```text
orders/orders-b: Order created
orders/orders-a: Order created
payments/payments-a: Payment received
orders-a offset: 1
orders-b offset: 1
payments-a offset: 1
Backpressure: A consumer inbox is full.
```

The first three delivery lines can appear in a different order because consumer groups run independently.

#### What the Pub-Sub Broker methods do

- `PubSubBrokerDemo.main(args)` routes two topics, broadcasts one to two groups, prints their offsets, and uses `showBackpressure()` to fill an inbox with a deliberately blocked subscriber.
- `Message` stores ID, payload, and timestamp. `Subscriber.getId()` identifies a recipient and `onMessage()` is its handler; the demo uses anonymous implementations.
- `ConsumerGroup.addSubscriber()` registers recipients; its getters expose the subscriber list, group ID, and atomic offset. Each group has a bounded inbox and an independent worker.
- `Broker.createTopic()` registers a topic by name; `publish()` routes by name. `Topic.registerConsumerGroup()` starts a worker once per group. `Topic.publish()` rejects if any target queue is full before enqueueing to all groups. `dispatchToGroup()` advances the group's offset, selects a subscriber in round-robin order, and invokes the callback. `close()` drains and stops workers.

---

### 5.4 Logger Framework

#### Problem Overview
Design a flexible, high-performance logging framework (like Logback or Log4j2):
- Support multiple log levels (`DEBUG`, `INFO`, `WARN`, `ERROR`).
- **Chain of Responsibility**: Filter log events based on logger severity threshold.
- Multiple pluggable log sinks (Console, File, Remote Service).
- **Asynchronous Non-Blocking Logging**: Application threads enqueue log events into a bounded `BlockingQueue`, serviced by a dedicated daemon background flush worker thread.

#### Core Domain Model & Design Patterns
- **Patterns**: `Chain of Responsibility` for level filtering; `Producer-Consumer` pattern with background worker.

#### Production-Ready Java Implementation

```java
import java.time.Instant;
import java.io.IOException;
import java.io.UncheckedIOException;
import java.net.InetSocketAddress;
import java.net.URI;
import java.net.http.*;
import java.nio.file.*;
import com.sun.net.httpserver.HttpServer;
import java.util.*;
import java.util.concurrent.*;

public class LoggerFrameworkDemo {

    public static void main(String[] args) throws IOException, InterruptedException {
        Path file = Files.createTempFile("case-study-log-", ".txt");
        List<String> received = new CopyOnWriteArrayList<>();
        HttpServer server = HttpServer.create(new InetSocketAddress("127.0.0.1", 0), 0);
        server.createContext("/logs", exchange -> {
            try (exchange) {
                byte[] body = exchange.getRequestBody().readAllBytes();
                received.add(new String(body, java.nio.charset.StandardCharsets.UTF_8));
                exchange.sendResponseHeaders(204, -1);
            }
        });
        server.start();
        try {
            AsyncLoggerEngine logger = new AsyncLoggerEngine(LogLevel.INFO);
            try {
                logger.addFilter(message -> !message.message().startsWith("Suppressed"));
                logger.addSink(new ConsoleSink());
                logger.addSink(new FileSink(file));
                logger.addSink(new RemoteSink(URI.create("http://127.0.0.1:" + server.getAddress().getPort() + "/logs")));
                logger.log(LogLevel.DEBUG, "This message is below the INFO threshold.");
                logger.log(LogLevel.WARN, "Suppressed by the second filter.");
                logger.log(LogLevel.INFO, "Order processing started.");
                logger.log(LogLevel.ERROR, "Sample payment failure.");
            } finally {
                logger.shutdown();
                logger.workerThread.join();
            }
            System.out.println("File events: " + Files.readAllLines(file).size());
            System.out.println("HTTP events: " + received.size());
        } finally {
            server.stop(0);
            Files.deleteIfExists(file);
        }
    }

    public enum LogLevel {
        DEBUG(1), INFO(2), WARN(3), ERROR(4);
        private final int severity;
        LogLevel(int severity) { this.severity = severity; }
        public boolean isApplicable(LogLevel incoming) { return incoming.severity >= this.severity; }
    }

    public record LogMessage(LogLevel level, String message, Instant timestamp, String threadName) {
        @Override
        public String toString() {
            return String.format("[%s] [%s] [%s] - %s", timestamp, threadName, level, message);
        }
    }

    public interface LogSink {
        void write(LogMessage logMessage);
    }

    public static class ConsoleSink implements LogSink {
        @Override public void write(LogMessage msg) { System.out.println(msg); }
    }

    public record FileSink(Path file) implements LogSink {
        @Override public void write(LogMessage message) {
            try {
                Files.writeString(file, message + System.lineSeparator(), StandardOpenOption.CREATE, StandardOpenOption.APPEND);
            } catch (IOException e) {
                throw new UncheckedIOException(e);
            }
        }
    }

    public static class RemoteSink implements LogSink {
        private final URI endpoint;
        private final HttpClient client = HttpClient.newHttpClient();

        public RemoteSink(URI endpoint) { this.endpoint = endpoint; }

        @Override public void write(LogMessage message) {
            HttpRequest request = HttpRequest.newBuilder(endpoint).timeout(java.time.Duration.ofSeconds(2))
                .POST(HttpRequest.BodyPublishers.ofString(message.toString())).build();
            try {
                int status = client.send(request, HttpResponse.BodyHandlers.discarding()).statusCode();
                if (status / 100 != 2) throw new IllegalStateException("Log endpoint returned " + status);
            } catch (IOException e) {
                throw new UncheckedIOException(e);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                throw new IllegalStateException(e);
            }
        }
    }

    public interface LogFilter {
        boolean accepts(LogMessage message);
    }

    public static class AsyncLoggerEngine {
        private final List<LogFilter> filters = new CopyOnWriteArrayList<>();
        private final List<LogSink> sinks = new CopyOnWriteArrayList<>();
        private final BlockingQueue<LogMessage> buffer = new ArrayBlockingQueue<>(10_000);
        private final Thread workerThread;
        private volatile boolean running = true;

        public AsyncLoggerEngine(LogLevel minLevel) {
            addFilter(message -> minLevel.isApplicable(message.level()));
            this.workerThread = new Thread(this::processLogs, "AsyncLoggerWorker");
            this.workerThread.setDaemon(true);
            this.workerThread.start();
        }

        public void addSink(LogSink sink) { sinks.add(sink); }

        public void addFilter(LogFilter filter) { filters.add(filter); }

        public void log(LogLevel level, String message) {
            LogMessage msg = new LogMessage(level, message, Instant.now(), Thread.currentThread().getName());
            for (LogFilter filter : filters) if (!filter.accepts(msg)) return;
            boolean accepted = buffer.offer(msg);
            if (!accepted) {
                System.err.println("Logger queue full! Dropping log message: " + message);
            }
        }

        private void processLogs() {
            while (running || !buffer.isEmpty()) {
                try {
                    LogMessage msg = buffer.poll(100, TimeUnit.MILLISECONDS);
                    if (msg != null) {
                        for (LogSink sink : sinks) {
                            try {
                                sink.write(msg);
                            } catch (RuntimeException e) {
                                System.err.println("Log sink failed: " + e.getMessage());
                            }
                        }
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    break;
                }
            }
        }

        public void shutdown() {
            this.running = false;
        }
    }
}
```

#### Output

```text
[2026-12-15T09:50:52.135763890Z] [main] [INFO] - Order processing started.
[2026-12-15T09:50:52.135822830Z] [main] [ERROR] - Sample payment failure.
File events: 2
HTTP events: 2
```

Log timestamps change between runs.

#### What the Logger Framework methods do

- `LoggerFrameworkDemo.main(args)` demonstrates threshold and custom filtering, then checks console, file, and HTTP delivery. The local HTTP receiver and temporary file are removed after the run.
- `LogLevel.isApplicable()` checks a severity threshold. `LogMessage.toString()` formats level, text, timestamp, and producing thread.
- `LogSink.write()` defines delivery. `ConsoleSink` prints; `FileSink` appends a line; `RemoteSink` posts a log record with an HTTP timeout. `LogFilter.accepts()` can independently reject a record.
- `AsyncLoggerEngine.addFilter()` and `addSink()` configure the chain and outputs. `log()` applies filters before offering the event to the bounded queue. `processLogs()` drains events on the worker and isolates sink failures. `shutdown()` requests a drain; the demo joins the worker before checking delivery.

---

### 5.5 Delayed Job Scheduler

#### Problem Overview
Design an in-memory delayed task execution system:
- Schedule tasks to run after a specific delay or at a target wall-clock timestamp.
- High-efficiency time-ordered queueing without busy-waiting polling loops.
- Support task cancellation before execution.
- Multi-threaded worker pool to execute scheduled jobs concurrently upon expiry.

#### Core Domain Model & Design Patterns
- **Data Structure**: Java `DelayQueue` (internally backed by a Priority Queue ordered by remaining delay).
- **Concurrency**: `ScheduledExecutorService` or custom worker pool using `DelayQueue.take()` (which sleeps the worker thread until the earliest job is ready to fire).

#### Production-Ready Java Implementation

```java
import java.time.Duration;
import java.time.Instant;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.function.Consumer;

public class DelayedJobSchedulerDemo {

    public static void main(String[] args) throws InterruptedException {
        DelayedJobScheduler scheduler = new DelayedJobScheduler(2);
        CountDownLatch completed = new CountDownLatch(1);
        try {
            DelayedTask reminder = scheduler.schedule("reminder", () -> System.out.println("Reminder sent"),
                Duration.ofMinutes(1));
            System.out.println("Reminder cancelled: " + reminder.cancel());

            System.out.println("Queue after cancellation: " + scheduler.delayQueue.size());
            scheduler.scheduleAt("confirmation", () -> {
                System.out.println("Confirmation sent");
                completed.countDown();
            }, Instant.now().plusMillis(100));

            if (!completed.await(5, TimeUnit.SECONDS)) {
                throw new IllegalStateException("Timed out waiting for confirmation.");
            }
        } finally {
            scheduler.shutdown();
        }
    }

    public static class DelayedTask implements Delayed {
        private final String taskId;
        private final Runnable task;
        private final Instant scheduledTime;
        private final AtomicBoolean cancelled = new AtomicBoolean(false);
        private final Consumer<DelayedTask> remove;
        private boolean submitted;

        public DelayedTask(String taskId, Runnable task, Instant scheduledTime, Consumer<DelayedTask> remove) {
            this.taskId = taskId;
            this.task = task;
            this.scheduledTime = scheduledTime;
            this.remove = remove;
        }

        public synchronized boolean cancel() {
            if (submitted || !cancelled.compareAndSet(false, true)) return false;
            remove.accept(this);
            return true;
        }

        private synchronized void submit(ExecutorService pool) {
            if (isCancelled()) return;
            pool.submit(getTask());
            submitted = true;
        }
        public boolean isCancelled() { return cancelled.get(); }
        public Runnable getTask() { return task; }
        public String getTaskId() { return taskId; }

        @Override
        public long getDelay(TimeUnit unit) {
            return unit.convert(Duration.between(Instant.now(), scheduledTime));
        }

        @Override
        public int compareTo(Delayed other) {
            if (other instanceof DelayedTask task) return scheduledTime.compareTo(task.scheduledTime);
            return Long.compare(getDelay(TimeUnit.NANOSECONDS), other.getDelay(TimeUnit.NANOSECONDS));
        }
    }

    public static class DelayedJobScheduler {
        private final DelayQueue<DelayedTask> delayQueue = new DelayQueue<>();
        private final ExecutorService workerPool;
        private final Thread dispatcherThread;
        private volatile boolean running = true;

        public DelayedJobScheduler(int workerPoolSize) {
            this.workerPool = Executors.newFixedThreadPool(workerPoolSize);
            this.dispatcherThread = new Thread(this::pollAndDispatch, "DelayedJobDispatcher");
            this.dispatcherThread.setDaemon(true);
            this.dispatcherThread.start();
        }

        public DelayedTask schedule(String taskId, Runnable task, Duration delay) {
            return scheduleAt(taskId, task, Instant.now().plus(delay));
        }

        public synchronized DelayedTask scheduleAt(String taskId, Runnable task, Instant executionTime) {
            if (!running) throw new IllegalStateException("Scheduler closed.");
            DelayedTask delayedTask = new DelayedTask(taskId, task, executionTime, delayQueue::remove);
            delayQueue.put(delayedTask);
            return delayedTask;
        }

        private void pollAndDispatch() {
            while (running) {
                try {
                    // DelayQueue.take() blocks until an item's delay has expired
                    DelayedTask readyTask = delayQueue.take();
                    synchronized (this) {
                        if (running) readyTask.submit(workerPool);
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    break;
                }
            }
        }

        public synchronized void shutdown() {
            this.running = false;
            dispatcherThread.interrupt();
            delayQueue.clear();
            workerPool.shutdown();
        }
    }
}
```

#### Output

```text
Reminder cancelled: true
Queue after cancellation: 0
Confirmation sent
```

#### What the Delayed Job Scheduler methods do

- `DelayedJobSchedulerDemo.main(args)` cancels a relative reminder, verifies removal, and waits for a confirmation scheduled at an absolute timestamp.
- `DelayedTask.getTaskId()` and `getTask()` expose the job. `getDelay()` converts time remaining, and `compareTo()` orders tasks by deadline. Synchronized `cancel()` removes an unsubmitted task; `submit()` serializes the cancellation-versus-dispatch decision. Already submitted work is not interrupted by cancellation.
- `DelayedJobScheduler.schedule()` computes a deadline and delegates to `scheduleAt()`, which queues a task for an explicit `Instant`. `pollAndDispatch()` waits for deadlines and submits due jobs to a worker pool. `shutdown()` prevents new dispatch, clears pending work, and stops the dispatcher and worker pool.

---

<a id="implementation-audit"></a>

# Implementation audit

The table records the gaps found in the review and what the demos now implement. Integrations identified as simulated run locally without external credentials or services.

| Case study | Gap found | What was implemented |
| --- | --- | --- |
| 1.1 Parking Lot | Current vehicle was write-only; first-available strategy and singleton catalog were missing. | Added parked-vehicle lookup, first-available allocation, and a shared catalog. |
| 1.2 BookMyShow | Seat types and statuses were unused; payment and background expiry were absent. | Added show inventory, tier quotes, seat status, simulated wallet checkout, and scheduled expiry. |
| 1.3 Amazon Locker | Maintenance had no transition; return-to-depot processing and observers were missing. | Added maintenance controls, scheduled return to a depot queue, and deposit/return callbacks. |
| 1.4 Car Rental | Model was unread; status transition checks, overlap checks, and roadside assistance were missing; the child-seat add-on was not exercised. | Added model lookup, validated pickup/return/maintenance transitions, a per-vehicle calendar, and both add-ons in checkout. |
| 2.1 Vending Machine | Sold-out state and physical change inventory were missing. | Added `SoldOutState`, restocking, escrowed inserted coins, and bounded exact change. |
| 2.2 Elevator | Door state was unread; dispatch lacked a pluggable load-based score. | Added a door accessor, passenger counts, and a load-aware dispatch strategy. |
| 2.3 ATM | Authentication and account checks were absent; a failed withdrawal could consume notes. | Added demo accounts, PIN and balance checks, and an exact note plan before committing. |
| 2.4 OMS | Inventory and SMS hooks were missing; terminal paths were not shown. | Added an inventory reservation listener, simulated SMS gateway, and refund/cancellation demonstrations. |
| 3.1 Splitwise | `SplitType` was not wired into the ledger. | The prior revision implemented and exercised all three modes. Unchanged in this update; balance notifications are outside this demo. |
| 3.2 Ride-Sharing | Highest-rated matching, offline state, surge computation, fare add-ons, and trip updates were absent. | Added rating/radius matching, offline toggles, demand-to-supply surge, fare decorators, lifecycle rules, and location/status callbacks. |
| 3.3 Food Delivery | Availability, payment, and courier selection were stubs; rollback and customer observers were absent. | Added per-restaurant menus and stock, simulated account debits/refunds, nearest-courier selection, checkout rollback, and status observers. |
| 3.4 Inventory and Cart | SKU and reservation expiry were unused, and pricing received a hard-coded subtotal. | Added cart lines, SKU lookup, background stock restoration, and guarded reservation commit. |
| 4.1 Snake and Ladder | Multiple dice and the optional consecutive-sixes rule were missing. | Added a multi-die strategy and optional bonus rolls with forfeiture of the third six. |
| 4.2 Chess | Coordinates and paths were unchecked; four pieces, check detection, and history/redo were absent. | Added all six movement rules, path validation, self-check rejection, and undo/redo history. |
| 4.3 Tic-Tac-Toe | Occupied squares and turn order were not checked. | Added sparse occupancy tracking and alternating-turn validation. |
| 5.1 LRU / LFU Cache | LFU, proactive expiry, and concurrent read paths were missing. | Added a separate LFU example, background LRU expiry, and a shared read lock for misses and already-MRU hits. |
| 5.2 Rate Limiter | The demo did not exercise token refill or sliding-window recovery. | Added a wait and successful requests after both limiters recover. |
| 5.3 Pub-Sub Broker | Topic name was unused, there was no topic registry, and dispatch had no bounded queue. | Added named topic routing, bounded per-group queues with backpressure, and independent worker delivery and offsets. |
| 5.4 Logger | File and remote sinks and a composable filter chain were missing. | Added file append, HTTP POST delivery, and ordered filters; the demo uses a temporary file and a loopback HTTP server. |
| 5.5 Delayed Scheduler | Absolute-time scheduling was absent, and cancelled jobs stayed queued. | Added `scheduleAt()` and immediate queue removal for cancellation before dispatch. |

<a id="java-glossary"></a>

# Java-specific terms

These are Java keywords, conventions, and standard-library APIs used in the examples.

### Language and syntax

- **`public static void main(String[] args)`** is the entry point used by the examples. The launcher can call it without making an instance because it is `static`. `void` means it returns no value, and `args` holds any command-line arguments.
- **`record`** declares a data carrier. For `record OrderLineItem(String sku, int quantity, double unitPrice) {}`, Java generates a constructor, accessors such as `sku()`, and implementations of `equals`, `hashCode`, and `toString`. The component fields cannot be reassigned, but a referenced object can still be mutable. The case studies use records for line items, tickets, messages, and other values.
- **`enum`** defines a fixed set of named values. Java enum constants can have associated data, like `QUARTER(25)`, or their own method implementations, like `OrderStatus.CREATED` defining its allowed next statuses.
- **`static`** makes a field or method belong to the class rather than to an instance. For example, `PricingEngine.calculateFare(...)` does not require a `PricingEngine` object. A `static` nested type, such as `OrderManagementDemo.Order`, does not require an instance of its enclosing type.
- **`final`** prevents a variable or field from being assigned again. A `final List<OrderLifecycleListener>` field always refers to the same list, but listeners can still be added to that list. In contrast, the OMS item list is unmodifiable because it comes from `List.copyOf`, not because its field is `final`.
- **Generics and the diamond operator** let the compiler check types such as `List<OrderLineItem>` and `ThreadSafeLruCache<String, String>`. In `List<OrderLifecycleListener> listeners = new CopyOnWriteArrayList<>();`, `<>` tells Java to infer the constructor's type arguments. The `*` in `import java.util.*;` is a package import wildcard, not a generic type argument; it imports accessible types from that package, not from subpackages.
- **`var`** asks the compiler to infer a local variable's static type. In Splitwise, `var debtor = debtors.poll();` is inferred as `Map.Entry<String, Long>`; it is not dynamically typed.
- **Arrow-form `switch` expressions** return a value and do not fall through to the next case. The rental example uses `case SEDAN -> 50.0;` to select the daily rate.
- **Lambdas, method references, and anonymous implementations** provide behavior without a standalone named class. A lambda such as `s -> s.isAvailable()` supplies a one-method callback; a method reference such as `rolls::removeFirst` supplies an existing method that the game calls for each roll. Pub-Sub's `new Subscriber() { ... }` is an anonymous implementation that supplies both subscriber methods.
- **`@Override` and `@FunctionalInterface`** ask the compiler to check intent. `@Override` checks that a method actually overrides a superclass or interface method. `@FunctionalInterface` checks that an interface has a single abstract method, so `OrderLifecycleListener` can still be implemented with a lambda even though the demo uses named classes.
- **Checked exceptions and `try/finally`**: Java requires a checked exception such as `InterruptedException` to be caught or declared with `throws`. `IllegalStateException` is unchecked and has no such requirement. The scheduler demo uses `finally` to shut down the worker pool even if waiting for a job is interrupted.
- **`AutoCloseable` and try-with-resources**: Java calls `close()` on resources declared in `try (...)`, including when an exception leaves the block. BookMyShow uses it to shut down its expiry worker.
- **Pattern matching for `instanceof`** binds a typed variable after a successful type test. Chess uses `instanceof King king` to test and read a king without a separate cast.

### Collections and common APIs

- **`BigDecimal` and `RoundingMode`** represent decimal values and make rounding rules explicit. Splitwise checks percentage totals as decimals and uses `RoundingMode.DOWN` before distributing fractional-cent remainders. `longValueExact()` rejects a fractional or out-of-range conversion rather than silently changing the value.
- **`StringJoiner`** builds a string from parts with a delimiter between them. Splitwise uses it to print each participant's allocation separated by commas.

- **`List.of`, `Map.of`, and `List.copyOf`** create unmodifiable collections. The demos use the first two for fixed example data, and OMS uses `List.copyOf(items)` so later changes to the caller's list do not change the order's items. It does not deep-copy the elements.
- **Streams and comparators** process collections as a pipeline. For example, parking filters available spots, sorts them with `Comparator.comparingInt(ParkingSpot::getFloorNumber)`, and picks the first match. Calling `stream()` does not itself start worker threads.
- **`Optional<T>`** represents a result that may be missing rather than returning `null` directly. Parking and ride matching return an empty `Optional` if no spot or driver matches.
- **`java.time`** supplies `Instant` for a point in time, `Duration` for an elapsed amount of time, and `LocalDate` for a calendar date without a time or time zone. Lockers combine an `Instant` and a `Duration` to set an expiry; rentals use `LocalDate` and `ChronoUnit.DAYS.between` to count rental days.

### Threads and concurrency

- **`synchronized`** acquires a Java monitor lock. An instance method like `Order.transitionTo` locks that particular order, so two threads cannot run that method on the same order simultaneously. Releasing and then acquiring the same monitor also lets the next holder see the earlier holder's writes. This guarantee does not automatically extend to getters that do not take the lock.
- **`volatile`** makes writes to a field visible to other threads that read that field without taking a lock. The logger and scheduler use a `volatile boolean running` so a worker can observe shutdown. `volatile` does not make multi-step updates, such as incrementing a counter, atomic.
- **`AtomicBoolean`, `AtomicInteger`, and `AtomicLong`** support atomic operations on one value. `compareAndSet(expected, replacement)` updates the value only if it still equals the expected value. Parking uses it to claim an empty spot, inventory uses it to update stock, and Pub-Sub uses it to advance a consumer offset.
- **`ConcurrentHashMap`** supports concurrent access to a map, as with the parking ticket index. Using it does not make a series of map calls atomic as a group; BookMyShow still synchronizes its batch seat reservation.
- **`CopyOnWriteArrayList`** copies its backing array on mutation, so an iterator sees a stable snapshot. OMS uses it for a listener list that is read on each status update and changes less frequently.
- **`ReentrantLock` and `ReentrantReadWriteLock`** are explicit locks. A thread can reacquire a reentrant lock it already holds; every acquisition still requires a matching release. The rate limiter uses `lock()` and `unlock()` in a `try/finally` pattern. The LRU cache uses the shared read lock for misses and live, already-most-recent hits; changes to access order or removal require the exclusive write lock.
- **`ConcurrentLinkedQueue`, `BlockingQueue`, and `DelayQueue`** serve different purposes. The rate limiter's `ConcurrentLinkedQueue` stores request timestamps without queue operations waiting for an item. The logger uses a bounded `ArrayBlockingQueue` and timed `poll` to wait briefly for log entries. The scheduler's `DelayQueue.take()` waits until a task's delay has elapsed.
- **`Thread`, daemon threads, and interruption**: `start()` starts work on a separate thread, `join()` waits for it to finish, and `interrupt()` requests that the thread stop waiting or otherwise respond; it does not forcibly kill the thread. Daemon threads do not keep the JVM alive by themselves, so the logger demo joins its daemon worker to let it flush.
- **`ExecutorService` and `Executors`** let the Pub-Sub broker and delayed scheduler submit jobs to worker pools. `shutdown()` rejects new work while letting submitted jobs finish; `awaitTermination` can wait for that to happen.
- **`ScheduledExecutorService`** runs jobs once after a delay or periodically. Inventory uses `scheduleWithFixedDelay()` to wait between the end of one sweep and the start of the next.
- **`CompletableFuture<T>`** holds a result that can be supplied later by another thread. In Inventory, the sweeper completes one with the first released quantity; the demo uses timed `get()` to wait for it.
- **`CountDownLatch` and `TimeUnit`**: The scheduler demo waits on a latch with a count of one until the task calls `countDown()`. Its timed wait names the unit explicitly with `TimeUnit.SECONDS`.
- **`ThreadLocalRandom` and `SecureRandom`** serve different purposes. Snake and Ladder uses `ThreadLocalRandom.current()` for game rolls. The locker example uses `SecureRandom`, which is designed for unpredictable values, to generate pickup codes.
