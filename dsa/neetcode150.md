# NeetCode 150 - Java Solutions with Explanations

Each problem includes a short description, a Java solution, a `main` method with sample runs, and an explanation of the approach and complexity.

<a id="index"></a>

## Index

**[Arrays & Hashing](#cat-arrays-hashing)**

1. [Contains Duplicate](#problem-1)
2. [Valid Anagram](#problem-2)
3. [Two Sum](#problem-3)
4. [Group Anagrams](#problem-4)
5. [Top K Frequent Elements](#problem-5)
6. [Encode and Decode Strings](#problem-6)
7. [Product of Array Except Self](#problem-7)
8. [Valid Sudoku](#problem-8)
9. [Longest Consecutive Sequence](#problem-9)

**[Two Pointers](#cat-two-pointers)**

10. [Valid Palindrome](#problem-10)
11. [Two Sum II - Input Array Is Sorted](#problem-11)
12. [3Sum](#problem-12)
13. [Container With Most Water](#problem-13)
14. [Trapping Rain Water](#problem-14)

**[Sliding Window](#cat-sliding-window)**

15. [Best Time to Buy and Sell Stock](#problem-15)
16. [Longest Substring Without Repeating Characters](#problem-16)
17. [Longest Repeating Character Replacement](#problem-17)
18. [Permutation in String](#problem-18)
19. [Minimum Window Substring](#problem-19)
20. [Sliding Window Maximum](#problem-20)

**[Stack](#cat-stack)**

21. [Valid Parentheses](#problem-21)
22. [Min Stack](#problem-22)
23. [Evaluate Reverse Polish Notation](#problem-23)
24. [Generate Parentheses](#problem-24)
25. [Daily Temperatures](#problem-25)
26. [Car Fleet](#problem-26)
27. [Largest Rectangle in Histogram](#problem-27)

**[Binary Search](#cat-binary-search)**

28. [Binary Search](#problem-28)
29. [Search a 2D Matrix](#problem-29)
30. [Koko Eating Bananas](#problem-30)
31. [Find Minimum in Rotated Sorted Array](#problem-31)
32. [Search in Rotated Sorted Array](#problem-32)
33. [Time Based Key-Value Store](#problem-33)
34. [Median of Two Sorted Arrays](#problem-34)

**[Linked List](#cat-linked-list)**

35. [Reverse Linked List](#problem-35)
36. [Merge Two Sorted Lists](#problem-36)
37. [Reorder List](#problem-37)
38. [Remove Nth Node From End of List](#problem-38)
39. [Copy List with Random Pointer](#problem-39)
40. [Add Two Numbers](#problem-40)
41. [Linked List Cycle Detection](#problem-41)
42. [Find the Duplicate Number](#problem-42)
43. [LRU Cache](#problem-43)
44. [Merge k Sorted Lists](#problem-44)
45. [Reverse Nodes in k-Group](#problem-45)

**[Trees](#cat-trees)**

46. [Invert Binary Tree](#problem-46)
47. [Maximum Depth of Binary Tree](#problem-47)
48. [Diameter of Binary Tree](#problem-48)
49. [Balanced Binary Tree](#problem-49)
50. [Same Tree](#problem-50)
51. [Subtree of Another Tree](#problem-51)
52. [Lowest Common Ancestor of a Binary Search Tree](#problem-52)
53. [Binary Tree Level Order Traversal](#problem-53)
54. [Binary Tree Right Side View](#problem-54)
55. [Count Good Nodes in Binary Tree](#problem-55)
56. [Validate Binary Search Tree](#problem-56)
57. [Kth Smallest Element in a BST](#problem-57)
58. [Construct Binary Tree from Preorder and Inorder Traversal](#problem-58)
59. [Binary Tree Maximum Path Sum](#problem-59)
60. [Serialize and Deserialize Binary Tree](#problem-60)

**[Tries](#cat-tries)**

61. [Implement Trie (Prefix Tree)](#problem-61)
62. [Design Add and Search Words Data Structure](#problem-62)
63. [Word Search II](#problem-63)

**[Heap / Priority Queue](#cat-heap-priority-queue)**

64. [Kth Largest Element in a Stream](#problem-64)
65. [Last Stone Weight](#problem-65)
66. [K Closest Points to Origin](#problem-66)
67. [Kth Largest Element in an Array](#problem-67)
68. [Task Scheduler](#problem-68)
69. [Design Twitter](#problem-69)
70. [Find Median from Data Stream](#problem-70)

**[Backtracking](#cat-backtracking)**

71. [Subsets](#problem-71)
72. [Combination Sum](#problem-72)
73. [Permutations](#problem-73)
74. [Subsets II](#problem-74)
75. [Combination Sum II](#problem-75)
76. [Word Search](#problem-76)
77. [Palindrome Partitioning](#problem-77)
78. [Letter Combinations of a Phone Number](#problem-78)
79. [N-Queens](#problem-79)

**[Graphs](#cat-graphs)**

80. [Number of Islands](#problem-80)
81. [Clone Graph](#problem-81)
82. [Max Area of Island](#problem-82)
83. [Pacific Atlantic Water Flow](#problem-83)
84. [Surrounded Regions](#problem-84)
85. [Rotting Oranges](#problem-85)
86. [Walls and Gates](#problem-86)
87. [Course Schedule](#problem-87)
88. [Course Schedule II](#problem-88)
89. [Redundant Connection](#problem-89)
90. [Number of Connected Components in an Undirected Graph](#problem-90)
91. [Graph Valid Tree](#problem-91)
92. [Word Ladder](#problem-92)

**[Advanced Graphs](#cat-advanced-graphs)**

93. [Reconstruct Itinerary](#problem-93)
94. [Min Cost to Connect All Points](#problem-94)
95. [Network Delay Time](#problem-95)
96. [Swim in Rising Water](#problem-96)
97. [Path With Minimum Effort](#problem-97)
98. [Cheapest Flights Within K Stops](#problem-98)

**[1-D Dynamic Programming](#problem-1)**

99. [Climbing Stairs](#problem-99)
100. [Min Cost Climbing Stairs](#problem-100)
101. [House Robber](#problem-101)
102. [House Robber II](#problem-102)
103. [Longest Palindromic Substring](#problem-103)
104. [Palindromic Substrings](#problem-104)
105. [Decode Ways](#problem-105)
106. [Coin Change](#problem-106)
107. [Maximum Product Subarray](#problem-107)
108. [Word Break](#problem-108)
109. [Longest Increasing Subsequence](#problem-109)
110. [Partition Equal Subset Sum](#problem-110)

**[2-D Dynamic Programming](#problem-2)**

111. [Unique Paths](#problem-111)
112. [Longest Common Subsequence](#problem-112)
113. [Best Time to Buy and Sell Stock with Cooldown](#problem-113)
114. [Coin Change II](#problem-114)
115. [Target Sum](#problem-115)
116. [Interleaving String](#problem-116)
117. [Longest Increasing Path in a Matrix](#problem-117)
118. [Distinct Subsequences](#problem-118)
119. [Edit Distance](#problem-119)
120. [Burst Balloons](#problem-120)
121. [Regular Expression Matching](#problem-121)

**[Greedy](#cat-greedy)**

122. [Maximum Subarray](#problem-122)
123. [Jump Game](#problem-123)
124. [Jump Game II](#problem-124)
125. [Gas Station](#problem-125)
126. [Hand of Straights](#problem-126)
127. [Merge Triplets to Form Target Triplet](#problem-127)
128. [Partition Labels](#problem-128)
129. [Valid Parenthesis String](#problem-129)

**[Intervals](#cat-intervals)**

130. [Insert Interval](#problem-130)
131. [Merge Intervals](#problem-131)
132. [Non-overlapping Intervals](#problem-132)
133. [Meeting Rooms](#problem-133)
134. [Meeting Rooms II](#problem-134)
135. [Minimum Interval to Include Each Query](#problem-135)

**[Math & Geometry](#cat-math-geometry)**

136. [Rotate Image](#problem-136)
137. [Spiral Matrix](#problem-137)
138. [Set Matrix Zeroes](#problem-138)
139. [Happy Number](#problem-139)
140. [Plus One](#problem-140)
141. [Pow(x, n)](#problem-141)
142. [Multiply Strings](#problem-142)
143. [Detect Squares](#problem-143)

**[Bit Manipulation](#cat-bit-manipulation)**

144. [Single Number](#problem-144)
145. [Number of 1 Bits](#problem-145)
146. [Counting Bits](#problem-146)
147. [Reverse Bits](#problem-147)
148. [Missing Number](#problem-148)
149. [Sum of Two Integers](#problem-149)
150. [Reverse Integer](#problem-150)

---

<a id="cat-arrays-hashing"></a>

# Arrays & Hashing

<a id="problem-1"></a>

## 1. Contains Duplicate

**LeetCode:** [217. Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)

[Back to Index](#index)

### Problem Description
Given an integer array `nums`, return `true` if any value appears at least twice, otherwise return `false`.

#### Example 1:
```text
Input: nums = [1, 2, 3, 1]
Output: true
```

#### Example 2:
```text
Input: nums = [1, 2, 3, 4]
Output: false
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
import java.util.*;

class Solution {
    public boolean containsDuplicate(int[] nums) {
        Set<Integer> seen = new HashSet<>();
        for (int n : nums) {
            if (!seen.add(n)) return true; // add() returns false if already present
        }
        return false;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.containsDuplicate(new int[]{1, 2, 3, 1})); // true
        System.out.println(s.containsDuplicate(new int[]{1, 2, 3, 4})); // false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force:** compare every pair `(i, j)` and return `true` if `nums[i] == nums[j]`. This needs n·(n-1)/2 comparisons, which is O(n²) and too slow for `n = 10^5`. Sorting first and checking neighbours works in O(n log n), but it changes the input order.

**Key insight:** we only need to know whether the current value has *ever been seen before*. A hash set answers "have I seen x?" in expected O(1), so one pass is enough.

Java's `Set.add()` returns `false` when the element is already in the set. That one call does both the lookup and the insert, so the loop body is a single line.

**Pattern:** Hash Set for membership / "seen before" checks.

#### 2. Algorithm Walkthrough
1. Create an empty `HashSet<Integer> seen`.
2. For each value `n` in `nums`:
   - Call `seen.add(n)`.
   - If it returns `false`, `n` was already in the set, so a duplicate exists. Return `true` right away.
3. If the loop finishes, every value was new when it was added. Return `false`.

**Dry run:** `nums = [1, 2, 3, 1]`

| Step | n | `seen` before | `add` result | Action |
|------|---|---------------|--------------|--------|
| 1 | 1 | {} | true | continue |
| 2 | 2 | {1} | true | continue |
| 3 | 3 | {1, 2} | true | continue |
| 4 | 1 | {1, 2, 3} | **false** | return `true` |

**Edge cases:**
- Single element: the loop adds one value and returns `false`.
- Negative numbers and large values: hashing works for any `int`.
- The early return means the best case is O(1), when the duplicate is at the start.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each element is added to the set at most once, and each `add` costs expected O(1). The worst case is when there are no duplicates and the whole array is scanned.
- **Space Complexity:** O(n). With no duplicates, the set ends up holding all n values.
- **Trade-off:** sorting and comparing neighbours uses O(1) extra space (ignoring the sort's own stack), but takes O(n log n) time and changes the input.

<a id="problem-2"></a>

## 2. Valid Anagram

**LeetCode:** [242. Valid Anagram](https://leetcode.com/problems/valid-anagram/)

[Back to Index](#index)

### Problem Description
Given strings `s` and `t`, return `true` if `t` is an anagram of `s`.

#### Example 1:
```text
Input: s = "anagram", t = "nagaram"
Output: true
```

#### Example 2:
```text
Input: s = "rat", t = "car"
Output: false
```

#### Constraints:
- `1 <= s.length, t.length <= 10^5`
- `s` and `t` consist of lowercase English letters.

### Solution
```java
class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) return false;
        int[] count = new int[26];
        for (int i = 0; i < s.length(); i++) {
            count[s.charAt(i) - 'a']++;
            count[t.charAt(i) - 'a']--;
        }
        for (int c : count) {
            if (c != 0) return false;
        }
        return true;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.isAnagram("anagram", "nagaram")); // true
        System.out.println(s.isAnagram("rat", "car"));         // false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Two strings are anagrams when they contain **exactly the same characters with exactly the same counts**. Order does not matter.

**Brute force:** sort both strings and compare them, which is O(n log n). Building two frequency maps also works, but needs two maps and a comparison step.

**Key insight:** the input has only 26 lowercase letters, so a fixed `int[26]` can act as one shared counter. **Increment** for each character of `s` and **decrement** for each character of `t`. If the strings are anagrams, every increment is cancelled by a matching decrement, so every bucket ends at 0.

A length check up front rules out the obvious mismatch. It also lets both strings be processed in the same loop using one index.

**Pattern:** Frequency counting with a fixed-size array.

#### 2. Algorithm Walkthrough
1. If `s.length() != t.length()`, return `false`. Strings of different lengths cannot be anagrams.
2. Create `int[] count = new int[26]`. Index `c - 'a'` maps `'a'..'z'` to `0..25`.
3. For each index `i`:
   - `count[s.charAt(i) - 'a']++`
   - `count[t.charAt(i) - 'a']--`
4. Scan `count`. If any bucket is non-zero, one string has more of that letter than the other, so return `false`.
5. Otherwise return `true`.

**Dry run:** `s = "rat"`, `t = "car"`

| i | s[i] | t[i] | Non-zero buckets after step |
|---|------|------|-----------------------------|
| 0 | r | c | r:+1, c:-1 |
| 1 | a | a | r:+1, c:-1 (a cancels) |
| 2 | t | r | t:+1, c:-1 (r cancels) |

Buckets `t` and `c` are non-zero, so the result is `false`. For `"anagram"` / `"nagaram"`, every letter (a×3, n, g, r, m) cancels and all buckets end at 0, so the result is `true`.

**Edge cases:**
- Different lengths: caught by the first check.
- Unicode input (follow-up): replace the array with a `HashMap<Character, Integer>`. The logic stays the same.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). One pass over both strings at the same time, then a constant 26-step scan.
- **Space Complexity:** O(1). The counter array is always 26 ints, whatever the input size.
- **Comparison:** the sort-based approach is O(n log n) time and needs O(n) space for the char arrays.

<a id="problem-3"></a>

## 3. Two Sum

**LeetCode:** [1. Two Sum](https://leetcode.com/problems/two-sum/)

[Back to Index](#index)

### Problem Description
Given `nums` and a `target`, return indices of the two numbers that add up to `target`.

#### Example 1:
```text
Input: nums = [2, 7, 11, 15], target = 9
Output: [0, 1]
```

#### Example 2:
```text
Input: nums = [3, 2, 4], target = 6
Output: [1, 2]
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `-10^9 <= target <= 10^9`

### Solution
```java
import java.util.*;

class Solution {
    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> indexOf = new HashMap<>();
        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];
            if (indexOf.containsKey(complement)) {
                return new int[]{indexOf.get(complement), i};
            }
            indexOf.put(nums[i], i);
        }
        return new int[]{};
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(Arrays.toString(s.twoSum(new int[]{2, 7, 11, 15}, 9))); // [0, 1]
        System.out.println(Arrays.toString(s.twoSum(new int[]{3, 2, 4}, 6)));      // [1, 2]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force:** try every pair `(i, j)` with `i < j` and check `nums[i] + nums[j] == target`. That is O(n²).

**Key insight:** for each `nums[i]`, the only partner that works is its **complement** `target - nums[i]`. So the question "is there a pair?" becomes "have I already seen the complement?". A hash map from value to index answers that in expected O(1).

The map is filled **while** scanning, and the complement is checked **before** the current element is inserted. This gives two guarantees:
- An element is never paired with itself. For example, `target = 6`, `nums[i] = 3` only matches an earlier `3`.
- The earlier index is always first in the returned pair.

**Pattern:** Hash Map complement lookup, done in one pass.

#### 2. Algorithm Walkthrough
1. Create `Map<Integer, Integer> indexOf` (value → index).
2. For `i` from `0` to `n - 1`:
   - Compute `complement = target - nums[i]`.
   - If `indexOf` contains `complement`, return `{indexOf.get(complement), i}`.
   - Otherwise store `indexOf.put(nums[i], i)`.
3. Return an empty array. The problem guarantees exactly one solution, so this line is never reached on valid input.

**Dry run:** `nums = [2, 7, 11, 15]`, `target = 9`

| i | nums[i] | complement | Map before | Found? | Action |
|---|---------|------------|------------|--------|--------|
| 0 | 2 | 7 | {} | no | put 2→0 |
| 1 | 7 | 2 | {2:0} | **yes** | return `[0, 1]` |

**Edge cases:**
- Duplicate values such as `[3, 3]` with `target = 6`: at `i = 1` the complement `3` is already in the map at index 0, so the result is `[0, 1]`.
- Negative numbers and zero work without special handling.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). A single pass, with expected O(1) map lookups and inserts.
- **Space Complexity:** O(n). In the worst case the map holds n-1 entries before the pair is found.
- **Alternative:** sort a copy and use two pointers. That is O(n log n) time, and the original indices have to be kept alongside the values.

<a id="problem-4"></a>

## 4. Group Anagrams

**LeetCode:** [49. Group Anagrams](https://leetcode.com/problems/group-anagrams/)

[Back to Index](#index)

### Problem Description
Given an array of strings, group the anagrams together.

#### Example 1:
```text
Input: strs = ["eat", "tea", "tan", "ate", "nat", "bat"]
Output: [[bat], [nat, tan], [ate, eat, tea]] (order of groups may vary)
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> groups = new HashMap<>();
        for (String str : strs) {
            char[] chars = str.toCharArray();
            Arrays.sort(chars);
            String key = new String(chars);
            groups.computeIfAbsent(key, k -> new ArrayList<>()).add(str);
        }
        return new ArrayList<>(groups.values());
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.groupAnagrams(new String[]{"eat", "tea", "tan", "ate", "nat", "bat"}));
        // [[bat], [nat, tan], [ate, eat, tea]] (order of groups may vary)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
All anagrams of a word share one **canonical form**: their characters in sorted order. `"eat"`, `"tea"` and `"ate"` all sort to `"aet"`. If that canonical form is used as a hash map key, each map bucket is one anagram group.

**Brute force:** compare every pair of strings with an anagram check. That is O(n² · k) for n strings of length up to k.

**Key insight:** turn the "are these related?" question into "do they share a key?". Then grouping takes one pass.

**Pattern:** Hash Map grouping by a canonical key.

#### 2. Algorithm Walkthrough
1. Create `Map<String, List<String>> groups`.
2. For each string `str`:
   - Convert it to a `char[]`, sort it, and build `key = new String(chars)`.
   - Use `groups.computeIfAbsent(key, k -> new ArrayList<>())`, which creates the list the first time the key is seen, then `.add(str)`.
3. Return `new ArrayList<>(groups.values())`.

**Dry run:** `["eat", "tea", "tan", "ate", "nat", "bat"]`

| str | Sorted key | `groups` after |
|-----|------------|----------------|
| eat | aet | aet:[eat] |
| tea | aet | aet:[eat, tea] |
| tan | ant | aet:[eat, tea], ant:[tan] |
| ate | aet | aet:[eat, tea, ate], ant:[tan] |
| nat | ant | ..., ant:[tan, nat] |
| bat | abt | ..., abt:[bat] |

This gives three groups: `[eat, tea, ate]`, `[tan, nat]`, `[bat]`. `HashMap` does not keep insertion order, so the order of the groups can vary.

**Edge cases:**
- Empty string `""`: its key is `""`, and all empty strings end up in one group.
- A single string returns one group with one element.

**Optimization:** a 26-letter count signature such as `"#1#0#0...#"` can replace sorting. That makes each key O(k) instead of O(k log k).

#### 3. Complexity Analysis
- **Time Complexity:** O(n · k log k), for n strings of maximum length k. Each string is sorted (O(k log k)), and building and hashing the key costs O(k).
- **Space Complexity:** O(n · k). The map stores every string plus one key per group.
- With the count-signature key, time drops to O(n · k).

<a id="problem-5"></a>

## 5. Top K Frequent Elements

**LeetCode:** [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)

[Back to Index](#index)

### Problem Description
Given `nums` and `k`, return the `k` most frequent elements.

#### Example 1:
```text
Input: nums = [1, 1, 1, 2, 2, 3], k = 2
Output: [1, 2]
```

#### Example 2:
```text
Input: nums = [1], k = 1
Output: [1]
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `1 <= k <= nums.length`

### Solution
```java
import java.util.*;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> freq = new HashMap<>();
        for (int n : nums) freq.merge(n, 1, Integer::sum);

        // Bucket i holds numbers that appear exactly i times
        List<Integer>[] buckets = new List[nums.length + 1];
        for (Map.Entry<Integer, Integer> e : freq.entrySet()) {
            int count = e.getValue();
            if (buckets[count] == null) buckets[count] = new ArrayList<>();
            buckets[count].add(e.getKey());
        }

        int[] result = new int[k];
        int idx = 0;
        for (int i = buckets.length - 1; i >= 0 && idx < k; i--) {
            if (buckets[i] == null) continue;
            for (int num : buckets[i]) {
                result[idx++] = num;
                if (idx == k) break;
            }
        }
        return result;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(Arrays.toString(s.topKFrequent(new int[]{1, 1, 1, 2, 2, 3}, 2))); // [1, 2]
        System.out.println(Arrays.toString(s.topKFrequent(new int[]{1}, 1)));                // [1]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force:** count frequencies, then sort the distinct values by frequency. That costs O(n log n). A size-k min-heap improves it to O(n log k).

**Key insight (bucket sort):** a frequency can never be larger than `n`, the array length. So an array of `n + 1` buckets can be built where `buckets[f]` holds every number that appears exactly `f` times. Walking the buckets from the highest frequency down returns the most frequent numbers first, with no comparison sort at all.

**Pattern:** Frequency map + Bucket Sort indexed by count.

#### 2. Algorithm Walkthrough
1. **Count:** `freq.merge(n, 1, Integer::sum)` builds a value → count map in one pass.
2. **Bucket:** allocate `List<Integer>[] buckets = new List[nums.length + 1]`. For each `(value, count)` entry, append `value` to `buckets[count]`. Each list is created only when it is first needed.
3. **Collect:** scan `i` from `buckets.length - 1` down to `0` while `idx < k`:
   - Skip empty buckets.
   - Copy numbers into `result[idx++]`, and stop as soon as `idx == k`.
4. Return `result`.

**Dry run:** `nums = [1, 1, 1, 2, 2, 3]`, `k = 2`
- `freq = {1:3, 2:2, 3:1}`
- `buckets[3] = [1]`, `buckets[2] = [2]`, `buckets[1] = [3]` (buckets 0, 4, 5 and 6 are empty)
- Scan from 6 down: buckets 6, 5 and 4 are empty. Bucket 3 adds `1` (`idx = 1`). Bucket 2 adds `2` (`idx = 2 == k`), so stop.
- Result: `[1, 2]`

**Edge cases:**
- All elements the same: only `buckets[n]` is non-empty.
- Ties: numbers with equal frequency share a bucket, and any of them is a valid answer.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Counting is O(n), filling the buckets is O(d) for d distinct values (d ≤ n), and the scan covers at most n+1 buckets and d values.
- **Space Complexity:** O(n). The frequency map holds up to n entries, and the bucket array has n+1 slots.
- **Comparison:** sorting costs O(n log n), and a min-heap of size k costs O(n log k) time with O(n + k) space.

<a id="problem-6"></a>

## 6. Encode and Decode Strings

**LeetCode:** [271. Encode and Decode Strings](https://leetcode.com/problems/encode-and-decode-strings/) (LeetCode Premium)

[Back to Index](#index)

### Problem Description
Design an algorithm to encode a list of strings into one string and decode it back, so that it works for any characters.

#### Example 1:
```text
Input: strs = ["neet", "code", "love", "you"]
Output: ["neet", "code", "love", "you"]
Explanation: encode() produces "4#neet4#code4#love3#you", and decode() turns it back into the original list.
```

#### Example 2:
```text
Input: strs = ["we", "say", ":", "yes"]
Output: ["we", "say", ":", "yes"]
Explanation: encode() produces "2#we3#say1#:3#yes".
```

#### Constraints:
- `1 <= s.length <= 10^5`
- `s` consists of printable ASCII characters.

### Solution
```java
import java.util.*;

class Codec {
    // Format each string as "<length>#<string>"
    public String encode(List<String> strs) {
        StringBuilder sb = new StringBuilder();
        for (String s : strs) {
            sb.append(s.length()).append('#').append(s);
        }
        return sb.toString();
    }

    public List<String> decode(String str) {
        List<String> result = new ArrayList<>();
        int i = 0;
        while (i < str.length()) {
            int hash = str.indexOf('#', i);
            int len = Integer.parseInt(str.substring(i, hash));
            result.add(str.substring(hash + 1, hash + 1 + len));
            i = hash + 1 + len;
        }
        return result;
    }

    public static void main(String[] args) {
        Codec codec = new Codec();
        List<String> input = Arrays.asList("neet", "code", "love", "you");
        String encoded = codec.encode(input);
        System.out.println(encoded);               // 4#neet4#code4#love3#you
        System.out.println(codec.decode(encoded)); // [neet, code, love, you]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The strings can contain **any character**, including whatever delimiter might be chosen. Joining with `","` or `"#"` therefore breaks as soon as a string contains that character.

**Key insight:** prefix each string with its **length** and a separator, giving `"<len>#<string>"`. The decoder reads digits up to the first `#`, which tells it exactly how many characters to take next. It never has to look *inside* the string content, so a `#` inside a string is harmless.

**Pattern:** length-prefixed serialization (the same idea as network protocol framing, e.g. HTTP `Content-Length`).

#### 2. Algorithm Walkthrough
**Encode:**
1. For each string `s`, append `s.length()`, then `'#'`, then `s`.
2. Return the built string.

**Decode:**
1. Start with a pointer `i = 0`.
2. While `i < str.length()`:
   - `hash = str.indexOf('#', i)`. This is the end of the length header. It is always the right `#` because the header contains only digits.
   - `len = Integer.parseInt(str.substring(i, hash))`.
   - Take `str.substring(hash + 1, hash + 1 + len)` as the next string.
   - Move `i = hash + 1 + len` to the start of the next header.
3. Return the collected list.

**Dry run:** `["neet", "co#de"]`
- Encode: `"4#neet5#co#de"`
- Decode:
  - `i=0`: first `#` at index 1, `len=4`, take `"neet"` (indices 2–5), `i=6`.
  - `i=6`: first `#` at index 7, `len=5`, take `"co#de"` (indices 8–12), `i=13`, which is the end of the string.
- Result: `["neet", "co#de"]`. The `#` inside `"co#de"` is never treated as a delimiter.

**Edge cases:**
- Empty string element: encoded as `"0#"`, decoded as `substring(x, x) = ""`.
- Empty list: encodes to `""`, and decoding returns an empty list.

#### 3. Complexity Analysis
- **Time Complexity:** O(N), where N is the total number of characters across all strings. Each character is copied once in encode and once in decode. The `indexOf` call only scans the short length header (O(log₁₀ len) digits).
- **Space Complexity:** O(N) for the encoded string and the decoded output. Only O(1) extra working state is used apart from the output.

<a id="problem-7"></a>

## 7. Product of Array Except Self

**LeetCode:** [238. Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)

[Back to Index](#index)

### Problem Description
Return an array where each element equals the product of all other elements, without using division.

#### Example 1:
```text
Input: nums = [1, 2, 3, 4]
Output: [24, 12, 8, 6]
```

#### Example 2:
```text
Input: nums = [-1, 1, 0, -3, 3]
Output: [0, 0, 9, 0, 0]
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
import java.util.*;

class Solution {
    public int[] productExceptSelf(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];

        // Pass 1: result[i] = product of everything to the left of i
        result[0] = 1;
        for (int i = 1; i < n; i++) {
            result[i] = result[i - 1] * nums[i - 1];
        }

        // Pass 2: multiply by product of everything to the right of i
        int right = 1;
        for (int i = n - 1; i >= 0; i--) {
            result[i] *= right;
            right *= nums[i];
        }
        return result;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(Arrays.toString(s.productExceptSelf(new int[]{1, 2, 3, 4})));  // [24, 12, 8, 6]
        System.out.println(Arrays.toString(s.productExceptSelf(new int[]{-1, 1, 0, -3, 3}))); // [0, 0, 9, 0, 0]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Naive approach:** multiply everything into one total, then divide by `nums[i]`. This is not allowed by the problem, and it fails when the array has a zero.

**Brute force:** for each `i`, multiply all other elements. That is O(n²).

**Key insight:** the product of everything except `i` equals **(product of everything to the left of `i`) × (product of everything to the right of `i`)**. Both can be built with running products:
- A **left-to-right** pass fills `result[i]` with the prefix product.
- A **right-to-left** pass keeps the suffix product in one variable `right` and multiplies it in.

Reusing the output array for the prefix products means only O(1) extra space is needed.

**Pattern:** Prefix / Suffix products.

#### 2. Algorithm Walkthrough
1. `result[0] = 1`, because nothing is to the left of index 0.
2. **Prefix pass:** for `i = 1..n-1`, set `result[i] = result[i-1] * nums[i-1]`.
3. **Suffix pass:** set `right = 1`. For `i = n-1` down to `0`:
   - `result[i] *= right`. Now `result[i]` = left product × right product.
   - `right *= nums[i]`, so `right` includes `nums[i]` for the next index to the left.
4. Return `result`.

**Dry run:** `nums = [1, 2, 3, 4]`

After the prefix pass, `result = [1, 1, 2, 6]`.

| i | `right` before | result[i] = result[i] × right | `right` after |
|---|----------------|-------------------------------|---------------|
| 3 | 1 | 6 × 1 = **6** | 4 |
| 2 | 4 | 2 × 4 = **8** | 12 |
| 1 | 12 | 1 × 12 = **12** | 24 |
| 0 | 24 | 1 × 24 = **24** | 24 |

Result: `[24, 12, 8, 6]`

**Edge cases:**
- One zero: only the zero's own index gets a non-zero product. The prefix and suffix passes handle this without special cases.
- Two or more zeros: every output is 0.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Exactly two linear passes.
- **Space Complexity:** O(1) extra. The output array does not count toward extra space by the problem's convention, and `right` is a single variable. A version with separate `prefix[]` and `suffix[]` arrays would need O(n).

<a id="problem-8"></a>

## 8. Valid Sudoku

**LeetCode:** [36. Valid Sudoku](https://leetcode.com/problems/valid-sudoku/)

[Back to Index](#index)

### Problem Description
Determine whether a 9x9 Sudoku board is valid. Only the filled cells need to be validated. Digits `1-9` must appear at most once per row, column, and 3x3 box.

#### Example 1:
```text
Input: board =
[["5","3",".",".","7",".",".",".","."],
 ["6",".",".","1","9","5",".",".","."],
 [".","9","8",".",".",".",".","6","."],
 ["8",".",".",".","6",".",".",".","3"],
 ["4",".",".","8",".","3",".",".","1"],
 ["7",".",".",".","2",".",".",".","6"],
 [".","6",".",".",".",".","2","8","."],
 [".",".",".","4","1","9",".",".","5"],
 [".",".",".",".","8",".",".","7","9"]]
Output: true
```

#### Example 2:
```text
Input: board =
[["5","3","5",".","7",".",".",".","."],
 ["6",".",".","1","9","5",".",".","."],
 [".","9","8",".",".",".",".","6","."],
 ["8",".",".",".","6",".",".",".","3"],
 ["4",".",".","8",".","3",".",".","1"],
 ["7",".",".",".","2",".",".",".","6"],
 [".","6",".",".",".",".","2","8","."],
 [".",".",".","4","1","9",".",".","5"],
 [".",".",".",".","8",".",".","7","9"]]
Output: false
Explanation: board[0][2] is now "5", so row 0 and the top-left 3x3 box both contain two 5s.
```

#### Constraints:
- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 200`

### Solution
```java
import java.util.*;

class Solution {
    public boolean isValidSudoku(char[][] board) {
        Set<String> seen = new HashSet<>();
        for (int r = 0; r < 9; r++) {
            for (int c = 0; c < 9; c++) {
                char val = board[r][c];
                if (val == '.') continue;
                int box = (r / 3) * 3 + (c / 3);
                // Each string encodes a unique (value, position-group) pair
                if (!seen.add(val + " in row " + r)) return false;
                if (!seen.add(val + " in col " + c)) return false;
                if (!seen.add(val + " in box " + box)) return false;
            }
        }
        return true;
    }

    public static void main(String[] args) {
        char[][] board = {
            {'5','3','.','.','7','.','.','.','.'},
            {'6','.','.','1','9','5','.','.','.'},
            {'.','9','8','.','.','.','.','6','.'},
            {'8','.','.','.','6','.','.','.','3'},
            {'4','.','.','8','.','3','.','.','1'},
            {'7','.','.','.','2','.','.','.','6'},
            {'.','6','.','.','.','.','2','8','.'},
            {'.','.','.','4','1','9','.','.','5'},
            {'.','.','.','.','8','.','.','7','9'}
        };
        Solution s = new Solution();
        System.out.println(s.isValidSudoku(board)); // true

        board[0][2] = '5'; // duplicate 5 in row 0 and box 0
        System.out.println(s.isValidSudoku(board)); // false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A board is valid if no digit repeats in any **row**, any **column**, or any **3×3 box**. Only filled cells need checking. The puzzle does not have to be solvable.

**Brute force:** run 27 separate scans (9 rows, 9 columns, 9 boxes), each with its own seen-set. This works and is also O(81), but it needs three loops.

**Key insight:** check all three constraints in **one pass** by recording a string fact for every filled cell, such as `"5 in row 0"`, `"5 in col 3"` and `"5 in box 1"`. If any fact is already in the set, that digit is a repeat in that unit.

**Box index:** `box = (r / 3) * 3 + (c / 3)` maps the 9 boxes to `0..8`, numbered row by row:
```text
0 | 1 | 2
3 | 4 | 5
6 | 7 | 8
```

**Pattern:** Hash Set with composite keys.

#### 2. Algorithm Walkthrough
1. Create `Set<String> seen`.
2. For each cell `(r, c)`:
   - Skip it if `board[r][c] == '.'`.
   - Compute `box = (r / 3) * 3 + (c / 3)`.
   - Try to add `val + " in row " + r`, `val + " in col " + c` and `val + " in box " + box`. If any `add` returns `false`, return `false`.
3. Return `true` after all 81 cells.

**Dry run** (Example 2, where the top-left cell is changed from `5` to `8`):
- `(0,0) = '8'`: adds `"8 in row 0"`, `"8 in col 0"`, `"8 in box 0"`.
- ... (other cells are added without conflict)
- `(2,2) = '8'`: `"8 in row 2"` is new and `"8 in col 2"` is new, but `"8 in box 0"` **already exists**, so return `false`.

**Box index example:** cell `(4, 7)` gives `(4/3)*3 + 7/3 = 3 + 2 = 5`, the middle-right box.

#### 3. Complexity Analysis
- **Time Complexity:** O(1). The board is always 9×9, so there are at most 81 cells × 3 set operations. For a general N×N board this is O(N²).
- **Space Complexity:** O(1). There are at most 81 × 3 = 243 strings. For a general N×N board this is O(N²).
- **Optimization:** three `boolean[9][9]` arrays (`rows[r][d]`, `cols[c][d]`, `boxes[b][d]`) or bitmasks avoid creating strings and make this faster in practice.

<a id="problem-9"></a>

## 9. Longest Consecutive Sequence

**LeetCode:** [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)

[Back to Index](#index)

### Problem Description
Given an unsorted array, return the length of the longest consecutive sequence of integers. The solution must run in O(n) time.

#### Example 1:
```text
Input: nums = [100, 4, 200, 1, 3, 2]
Output: 4
```

#### Example 2:
```text
Input: nums = [0, 3, 7, 2, 5, 8, 4, 6, 0, 1]
Output: 9
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
import java.util.*;

class Solution {
    public int longestConsecutive(int[] nums) {
        Set<Integer> set = new HashSet<>();
        for (int n : nums) set.add(n);

        int best = 0;
        for (int num : set) {
            // Only start counting from the beginning of a sequence
            if (!set.contains(num - 1)) {
                int length = 1;
                while (set.contains(num + length)) length++;
                best = Math.max(best, length);
            }
        }
        return best;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.longestConsecutive(new int[]{100, 4, 200, 1, 3, 2})); // 4
        System.out.println(s.longestConsecutive(new int[]{0, 3, 7, 2, 5, 8, 4, 6, 0, 1})); // 9
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force:** sort the array, then scan for runs where each value is the previous value + 1 (skipping duplicates). That is O(n log n), but the problem asks for O(n).

**Key insight:** put every number into a `HashSet` for O(1) lookups. A number `x` is the **start** of a sequence only when `x - 1` is **not** in the set. Counting upward (`x+1`, `x+2`, ...) only from starts means each sequence is walked exactly once, from its smallest element.

Without the start check, counting from every element repeats work. For example, `[1, 2, ..., n]` would take O(n²) steps.

**Pattern:** Hash Set + "only expand from sequence starts".

#### 2. Algorithm Walkthrough
1. Put all of `nums` into `set`. This also removes duplicates.
2. `best = 0`.
3. For each `num` in `set` (iterating the set, not `nums`, so a duplicated start is never walked twice):
   - If `set.contains(num - 1)`, skip it, because `num` is in the middle of a sequence.
   - Otherwise set `length = 1` and increase it while `set.contains(num + length)`.
   - `best = max(best, length)`.
4. Return `best`.

**Dry run:** `nums = [100, 4, 200, 1, 3, 2]`

| num | num-1 in set? | Action | length |
|-----|---------------|--------|--------|
| 100 | 99: no | start; 101 missing | 1 |
| 4 | 3: yes | skip | - |
| 200 | 199: no | start; 201 missing | 1 |
| 1 | 0: no | start; 2, 3, 4 present, 5 missing | **4** |
| 3 | 2: yes | skip | - |
| 2 | 1: yes | skip | - |

Result: `best = 4`, for the sequence `[1, 2, 3, 4]`. The set's iteration order may differ, but the result is the same.

**Edge cases:**
- Empty array: returns 0.
- Duplicates such as `[0, 0, 1]`: the set removes them, and the answer is 2.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Building the set is O(n). The `while` loop runs only from sequence starts, and each element is stepped over by it at most once, so all the inner loops together cost O(n). The outer loop is O(n).
- **Space Complexity:** O(n) for the hash set.

<a id="cat-two-pointers"></a>

# Two Pointers

<a id="problem-10"></a>

## 10. Valid Palindrome

**LeetCode:** [125. Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)

[Back to Index](#index)

### Problem Description
Return `true` if a string is a palindrome after converting to lowercase and ignoring non-alphanumeric characters.

#### Example 1:
```text
Input: s = "A man, a plan, a canal: Panama"
Output: true
```

#### Example 2:
```text
Input: s = "race a car"
Output: false
```

#### Constraints:
- `1 <= s.length <= 10^5`
- `s` consists of printable ASCII characters.

### Solution
```java
class Solution {
    public boolean isPalindrome(String s) {
        int left = 0, right = s.length() - 1;
        while (left < right) {
            while (left < right && !Character.isLetterOrDigit(s.charAt(left))) left++;
            while (left < right && !Character.isLetterOrDigit(s.charAt(right))) right--;
            if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right))) {
                return false;
            }
            left++;
            right--;
        }
        return true;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.isPalindrome("A man, a plan, a canal: Panama")); // true
        System.out.println(s.isPalindrome("race a car"));                     // false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The string is a palindrome if it reads the same forwards and backwards **after removing non-alphanumeric characters and ignoring case**.

**Simple approach:** build a cleaned, lower-cased copy and compare it with its reverse. This is O(n) time but needs O(n) extra space.

**Key insight:** compare in place with **two pointers** that start at both ends and move toward each other. Each pointer skips characters that are not letters or digits. Then compare the two characters case-insensitively. Any mismatch proves the string is not a palindrome.

**Pattern:** Two pointers moving inward from both ends.

#### 2. Algorithm Walkthrough
1. Set `left = 0` and `right = s.length() - 1`.
2. While `left < right`:
   - Move `left` forward past non-alphanumeric characters, keeping `left < right`.
   - Move `right` backward past non-alphanumeric characters, keeping `left < right`.
   - Compare `Character.toLowerCase` of both characters. If they differ, return `false`.
   - `left++`, `right--`.
3. Return `true`. The pointers met or crossed without a mismatch.

**Dry run:** `s = "A man, a plan, a canal: Panama"` (indices 0..29)

| left → char | right → char | Equal (ignoring case)? |
|-------------|--------------|------------------------|
| 0 'A' | 29 'a' | yes |
| 2 'm' (skipped space) | 28 'm' | yes |
| 3 'a' | 27 'a' | yes |
| 4 'n' | 26 'n' | yes |
| 7 'a' (skipped `,` and space) | 25 'a' | yes |
| 9 'p' | 24 'P' | yes |
| ... | ... | all match up to the middle |

Result: `true`. For `"race a car"`, the comparison `'e'` vs `'a'` fails, so the result is `false`.

**Edge cases:**
- A string with only punctuation, such as `" "` or `".,"`: the pointers meet without any comparison, so the result is `true` (an empty string is a palindrome).
- Digits count as characters. `"0P"` returns `false`.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each pointer moves in one direction only, so together they visit each character at most once.
- **Space Complexity:** O(1). Only two indices are used, and no cleaned copy is built.

<a id="problem-11"></a>

## 11. Two Sum II - Input Array Is Sorted

**LeetCode:** [167. Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

[Back to Index](#index)

### Problem Description
Given a sorted array `numbers` and a `target`, return the 1-indexed positions of two numbers that add up to `target`.

#### Example 1:
```text
Input: numbers = [2, 7, 11, 15], target = 9
Output: [1, 2]
```

#### Example 2:
```text
Input: numbers = [2, 3, 4], target = 6
Output: [1, 3]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public int[] twoSum(int[] numbers, int target) {
        int left = 0, right = numbers.length - 1;
        while (left < right) {
            int sum = numbers[left] + numbers[right];
            if (sum == target) return new int[]{left + 1, right + 1};
            if (sum < target) left++;
            else right--;
        }
        return new int[]{};
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(Arrays.toString(s.twoSum(new int[]{2, 7, 11, 15}, 9)));  // [1, 2]
        System.out.println(Arrays.toString(s.twoSum(new int[]{2, 3, 4}, 6)));       // [1, 3]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The array is **sorted**, and that order is what makes O(1) space possible. A hash map (as in Two Sum) would work, but it needs O(n) space.

**Key insight:** put `left` at the smallest value and `right` at the largest.
- If `sum < target`, the sum must grow. `numbers[left]` cannot be part of the answer, because even its largest possible partner (`numbers[right]`) is too small. Discard it with `left++`.
- If `sum > target`, `numbers[right]` is too large even with the smallest partner. Discard it with `right--`.
- Each step removes one candidate that cannot be in the answer, so the pair is never skipped.

**Pattern:** Two pointers on a sorted array.

#### 2. Algorithm Walkthrough
1. Set `left = 0` and `right = n - 1`.
2. While `left < right`:
   - `sum = numbers[left] + numbers[right]`.
   - If `sum == target`, return `{left + 1, right + 1}`. The answer uses **1-indexed** positions.
   - If `sum < target`, `left++`.
   - Otherwise `right--`.
3. Return an empty array. This is unreachable, because exactly one solution is guaranteed.

**Dry run:** `numbers = [2, 7, 11, 15]`, `target = 9`

| left | right | sum | Action |
|------|-------|-----|--------|
| 0 (2) | 3 (15) | 17 | > 9, so right-- |
| 0 (2) | 2 (11) | 13 | > 9, so right-- |
| 0 (2) | 1 (7) | **9** | return `[1, 2]` |

**Edge cases:**
- Negative numbers work the same way, because only the order matters.
- Duplicate values such as `[1, 3, 3, 4]` with `target = 6` give `[2, 3]`.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each iteration moves one pointer inward, so there are at most n-1 iterations.
- **Space Complexity:** O(1). Only two indices are used.

<a id="problem-12"></a>

## 12. 3Sum

**LeetCode:** [15. 3Sum](https://leetcode.com/problems/3sum/)

[Back to Index](#index)

### Problem Description
Return all unique triplets `[a, b, c]` in `nums` such that `a + b + c == 0`.

#### Example 1:
```text
Input: nums = [-1, 0, 1, 2, -1, -4]
Output: [[-1, -1, 2], [-1, 0, 1]]
```

#### Example 2:
```text
Input: nums = [0, 1, 1]
Output: []
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
import java.util.*;

class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();

        for (int i = 0; i < nums.length - 2; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) continue; // skip duplicate first elements

            int left = i + 1, right = nums.length - 1;
            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];
                if (sum < 0) {
                    left++;
                } else if (sum > 0) {
                    right--;
                } else {
                    result.add(Arrays.asList(nums[i], nums[left], nums[right]));
                    left++;
                    right--;
                    while (left < right && nums[left] == nums[left - 1]) left++;   // skip duplicates
                    while (left < right && nums[right] == nums[right + 1]) right--;
                }
            }
        }
        return result;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.threeSum(new int[]{-1, 0, 1, 2, -1, -4})); // [[-1, -1, 2], [-1, 0, 1]]
        System.out.println(s.threeSum(new int[]{0, 1, 1}));             // []
        System.out.println(s.threeSum(new int[]{0, 0, 0}));             // [[0, 0, 0]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force:** three nested loops over all triplets, with a set to remove duplicates. That is O(n³).

**Key insight:** **sort** the array, then fix the first element `nums[i]`. The task becomes *Two Sum II* on the sorted suffix `nums[i+1..]`, with target `-nums[i]`. That inner search takes O(n) with two pointers, so the total is O(n²).

Sorting also makes **duplicates easy to skip**, because equal values sit next to each other:
- Skip an `i` whose value equals `nums[i-1]`. Those triplets were already found.
- After recording a triplet, move `left` and `right` past any repeated values.

**Pattern:** Sort + fix one element + two pointers.

#### 2. Algorithm Walkthrough
1. Sort `nums`.
2. For `i = 0 .. n-3`:
   - If `i > 0` and `nums[i] == nums[i-1]`, skip this `i` (`continue`).
   - Set `left = i + 1` and `right = n - 1`.
   - While `left < right`:
     - `sum = nums[i] + nums[left] + nums[right]`.
     - If `sum < 0`, `left++` to make the sum larger.
     - If `sum > 0`, `right--` to make the sum smaller.
     - If `sum == 0`, record the triplet, then `left++` and `right--`, then skip duplicates on both sides.
3. Return `result`.

**Dry run:** `nums = [-1, 0, 1, 2, -1, -4]`, which sorts to `[-4, -1, -1, 0, 1, 2]`

| i (val) | left, right | sum | Action |
|---------|-------------|-----|--------|
| 0 (-4) | 1, 5 | -3 | left++ |
| | 2, 5 | -3 | left++ |
| | 3, 5 | -2 | left++ |
| | 4, 5 | -1 | left++, so left == right and the loop ends |
| 1 (-1) | 2, 5 | 0 | record **[-1, -1, 2]**, then left=3, right=4 |
| | 3, 4 | 0 | record **[-1, 0, 1]**, then left=4, right=3 and the loop ends |
| 2 (-1) | - | - | same as `nums[1]`, so skip |
| 3 (0) | 4, 5 | 3 | right--, so the loop ends |

Result: `[[-1, -1, 2], [-1, 0, 1]]`

**Possible improvement:** stop early (`break`) when `nums[i] > 0`. Every remaining value is positive, so no further triplet can sum to 0.

#### 3. Complexity Analysis
- **Time Complexity:** O(n²). Sorting is O(n log n). The outer loop runs n times, and each two-pointer scan is O(n). The O(n²) part dominates.
- **Space Complexity:** O(1) extra apart from the output. Sorting a primitive array in Java uses O(log n) stack space.

<a id="problem-13"></a>

## 13. Container With Most Water

**LeetCode:** [11. Container With Most Water](https://leetcode.com/problems/container-with-most-water/)

[Back to Index](#index)

### Problem Description
Given heights of vertical lines, find two lines that together with the x-axis form a container holding the most water.

#### Example 1:
```text
Input: height = [1, 8, 6, 2, 5, 4, 8, 3, 7]
Output: 49
```

#### Example 2:
```text
Input: height = [1, 1]
Output: 1
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int maxArea(int[] height) {
        int left = 0, right = height.length - 1;
        int best = 0;
        while (left < right) {
            int width = right - left;
            int h = Math.min(height[left], height[right]);
            best = Math.max(best, width * h);
            // Move the shorter line, since it is the limiting factor
            if (height[left] < height[right]) left++;
            else right--;
        }
        return best;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.maxArea(new int[]{1, 8, 6, 2, 5, 4, 8, 3, 7})); // 49
        System.out.println(s.maxArea(new int[]{1, 1}));                      // 1
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Each pair of lines `(i, j)` holds `min(height[i], height[j]) × (j - i)` units of water.

**Brute force:** check all pairs, which is O(n²).

**Key insight:** start with the **widest** container (`left = 0`, `right = n - 1`) and move inward. Each move makes the width smaller by 1, so the area can only grow if the limiting height grows.
- The water level is set by the **shorter** line.
- Moving the *taller* line inward can never help. The width shrinks, and the height is still capped by the same short line.
- So the only move that can lead to a bigger area is to move the **shorter** line and hope to find a taller one.

Moving the shorter pointer therefore throws away only pairs that cannot beat the area already recorded.

**Pattern:** Greedy two pointers that shrink from both ends.

#### 2. Algorithm Walkthrough
1. Set `left = 0`, `right = n - 1` and `best = 0`.
2. While `left < right`:
   - `width = right - left`, `h = min(height[left], height[right])`.
   - `best = max(best, width × h)`.
   - If `height[left] < height[right]`, `left++`. Otherwise `right--`. On a tie either move is safe.
3. Return `best`.

**Dry run:** `height = [1, 8, 6, 2, 5, 4, 8, 3, 7]`

| left (h) | right (h) | width | area | best | Move |
|----------|-----------|-------|------|------|------|
| 0 (1) | 8 (7) | 8 | 8 | 8 | left (1 < 7) |
| 1 (8) | 8 (7) | 7 | **49** | 49 | right |
| 1 (8) | 7 (3) | 6 | 18 | 49 | right |
| 1 (8) | 6 (8) | 5 | 40 | 49 | right (tie) |
| 1 (8) | 5 (4) | 4 | 16 | 49 | right |
| 1 (8) | 4 (5) | 3 | 15 | 49 | right |
| 1 (8) | 3 (2) | 2 | 4 | 49 | right |
| 1 (8) | 2 (6) | 1 | 6 | 49 | right, and the loop ends |

Result: **49**

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Every iteration moves exactly one pointer inward, so there are n-1 iterations in total.
- **Space Complexity:** O(1). Only a few integer variables are used.

<a id="problem-14"></a>

## 14. Trapping Rain Water

**LeetCode:** [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/)

[Back to Index](#index)

### Problem Description
Given an elevation map, compute how much rain water can be trapped after raining.

#### Example 1:
```text
Input: height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]
Output: 6
```

#### Example 2:
```text
Input: height = [4, 2, 0, 3, 2, 5]
Output: 9
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int trap(int[] height) {
        int left = 0, right = height.length - 1;
        int leftMax = 0, rightMax = 0;
        int water = 0;

        while (left < right) {
            if (height[left] < height[right]) {
                // The left side is the limit, so its water level is known
                leftMax = Math.max(leftMax, height[left]);
                water += leftMax - height[left];
                left++;
            } else {
                rightMax = Math.max(rightMax, height[right]);
                water += rightMax - height[right];
                right--;
            }
        }
        return water;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.trap(new int[]{0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1})); // 6
        System.out.println(s.trap(new int[]{4, 2, 0, 3, 2, 5}));                   // 9
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The water above bar `i` is `min(maxLeft[i], maxRight[i]) - height[i]`. Here `maxLeft[i]` is the tallest bar at or to the left of `i`, and `maxRight[i]` is the tallest at or to the right. The water level is set by the *lower* of the two walls.

**Approach 1 (prefix arrays):** precompute `maxLeft[]` and `maxRight[]`, then sum the formula. This is O(n) time and O(n) space.

**Key insight (two pointers, O(1) space):** the exact value of the taller side is not needed. Suppose `height[left] < height[right]`. There is a bar on the right at least as tall as `height[left]`, so the right wall for position `left` is **at least** that tall. The water at `left` is therefore limited only by `leftMax`, which is already known. That means the water at `left` can be settled and the pointer advanced. The right side works the same way.

**Pattern:** Two pointers with running maximums.

#### 2. Algorithm Walkthrough
1. Set `left = 0`, `right = n - 1`, `leftMax = rightMax = 0` and `water = 0`.
2. While `left < right`:
   - If `height[left] < height[right]`, the left side is the bottleneck:
     - `leftMax = max(leftMax, height[left])`
     - `water += leftMax - height[left]`. This is 0 when the current bar is the new maximum.
     - `left++`
   - Otherwise, do the same on the right side with `rightMax` and `right--`.
3. Return `water`.

**Dry run:** `height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]`

| left | right | Side | Max after | Water added | Total |
|------|-------|------|-----------|-------------|-------|
| 0 | 11 | L (0<1) | leftMax=0 | 0 | 0 |
| 1 | 11 | R (1≥1) | rightMax=1 | 0 | 0 |
| 1 | 10 | L (1<2) | leftMax=1 | 0 | 0 |
| 2 | 10 | L (0<2) | leftMax=1 | 1 | 1 |
| 3 | 10 | R (2≥2) | rightMax=2 | 0 | 1 |
| 3 | 9 | R (2≥1) | rightMax=2 | 1 | 2 |
| 3 | 8 | R (2≥2) | rightMax=2 | 0 | 2 |
| 3 | 7 | L (2<3) | leftMax=2 | 0 | 2 |
| 4 | 7 | L | leftMax=2 | 1 | 3 |
| 5 | 7 | L | leftMax=2 | 2 | 5 |
| 6 | 7 | L | leftMax=2 | 1 | **6** |

The pointers meet at index 7 (the tallest bar), so the result is **6**.

**Edge cases:** an array with fewer than 3 bars, or one that only rises or only falls, traps 0.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each step settles one index and moves one pointer.
- **Space Complexity:** O(1). This beats the O(n) space of the prefix-array and monotonic-stack approaches.

<a id="cat-sliding-window"></a>

# Sliding Window

<a id="problem-15"></a>

## 15. Best Time to Buy and Sell Stock

**LeetCode:** [121. Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)

[Back to Index](#index)

### Problem Description
Given an array `prices` where `prices[i]` is the price of a given stock on the `i`th day, find the maximum profit you can achieve from a single buy and sell transaction. If no profit can be achieved, return `0`.

#### Example 1:
```text
Input: prices = prices
Output: 5
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int maxProfit(int[] prices) {
        int minPrice = Integer.MAX_VALUE;
        int maxProfit = 0;
        for (int price : prices) {
            if (price < minPrice) {
                minPrice = price;
            } else if (price - minPrice > maxProfit) {
                maxProfit = price - minPrice;
            }
        }
        return maxProfit;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] prices = {7, 1, 5, 3, 6, 4};
        System.out.println(s.maxProfit(prices)); // Expected: 5
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The goal is the largest `prices[j] - prices[i]` with `i < j` (buy before sell). If no trade makes money, the answer is 0.

**Brute force:** try every buy/sell pair, which is O(n²).

**Key insight:** if day `j` is the sell day, the best buy day is simply the **cheapest price seen before `j`**. Keep a running `minPrice` while scanning left to right. At each day, check whether selling today beats the best profit so far.

This is a one-pass greedy form of Kadane-style thinking. It also works as a sliding window, where the left edge jumps to every new low.

**Pattern:** Running minimum / greedy single pass.

#### 2. Algorithm Walkthrough
1. Set `minPrice = Integer.MAX_VALUE` and `maxProfit = 0`.
2. For each `price`:
   - If `price < minPrice`, this is a new cheapest buy day, so update `minPrice`. Selling on the same day earns nothing, so the profit check can be skipped.
   - Otherwise, if `price - minPrice > maxProfit`, update `maxProfit`.
3. Return `maxProfit`.

**Dry run:** `prices = [7, 1, 5, 3, 6, 4]`

| price | minPrice | Profit if sold today | maxProfit |
|-------|----------|----------------------|-----------|
| 7 | 7 | - | 0 |
| 1 | 1 | - | 0 |
| 5 | 1 | 4 | 4 |
| 3 | 1 | 2 | 4 |
| 6 | 1 | **5** | 5 |
| 4 | 1 | 3 | 5 |

Result: **5** (buy at 1, sell at 6)

**Edge cases:**
- Strictly falling prices such as `[7, 6, 4, 3, 1]`: `minPrice` keeps updating and the result is 0.
- A single day: the result is 0.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). One pass with O(1) work per day.
- **Space Complexity:** O(1). Only two variables are used.

<a id="problem-16"></a>

## 16. Longest Substring Without Repeating Characters

**LeetCode:** [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

[Back to Index](#index)

### Problem Description
Given a string `s`, find the length of the longest substring without duplicate characters.

#### Example 1:
```text
Input: s = "abcabcbb"
Output: 3
```

#### Constraints:
- `1 <= s.length <= 10^5`
- `s` consists of printable ASCII characters.

### Solution
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int lengthOfLongestSubstring(String s) {
        Map<Character, Integer> lastSeen = new HashMap<>();
        int maxLen = 0, left = 0;
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            if (lastSeen.containsKey(c)) {
                left = Math.max(left, lastSeen.get(c) + 1);
            }
            lastSeen.put(c, right);
            maxLen = Math.max(maxLen, right - left + 1);
        }
        return maxLen;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.lengthOfLongestSubstring("abcabcbb")); // Expected: 3
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force:** check every substring for unique characters. That is O(n³), or O(n²) with a set.

**Key insight (sliding window):** keep a window `[left, right]` that never contains a repeated character. Extend `right` one character at a time. When `s[right]` already appears inside the window, the window is valid again only once `left` moves **just past the previous occurrence** of that character.

Storing each character's **last seen index** lets `left` jump straight to that spot. It does not have to step forward one character at a time.

`Math.max(left, ...)` matters here. The last occurrence might be *before* the current window (it was already dropped), and `left` must never move backwards. Example: `"abba"`.

**Pattern:** Variable-size sliding window + Hash Map of last positions.

#### 2. Algorithm Walkthrough
1. Create `lastSeen` (char → index) and set `left = 0`, `maxLen = 0`.
2. For `right = 0 .. n-1`:
   - `c = s.charAt(right)`.
   - If `c` was seen before, `left = max(left, lastSeen[c] + 1)`.
   - `lastSeen[c] = right`.
   - `maxLen = max(maxLen, right - left + 1)`.
3. Return `maxLen`.

**Dry run:** `s = "abcabcbb"`

| right | c | lastSeen[c] before | left | Window | len | maxLen |
|-------|---|--------------------|------|--------|-----|--------|
| 0 | a | - | 0 | a | 1 | 1 |
| 1 | b | - | 0 | ab | 2 | 2 |
| 2 | c | - | 0 | abc | 3 | **3** |
| 3 | a | 0 | 1 | bca | 3 | 3 |
| 4 | b | 1 | 2 | cab | 3 | 3 |
| 5 | c | 2 | 3 | abc | 3 | 3 |
| 6 | b | 4 | 5 | cb | 2 | 3 |
| 7 | b | 6 | 7 | b | 1 | 3 |

Result: **3**

**Why `max` matters (`"abba"`):** at `right = 3` (`'a'`), `lastSeen['a'] = 0` would give `left = 1`. But `left` is already 2 (it moved when the second `'b'` was seen). Keeping `left = 2` gives the correct window `"ba"`.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). `right` visits each character once, and `left` only moves forward (by jumping).
- **Space Complexity:** O(min(n, Σ)), where Σ is the character set size (for example 128 for ASCII). The map holds at most one entry per distinct character. An `int[128]` array gives O(1) space.

<a id="problem-17"></a>

## 17. Longest Repeating Character Replacement

**LeetCode:** [424. Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)

[Back to Index](#index)

### Problem Description
Given a string `s` and an integer `k`, return the length of the longest substring containing the same letter you can achieve after choosing at most `k` characters and replacing them with any other uppercase English character.

#### Example 1:
```text
Input: s = "AABABBA", k = 1
Output: 4
```

#### Constraints:
- `1 <= s.length <= 10^5`
- `s` consists of printable ASCII characters.

### Solution
```java
class Solution {
    public int characterReplacement(String s, int k) {
        int[] count = new int[26];
        int maxCount = 0, left = 0, maxLen = 0;
        for (int right = 0; right < s.length(); right++) {
            maxCount = Math.max(maxCount, ++count[s.charAt(right) - 'A']);
            while ((right - left + 1) - maxCount > k) {
                count[s.charAt(left) - 'A']--;
                left++;
            }
            maxLen = Math.max(maxLen, right - left + 1);
        }
        return maxLen;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.characterReplacement("AABABBA", 1)); // Expected: 4
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A window can be turned into a single repeated letter with at most `k` replacements exactly when:

`windowLength - (count of the most frequent letter in the window) ≤ k`

Every character that is not the majority letter needs one replacement.

**Brute force:** check that condition for every substring, which is O(26 · n²).

**Key insight (sliding window):** grow `right`. Whenever the condition breaks, shrink `left`. Track `maxCount`, the highest frequency of any letter seen in a window.

**Why a stale `maxCount` is fine:** `maxCount` is never reduced when `left` moves, so it can overstate the real majority count. The answer only improves when a window gets *longer*, and that requires a *higher* `maxCount` than before. A stale value can let a window keep its size, but it can never wrongly report a larger answer. This saves the O(26) re-scan.

**Pattern:** Sliding window with a validity condition.

#### 2. Algorithm Walkthrough
1. Create `int[] count = new int[26]` and set `maxCount = left = maxLen = 0`.
2. For `right = 0 .. n-1`:
   - Increment `count[s[right]]` and update `maxCount`.
   - While `(right - left + 1) - maxCount > k`, decrement `count[s[left]]` and do `left++`.
   - `maxLen = max(maxLen, right - left + 1)`.
3. Return `maxLen`.

**Dry run:** `s = "AABABBA"`, `k = 1`

| right | char | counts (A,B) | maxCount | Window | Replacements needed | Action | maxLen |
|-------|------|--------------|----------|--------|---------------------|--------|--------|
| 0 | A | 1,0 | 1 | A | 0 | - | 1 |
| 1 | A | 2,0 | 2 | AA | 0 | - | 2 |
| 2 | B | 2,1 | 2 | AAB | 1 | - | 3 |
| 3 | A | 3,1 | 3 | AABA | 1 | - | **4** |
| 4 | B | 3,2 → 2,2 | 3 | AABAB → ABAB | 2 → 1 | shrink (left=1) | 4 |
| 5 | B | 2,3 → 1,3 | 3 | ABABB → BABB | 2 → 1 | shrink (left=2) | 4 |
| 6 | A | 2,3 → 2,2 | 3 | BABBA → ABBA | 2 → 1 | shrink (left=3) | 4 |

Result: **4** (`"AABA"`, where the single `B` is replaced)

#### 3. Complexity Analysis
- **Time Complexity:** O(n). `right` moves n times and `left` moves at most n times in total. The `while` body runs O(n) times overall.
- **Space Complexity:** O(1). The count array has a fixed size of 26.

<a id="problem-18"></a>

## 18. Permutation in String

**LeetCode:** [567. Permutation in String](https://leetcode.com/problems/permutation-in-string/)

[Back to Index](#index)

### Problem Description
Given two strings `s1` and `s2`, return `true` if `s2` contains a permutation of `s1`, or `false` otherwise.

#### Example 1:
```text
Input: s1 = "ab", s2 = "eidbaooo"
Output: true
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Arrays;

class Solution {
    public boolean checkInclusion(String s1, String s2) {
        int n1 = s1.length(), n2 = s2.length();
        if (n1 > n2) return false;
        int[] count1 = new int[26];
        int[] count2 = new int[26];
        for (int i = 0; i < n1; i++) {
            count1[s1.charAt(i) - 'a']++;
            count2[s2.charAt(i) - 'a']++;
        }
        if (Arrays.equals(count1, count2)) return true;
        for (int i = n1; i < n2; i++) {
            count2[s2.charAt(i) - 'a']++;
            count2[s2.charAt(i - n1) - 'a']--;
            if (Arrays.equals(count1, count2)) return true;
        }
        return false;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.checkInclusion("ab", "eidbaooo")); // Expected: true
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
`s2` contains a permutation of `s1` if **some window of length `|s1|` in `s2` has the same letter counts as `s1`**. Order does not matter, as with anagrams.

**Brute force:** generate all permutations of `s1` (O(n1!)), or sort every window (O(n2 · n1 log n1)).

**Key insight (fixed-size sliding window):** keep the letter counts of the current window. When the window slides by one, only two counts change:
- `+1` for the character entering on the right.
- `-1` for the character leaving on the left.

Comparing two `int[26]` arrays takes constant time (26 steps).

**Pattern:** Fixed-size sliding window + frequency array.

#### 2. Algorithm Walkthrough
1. If `n1 > n2`, return `false`.
2. Fill `count1` from `s1`, and `count2` from the first `n1` characters of `s2`.
3. If they are equal, return `true`.
4. For `i = n1 .. n2-1`:
   - `count2[s2[i]]++` adds the new right character.
   - `count2[s2[i - n1]]--` removes the character that left the window.
   - If `Arrays.equals(count1, count2)`, return `true`.
5. Return `false`.

**Dry run:** `s1 = "ab"`, `s2 = "eidbaooo"`

`count1 = {a:1, b:1}`

| Window | Added | Removed | count2 (non-zero) | Match? |
|--------|-------|---------|-------------------|--------|
| "ei" | - | - | e:1, i:1 | no |
| "id" | d | e | i:1, d:1 | no |
| "db" | b | i | d:1, b:1 | no |
| "ba" | a | d | b:1, a:1 | **yes** |

Result: `true`

**Optimization:** keep a `matches` counter for how many of the 26 letters currently agree. Each slide then updates it in O(1) instead of comparing whole arrays.

#### 3. Complexity Analysis
- **Time Complexity:** O(n1 + 26 · (n2 - n1)), which is O(n2). Each slide does O(1) updates plus a 26-element comparison.
- **Space Complexity:** O(1). There are two fixed-size arrays of 26 ints.

<a id="problem-19"></a>

## 19. Minimum Window Substring

**LeetCode:** [76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)

[Back to Index](#index)

### Problem Description
Given two strings `s` and `t`, return the minimum window substring of `s` such that every character in `t` (including duplicates) is included in the window. If no such substring exists, return `""`.

#### Example 1:
```text
Input: s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
```

#### Constraints:
- `1 <= s.length, t.length <= 10^5`
- `s` and `t` consist of lowercase English letters.

### Solution
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public String minWindow(String s, String t) {
        if (s.isEmpty() || t.isEmpty()) return "";
        Map<Character, Integer> target = new HashMap<>();
        for (char c : t.toCharArray()) {
            target.put(c, target.getOrDefault(c, 0) + 1);
        }
        Map<Character, Integer> window = new HashMap<>();
        int have = 0, need = target.size();
        int minLen = Integer.MAX_VALUE, start = 0;
        int left = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            window.put(c, window.getOrDefault(c, 0) + 1);
            if (target.containsKey(c) && window.get(c).intValue() == target.get(c).intValue()) {
                have++;
            }
            while (have == need) {
                if (right - left + 1 < minLen) {
                    minLen = right - left + 1;
                    start = left;
                }
                char lc = s.charAt(left);
                window.put(lc, window.get(lc) - 1);
                if (target.containsKey(lc) && window.get(lc) < target.get(lc)) {
                    have--;
                }
                left++;
            }
        }
        return minLen == Integer.MAX_VALUE ? "" : s.substring(start, start + minLen);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.minWindow("ADOBECODEBANC", "ABC")); // Expected: "BANC"
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The goal is the **shortest** substring of `s` that contains every character of `t`, **including duplicates**.

**Brute force:** check all O(n²) substrings against the counts of `t`, which is O(n² · |Σ|).

**Key insight (expand / contract window):**
- **Expand** `right` until the window is *valid* (covers all of `t`).
- Then **contract** `left` as far as possible while the window stays valid. Record the minimum length each time.
- Once removing a character breaks validity, go back to expanding.

Checking validity with a full map comparison each time would be slow. Instead track:
- `need`: the number of **distinct** characters in `t`.
- `have`: how many of those characters currently meet their required count in the window.

The window is valid exactly when `have == need`. `have` changes only when a character's count crosses its target. It goes up when the count reaches the target, and down when it drops below.

**Pattern:** Variable-size sliding window with a "have/need" counter.

#### 2. Algorithm Walkthrough
1. Build `target` counts from `t`, and set `need = target.size()`.
2. For each `right`:
   - Increment `window[c]`.
   - If `c` is in `target` and `window[c] == target[c]` (exactly, so it is counted once), `have++`.
   - **While `have == need`:**
     - If `right - left + 1 < minLen`, record `minLen` and `start = left`.
     - Decrement `window[s[left]]`. If it drops below `target`, `have--`.
     - `left++`.
3. Return `s.substring(start, start + minLen)`, or `""` if no valid window was found.

**Dry run:** `s = "ADOBECODEBANC"`, `t = "ABC"` (need = 3). Key moments:

| right (char) | Event | Window | Best so far |
|--------------|-------|--------|-------------|
| 5 (C) | have=3, valid | `ADOBEC` [0..5] | len 6 at 0 |
| | remove A, so have=2 | `DOBEC` | |
| 10 (A) | have=3, valid | `DOBECODEBA` [1..10] | 6 |
| | shrink past D, O, B (an extra B remains), E | `CODEBA` (len 6, not better) | |
| | remove C, so have=2 | `ODEBA` | |
| 12 (C) | have=3, valid | `ODEBANC` [6..12] | 6 |
| | remove O, D | `EBANC` len 5 | len 5 at 8 |
| | remove E | `BANC` len 4 | **len 4 at 9** |
| | remove B, so have=2 | stop | |

Result: `"BANC"`

**Edge cases:**
- `t` longer than `s`, or a character missing from `s`: `minLen` stays `MAX_VALUE`, so the result is `""`.
- Duplicates in `t` such as `"AA"` need two `A`s, because the check compares counts.

#### 3. Complexity Analysis
- **Time Complexity:** O(|s| + |t|). Building `target` is O(|t|). `right` moves |s| times and `left` moves at most |s| times. Each step does O(1) map work.
- **Space Complexity:** O(|Σ|), where Σ is the character set. Both maps hold at most one entry per distinct character (52 for English letters).

<a id="problem-20"></a>

## 20. Sliding Window Maximum

**LeetCode:** [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)

[Back to Index](#index)

### Problem Description
Given an array of integers `nums` and a sliding window of size `k` moving from left to right, return the max sliding window.

#### Example 1:
```text
Input: nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3
Output: [3, 3, 5, 5, 6, 7]
```

#### Example 2:
```text
Input: nums = [1], k = 1
Output: [1]
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `1 <= k <= nums.length`

### Solution
```java
import java.util.ArrayDeque;
import java.util.Arrays;
import java.util.Deque;

class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        if (nums == null || k <= 0) return new int[0];
        int n = nums.length;
        int[] result = new int[n - k + 1];
        Deque<Integer> deque = new ArrayDeque<>();

        for (int i = 0; i < n; i++) {
            if (!deque.isEmpty() && deque.peekFirst() < i - k + 1) {
                deque.pollFirst();
            }
            while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i]) {
                deque.pollLast();
            }
            deque.offerLast(i);
            if (i >= k - 1) {
                result[i - k + 1] = nums[deque.peekFirst()];
            }
        }
        return result;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] nums = {1, 3, -1, -3, 5, 3, 6, 7};
        System.out.println(Arrays.toString(s.maxSlidingWindow(nums, 3))); // Expected: [3, 3, 5, 5, 6, 7]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force:** for each of the n-k+1 windows, scan k elements to find the maximum. That is O(n · k). A max-heap gives O(n log n).

**Key insight (monotonic deque):** keep a deque of **indices** whose values are in **decreasing order** from front to back.
- When a new element `nums[i]` arrives, any element in the deque that is **smaller** than it can never be a window maximum again. `nums[i]` is larger and will stay in the window longer. Pop those elements from the back.
- The **front** of the deque is always the maximum of the current window.
- Indices that fall out of the window (`< i - k + 1`) are removed from the front.

Storing indices instead of values is what makes the "is it still in the window?" check possible.

**Pattern:** Monotonic decreasing deque.

#### 2. Algorithm Walkthrough
For each index `i`:
1. **Remove the expired front:** if `deque.peekFirst() < i - k + 1`, `pollFirst()`. At most one index expires per step.
2. **Keep the deque decreasing:** while the back value is `< nums[i]`, `pollLast()`.
3. **Add:** `offerLast(i)`.
4. **Record:** once `i >= k - 1` (the first full window), `result[i - k + 1] = nums[deque.peekFirst()]`.

**Dry run:** `nums = [1, 3, -1, -3, 5, 3, 6, 7]`, `k = 3`

| i | nums[i] | Expired? | Popped from back | Deque (indices → values) | Output |
|---|---------|----------|------------------|--------------------------|--------|
| 0 | 1 | - | - | [0→1] | - |
| 1 | 3 | - | 0 | [1→3] | - |
| 2 | -1 | - | - | [1→3, 2→-1] | **3** |
| 3 | -3 | - | - | [1→3, 2→-1, 3→-3] | **3** |
| 4 | 5 | index 1 | 3, 2 | [4→5] | **5** |
| 5 | 3 | - | - | [4→5, 5→3] | **5** |
| 6 | 6 | - | 5, 4 | [6→6] | **6** |
| 7 | 7 | - | 6 | [7→7] | **7** |

Result: `[3, 3, 5, 5, 6, 7]`

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each index is pushed once and popped at most once (from the front or the back), so the total deque work is O(n), even with the inner `while`.
- **Space Complexity:** O(k) for the deque. The O(n - k + 1) output array is separate.

<a id="cat-stack"></a>

# Stack

<a id="problem-21"></a>

## 21. Valid Parentheses

**LeetCode:** [20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)

[Back to Index](#index)

### Problem Description
Given a string `s` containing just the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`, determine if the input string is valid.

#### Example 1:
```text
Input: s = "()[]{}"
Output: true
```

#### Example 2:
```text
Input: s = "(]"
Output: false
```

#### Example 3:
```text
Input: s = "([)]"
Output: false
Explanation: ")" arrives while "[" is still open.
```

#### Example 4:
```text
Input: s = "{[]}"
Output: true
```

#### Constraints:
- `1 <= s.length <= 10^5`
- `s` consists of printable ASCII characters.

### Solution
```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public boolean isValid(String s) {
        Deque<Character> stack = new ArrayDeque<>();
        for (char c : s.toCharArray()) {
            if (c == '(') stack.push(')');
            else if (c == '{') stack.push('}');
            else if (c == '[') stack.push(']');
            else if (stack.isEmpty() || stack.pop() != c) return false;
        }
        return stack.isEmpty();
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.isValid("()[]{}")); // Expected: true
        System.out.println(s.isValid("(]"));     // Expected: false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Brackets must close in **reverse order of opening**: the most recently opened bracket must close first. That last-in, first-out rule is exactly how a **stack** works.

**Small trick:** when an opening bracket is seen, push the **closing bracket that is expected** instead of the opener. When a closing bracket arrives, pop and compare. No separate opener-to-closer lookup is needed.

**Pattern:** Stack for matching nested pairs.

#### 2. Algorithm Walkthrough
1. Create an empty `Deque<Character> stack`.
2. For each character `c`:
   - `'('` → push `')'`. `'{'` → push `'}'`. `'['` → push `']'`.
   - Any closer: if the stack is empty (a closer with no opener) or `stack.pop() != c` (the wrong type), return `false`.
3. Return `stack.isEmpty()`. Any leftover items are openers that were never closed.

**Dry run 1:** `s = "{[()]}"`

| c | Action | Stack (top on the right) |
|---|--------|--------------------------|
| { | push } | } |
| [ | push ] | } ] |
| ( | push ) | } ] ) |
| ) | pop ) == ) | } ] |
| ] | pop ] == ] | } |
| } | pop } == } | (empty) |

The stack is empty, so the result is `true`.

**Dry run 2:** `s = "(]"`. Push `)`, then `]` arrives and the pop gives `)`. They differ, so the result is `false`.

**Edge cases:**
- Odd length: it can never be valid. An early `if (s.length() % 2 == 1) return false;` is a cheap shortcut.
- Only openers such as `"(("`: the stack is not empty at the end, so the result is `false`.
- Only closers such as `"))"`: the stack is empty on the first pop, so the result is `false`.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). One pass with O(1) push and pop.
- **Space Complexity:** O(n). In the worst case, such as all openers, the stack holds n entries.

<a id="problem-22"></a>

## 22. Min Stack

**LeetCode:** [155. Min Stack](https://leetcode.com/problems/min-stack/)

[Back to Index](#index)

### Problem Description
Design a stack that supports `push`, `pop`, `top`, and retrieving the minimum element in constant time.

#### Example 1:
```text
Input: ["MinStack", "push", "push", "push", "getMin", "pop", "top", "getMin"]
       [[], [-2], [0], [-3], [], [], [], []]
Output: [null, null, null, null, -3, null, 0, -2]
Explanation: after pushing -2, 0, -3 the minimum is -3. After pop(), the top is 0 and the minimum is -2.
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.ArrayDeque;
import java.util.Deque;

class MinStack {
    private Deque<Integer> stack = new ArrayDeque<>();
    private Deque<Integer> minStack = new ArrayDeque<>();

    public MinStack() {}

    public void push(int val) {
        stack.push(val);
        if (minStack.isEmpty() || val <= minStack.peek()) {
            minStack.push(val);
        }
    }

    public void pop() {
        if (stack.peek().equals(minStack.peek())) {
            minStack.pop();
        }
        stack.pop();
    }

    public int top() {
        return stack.peek();
    }

    public int getMin() {
        return minStack.peek();
    }
}

class Solution {
    public static void main(String[] args) {
        MinStack minStack = new MinStack();
        minStack.push(-2);
        minStack.push(0);
        minStack.push(-3);
        System.out.println(minStack.getMin()); // Expected: -3
        minStack.pop();
        System.out.println(minStack.top());    // Expected: 0
        System.out.println(minStack.getMin()); // Expected: -2
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
`push`, `pop`, `top` and `getMin` must all run in **O(1)**. A normal stack already handles the first three, so the hard part is `getMin`. Scanning for the minimum is O(n), and storing a single `min` variable breaks when that minimum is popped.

**Key insight:** keep a second stack, `minStack`, whose top is always **the minimum of all elements currently in the main stack**.
- On `push(val)`, also push `val` onto `minStack` if `val <= minStack.peek()`, because it becomes the new minimum.
- On `pop()`, if the popped value equals `minStack.peek()`, pop `minStack` too. The minimum is being removed, so the previous minimum becomes current again.

**Why `<=` and not `<`:** duplicate minimums must each be recorded. Otherwise, after `push(0), push(0), pop()`, `minStack` would be empty while the main stack still holds a 0.

**Why `.equals()`:** the stacks hold `Integer` objects. `==` compares references, and that is only reliable for values cached in the range -128..127.

**Pattern:** Auxiliary stack that tracks the minimum at each point.

#### 2. Algorithm Walkthrough
- `push(val)`: `stack.push(val)`. If `minStack` is empty or `val <= minStack.peek()`, `minStack.push(val)`.
- `pop()`: if `stack.peek().equals(minStack.peek())`, `minStack.pop()`. Then `stack.pop()`.
- `top()`: `stack.peek()`.
- `getMin()`: `minStack.peek()`.

**Dry run:** `push(-2), push(0), push(-3), getMin(), pop(), top(), getMin()`

| Operation | stack (top first) | minStack (top first) | Returns |
|-----------|-------------------|----------------------|---------|
| push(-2) | [-2] | [-2] | |
| push(0) | [0, -2] | [-2] (0 > -2) | |
| push(-3) | [-3, 0, -2] | [-3, -2] | |
| getMin() | | | **-3** |
| pop() | [0, -2] | [-2] (popped -3) | |
| top() | | | **0** |
| getMin() | | | **-2** |

#### 3. Complexity Analysis
- **Time Complexity:** O(1) for every operation. Each one does a constant number of deque push, pop or peek calls.
- **Space Complexity:** O(n). The main stack holds n elements, and `minStack` holds up to n in the worst case (a non-increasing push sequence).
- **Alternative:** push `(val, currentMin)` pairs onto one stack. This also uses O(n) space and is simpler, but it always stores 2 values per element.

<a id="problem-23"></a>

## 23. Evaluate Reverse Polish Notation

**LeetCode:** [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/)

[Back to Index](#index)

### Problem Description
Evaluate the value of an arithmetic expression in Reverse Polish Notation given an array of string tokens representing valid operators (`+`, `-`, `*`, `/`) and integers.

#### Example 1:
```text
Input: tokens = tokens
Output: 9
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public int evalRPN(String[] tokens) {
        Deque<Integer> stack = new ArrayDeque<>();
        for (String token : tokens) {
            switch (token) {
                case "+":
                    stack.push(stack.pop() + stack.pop());
                    break;
                case "-": {
                    int b = stack.pop();
                    int a = stack.pop();
                    stack.push(a - b);
                    break;
                }
                case "*":
                    stack.push(stack.pop() * stack.pop());
                    break;
                case "/": {
                    int b = stack.pop();
                    int a = stack.pop();
                    stack.push(a / b);
                    break;
                }
                default:
                    stack.push(Integer.parseInt(token));
                    break;
            }
        }
        return stack.pop();
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        String[] tokens = {"2", "1", "+", "3", "*"};
        System.out.println(s.evalRPN(tokens)); // Expected: 9
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
In **Reverse Polish Notation** (postfix), every operator comes *after* its operands, so no parentheses or precedence rules are needed. When an operator appears, its two operands are always the **two most recent values** that have not been used yet. That is exactly the top two elements of a stack.

**Pattern:** Stack-based expression evaluation.

**Order matters for `-` and `/`:** the first pop is the **right** operand `b`, and the second pop is the **left** operand `a`. The result is `a - b` or `a / b`. `+` and `*` are commutative, so the code pops inline for those.

Java's integer `/` **truncates toward zero** (`-7 / 2 = -3`), which is the behaviour the problem asks for.

#### 2. Algorithm Walkthrough
1. Create an empty `Deque<Integer> stack`.
2. For each `token`:
   - `"+"`: push `pop() + pop()`.
   - `"-"`: `b = pop()`, `a = pop()`, push `a - b`.
   - `"*"`: push `pop() * pop()`.
   - `"/"`: `b = pop()`, `a = pop()`, push `a / b`.
   - Anything else is a number: push `Integer.parseInt(token)`. This handles negatives like `"-11"`, because the `switch` only matches the exact string `"-"`.
3. Return `stack.pop()`, the single remaining value.

**Dry run:** `tokens = ["2", "1", "+", "3", "*"]`, which means `(2 + 1) * 3`

| Token | Action | Stack (bottom → top) |
|-------|--------|----------------------|
| 2 | push | [2] |
| 1 | push | [2, 1] |
| + | 1 + 2 = 3 | [3] |
| 3 | push | [3, 3] |
| * | 3 × 3 = 9 | [9] |

Result: **9**

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each token is handled once with O(1) stack work.
- **Space Complexity:** O(n). The stack can hold up to about n/2 operands, for example when all numbers come before the operators.

<a id="problem-24"></a>

## 24. Generate Parentheses

**LeetCode:** [22. Generate Parentheses](https://leetcode.com/problems/generate-parentheses/)

[Back to Index](#index)

### Problem Description
Given `n` pairs of parentheses, write a function to generate all combinations of well-formed parentheses.

#### Example 1:
```text
Input: n = 3
Output: [((())), (()()), (())(), ()(()), ()()()]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> result = new ArrayList<>();
        backtrack(result, new StringBuilder(), 0, 0, n);
        return result;
    }

    private void backtrack(List<String> result, StringBuilder current, int open, int close, int max) {
        if (current.length() == max * 2) {
            result.add(current.toString());
            return;
        }
        if (open < max) {
            current.append('(');
            backtrack(result, current, open + 1, close, max);
            current.deleteCharAt(current.length() - 1);
        }
        if (close < open) {
            current.append(')');
            backtrack(result, current, open, close + 1, max);
            current.deleteCharAt(current.length() - 1);
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.generateParenthesis(3)); // Expected: [((())), (()()), (())(), ()(()), ()()()]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force:** generate all 2^(2n) strings of `(` and `)` and keep only the valid ones. Most of that work is wasted.

**Key insight (backtracking with pruning):** build the string one character at a time, and only make choices that can still lead to a valid result:
- Add `'('` if `open < n`, because openers are still available.
- Add `')'` only if `close < open`, because there must be an unmatched opener to close.

These two rules guarantee that every completed string of length `2n` is valid. No validity check is needed at the end.

**Pattern:** Backtracking with constraint-based pruning.

#### 2. Algorithm Walkthrough
1. Call `backtrack(result, new StringBuilder(), open = 0, close = 0, max = n)`.
2. In `backtrack`:
   - **Base case:** if `current.length() == 2n`, add `current.toString()` to `result` and return.
   - **Choice 1:** if `open < max`, append `'('`, recurse with `open + 1`, then **undo** with `deleteCharAt`.
   - **Choice 2:** if `close < open`, append `')'`, recurse with `close + 1`, then undo.
3. Return `result`.

The same `StringBuilder` is shared by all calls and restored after each one. This avoids creating a new string at every node.

**Dry run:** decision tree for `n = 2`
```text
""  (open=0, close=0)
└── "("  (1,0)
    ├── "(("  (2,0): no more '(' allowed
    │   └── "(()"  (2,1)
    │       └── "(())"  (2,2), length 4: record
    └── "()"  (1,1): ')' not allowed (close == open)
        └── "()("  (2,1)
            └── "()()"  (2,2), length 4: record
```

Result for `n = 2`: `["(())", "()()"]`. For `n = 3` there are 5 results: `((())), (()()), (())(), ()(()), ()()()`.

#### 3. Complexity Analysis
- **Time Complexity:** O(4ⁿ / √n). The number of valid strings is the n-th **Catalan number** Cₙ = (2n)! / ((n+1)! · n!), which grows like 4ⁿ / (n^(3/2)·√π). Building each string costs O(n), which gives O(n · Cₙ) = O(4ⁿ / √n).
- **Space Complexity:** O(n) extra. The recursion depth and the `StringBuilder` length are both at most 2n. The output itself needs O(n · Cₙ) space.

<a id="problem-25"></a>

## 25. Daily Temperatures

**LeetCode:** [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/)

[Back to Index](#index)

### Problem Description
Given an array of integers `temperatures` representing daily temperatures, return an array `answer` such that `answer[i]` is the number of days you have to wait after the `i`th day to get a warmer temperature. If there is no future day for which this is possible, keep `answer[i] == 0`.

#### Example 1:
```text
Input: temperatures = temps
Output: [1, 1, 4, 2, 1, 1, 0, 0]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.ArrayDeque;
import java.util.Arrays;
import java.util.Deque;

class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        int[] answer = new int[n];
        Deque<Integer> stack = new ArrayDeque<>();

        for (int i = 0; i < n; i++) {
            while (!stack.isEmpty() && temperatures[i] > temperatures[stack.peek()]) {
                int prevIndex = stack.pop();
                answer[prevIndex] = i - prevIndex;
            }
            stack.push(i);
        }
        return answer;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] temps = {73, 74, 75, 71, 69, 72, 76, 73};
        System.out.println(Arrays.toString(s.dailyTemperatures(temps))); // Expected: [1, 1, 4, 2, 1, 1, 0, 0]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
For each day, the task is to find how many days until a **strictly warmer** temperature. In other words, find the **next greater element** to the right.

**Brute force:** for each day, scan forward until a warmer day appears. That is O(n²) in the worst case, for example with falling temperatures.

**Key insight (monotonic stack):** scan left to right and keep a stack of **indices of days still waiting** for a warmer day. Their temperatures are **non-increasing** from bottom to top. When today's temperature is higher than the day on top of the stack, today is that day's answer. Pop it, record `i - prevIndex`, and repeat. Each day is pushed once and popped at most once.

**Pattern:** Monotonic decreasing stack (next greater element).

#### 2. Algorithm Walkthrough
1. `answer = new int[n]`, all zeros by default. Days with no warmer day keep 0.
2. For each `i`:
   - While the stack is not empty and `temperatures[i] > temperatures[stack.peek()]`, pop `prevIndex` and set `answer[prevIndex] = i - prevIndex`.
   - Push `i`.
3. Return `answer`. Indices left on the stack never found a warmer day.

**Dry run:** `temperatures = [73, 74, 75, 71, 69, 72, 76, 73]`

| i | Temp | Popped (answer set) | Stack after (indices) |
|---|------|---------------------|-----------------------|
| 0 | 73 | - | [0] |
| 1 | 74 | 0 → 1 | [1] |
| 2 | 75 | 1 → 1 | [2] |
| 3 | 71 | - | [2, 3] |
| 4 | 69 | - | [2, 3, 4] |
| 5 | 72 | 4 → 1, 3 → 2 | [2, 5] |
| 6 | 76 | 5 → 1, 2 → 4 | [6] |
| 7 | 73 | - | [6, 7] |

Result: `[1, 1, 4, 2, 1, 1, 0, 0]`

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Every index is pushed once and popped at most once, so the inner `while` runs at most n times over the whole scan.
- **Space Complexity:** O(n). In the worst case, with strictly falling temperatures, the stack holds all indices.

<a id="problem-26"></a>

## 26. Car Fleet

**LeetCode:** [853. Car Fleet](https://leetcode.com/problems/car-fleet/)

[Back to Index](#index)

### Problem Description
There are `n` cars at given `position` and `speed` traveling along a one-lane road toward a destination `target`. A car can never pass another car ahead of it. Return the number of car fleets that arrive at the destination.

#### Example 1:
```text
Input: target = target, position = position, speed = speed
Output: 3
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Arrays;

class Solution {
    public int carFleet(int target, int[] position, int[] speed) {
        int n = position.length;
        double[][] cars = new double[n][2];
        for (int i = 0; i < n; i++) {
            cars[i][0] = position[i];
            cars[i][1] = (double) (target - position[i]) / speed[i];
        }
        Arrays.sort(cars, (a, b) -> Double.compare(b[0], a[0]));

        int fleets = 0;
        double maxTime = 0.0;
        for (double[] car : cars) {
            if (car[1] > maxTime) {
                fleets++;
                maxTime = car[1];
            }
        }
        return fleets;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int target = 12;
        int[] position = {10, 8, 0, 5, 3};
        int[] speed = {2, 4, 1, 1, 3};
        System.out.println(s.carFleet(target, position, speed)); // Expected: 3
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Cars cannot pass each other. A faster car that catches up with a slower car ahead of it joins that car as one **fleet** and moves at the slower speed.

**Key insight:** sort the cars by starting position, **closest to the target first**, and compute each car's **arrival time if it drove alone**: `(target - position) / speed`.
- Process cars from front to back.
- If a car behind would arrive **no later** than the fleet in front of it, it must catch up before (or at) the target. It merges and adds no new fleet.
- If it would arrive **later**, it can never catch up. It starts a **new fleet**, and its arrival time becomes the new limit for the cars behind it.

Only the slowest arrival time seen so far (`maxTime`) matters, because every car ahead is already part of a fleet that arrives at or before that time.

**Pattern:** Sort + monotonic scan. This is a stack-style idea where only the stack top matters.

#### 2. Algorithm Walkthrough
1. Build `cars[i] = {position[i], (target - position[i]) / speed[i]}`, using `double` to avoid integer division.
2. Sort by position **in descending order**.
3. Set `fleets = 0` and `maxTime = 0`.
4. For each car in that order: if `time > maxTime`, it is a new fleet, so `fleets++` and `maxTime = time`. Otherwise it merges.
5. Return `fleets`.

**Dry run:** `target = 12`, `position = [10, 8, 0, 5, 3]`, `speed = [2, 4, 1, 1, 3]`

| Position | Time = (12 - pos) / speed | > maxTime? | fleets | maxTime |
|----------|---------------------------|------------|--------|---------|
| 10 | 1.0 | yes | 1 | 1.0 |
| 8 | 1.0 | no (catches up exactly at the target) | 1 | 1.0 |
| 5 | 7.0 | yes | 2 | 7.0 |
| 3 | 3.0 | no (catches the car at 5) | 2 | 7.0 |
| 0 | 12.0 | yes | 3 | 12.0 |

Result: **3**

#### 3. Complexity Analysis
- **Time Complexity:** O(n log n). Sorting dominates, and the scan is O(n).
- **Space Complexity:** O(n) for the `cars` array. The sort also uses O(log n) stack space.

<a id="problem-27"></a>

## 27. Largest Rectangle in Histogram

**LeetCode:** [84. Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/)

[Back to Index](#index)

### Problem Description
Given an array of integers `heights` representing the histogram's bar height where the width of each bar is `1`, return the area of the largest rectangle in the histogram.

#### Example 1:
```text
Input: heights = heights
Output: 10
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public int largestRectangleArea(int[] heights) {
        int n = heights.length;
        Deque<Integer> stack = new ArrayDeque<>();
        int maxArea = 0;

        for (int i = 0; i <= n; i++) {
            int currentHeight = (i == n) ? 0 : heights[i];
            while (!stack.isEmpty() && currentHeight < heights[stack.peek()]) {
                int height = heights[stack.pop()];
                int width = stack.isEmpty() ? i : i - stack.peek() - 1;
                maxArea = Math.max(maxArea, height * width);
            }
            stack.push(i);
        }
        return maxArea;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] heights = {2, 1, 5, 6, 2, 3};
        System.out.println(s.largestRectangleArea(heights)); // Expected: 10
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The largest rectangle that uses bar `i` as its **shortest bar** extends left and right until it hits a bar **shorter** than `heights[i]`. So the area is `heights[i] × (rightBoundary - leftBoundary - 1)`.

**Brute force:** for every bar, expand outward to find both boundaries. That is O(n²).

**Key insight (monotonic increasing stack):** keep indices on a stack with **increasing heights**.
- When a shorter bar `i` arrives, it is the **right boundary** for every taller bar on the stack.
- After a bar is popped, the bar **under it on the stack** is its **left boundary** (the nearest shorter bar to the left).
- So each popped bar gets its full width at the moment it is popped.

A **sentinel height 0** at `i == n` flushes every remaining bar at the end.

**Pattern:** Monotonic increasing stack (previous/next smaller element).

#### 2. Algorithm Walkthrough
1. For `i = 0..n` (inclusive), let `currentHeight = (i == n) ? 0 : heights[i]`.
2. While the stack is not empty and `currentHeight < heights[stack.peek()]`:
   - Pop index `top`, and set `height = heights[top]`.
   - `width = stack.isEmpty() ? i : i - stack.peek() - 1`. An empty stack means no shorter bar exists to the left, so the rectangle reaches index 0.
   - `maxArea = max(maxArea, height × width)`.
3. Push `i`.
4. Return `maxArea`.

**Dry run:** `heights = [2, 1, 5, 6, 2, 3]`

| i | h | Pops (height × width = area) | Stack after | maxArea |
|---|---|------------------------------|-------------|---------|
| 0 | 2 | - | [0] | 0 |
| 1 | 1 | idx0: 2 × 1 = 2 | [1] | 2 |
| 2 | 5 | - | [1, 2] | 2 |
| 3 | 6 | - | [1, 2, 3] | 2 |
| 4 | 2 | idx3: 6 × (4-2-1) = 6; idx2: 5 × (4-1-1) = **10** | [1, 4] | 10 |
| 5 | 3 | - | [1, 4, 5] | 10 |
| 6 | 0 (sentinel) | idx5: 3 × 1 = 3; idx4: 2 × (6-1-1) = 8; idx1: 1 × 6 = 6 | [6] | 10 |

Result: **10** (bars 5 and 6, width 2, height 5)

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each index is pushed once and popped at most once.
- **Space Complexity:** O(n). With increasing heights the stack can hold every index.

<a id="cat-binary-search"></a>

# Binary Search

<a id="problem-28"></a>

## 28. Binary Search

**LeetCode:** [704. Binary Search](https://leetcode.com/problems/binary-search/)

[Back to Index](#index)

### Problem Description
Given an array of integers `nums` which is sorted in ascending order, and an integer `target`, write a function to search `target` in `nums`. If `target` exists, return its index; otherwise, return `-1`.

#### Example 1:
```text
Input: nums = [-1, 0, 3, 5, 9, 12], target = 9
Output: 4
```

#### Example 2:
```text
Input: nums = [-1, 0, 3, 5, 9, 12], target = 2
Output: -1
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `-10^9 <= target <= 10^9`

### Solution
```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0, right = nums.length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                return mid;
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] nums = {-1, 0, 3, 5, 9, 12};
        System.out.println(s.search(nums, 9)); // Expected: 4
        System.out.println(s.search(nums, 2)); // Expected: -1
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A linear scan is O(n). Because the array is **sorted**, a single comparison with the middle element shows which half the target must be in. The other half can be **thrown away**. Halving the search space each step gives O(log n).

**Two details that matter:**
- **Inclusive bounds:** `left <= right` means the search range is `[left, right]`, both ends included. That is why the updates are `mid + 1` and `mid - 1`. `mid` has already been checked.
- **Overflow-safe midpoint:** `left + (right - left) / 2` avoids the `int` overflow that `(left + right) / 2` can cause for large indices.

**Pattern:** Classic binary search.

#### 2. Algorithm Walkthrough
1. Set `left = 0` and `right = n - 1`.
2. While `left <= right`:
   - `mid = left + (right - left) / 2`.
   - If `nums[mid] == target`, return `mid`.
   - If `nums[mid] < target`, the target is to the right, so `left = mid + 1`.
   - Otherwise the target is to the left, so `right = mid - 1`.
3. Return `-1`. The range became empty without finding the target.

**Dry run:** `nums = [-1, 0, 3, 5, 9, 12]`, `target = 9`

| left | right | mid | nums[mid] | Action |
|------|-------|-----|-----------|--------|
| 0 | 5 | 2 | 3 | 3 < 9, so left = 3 |
| 3 | 5 | 4 | **9** | found, return 4 |

With `target = 2`, the range shrinks to empty (`left = 2`, `right = 1`), so the result is `-1`.

#### 3. Complexity Analysis
- **Time Complexity:** O(log n). The range halves every iteration, so there are at most ⌊log₂ n⌋ + 1 iterations.
- **Space Complexity:** O(1). This version is iterative and uses no recursion stack.

<a id="problem-29"></a>

## 29. Search a 2D Matrix

**LeetCode:** [74. Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/)

[Back to Index](#index)

### Problem Description
You are given an `m x n` integer matrix `matrix` with each row sorted in non-decreasing order and the first integer of each row greater than the last integer of the previous row. Given an integer `target`, return `true` if `target` is in `matrix` or `false` otherwise in `O(log(m * n))` time.

#### Example 1:
```text
Input: matrix = matrix, target = 3
Output: true
```

#### Example 2:
```text
Input: matrix = matrix, target = 13
Output: false
```

#### Constraints:
- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 200`

### Solution
```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        int m = matrix.length;
        int n = matrix[0].length;
        int left = 0, right = m * n - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;
            int r = mid / n;
            int c = mid % n;
            if (matrix[r][c] == target) {
                return true;
            } else if (matrix[r][c] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return false;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] matrix = {
            {1, 3, 5, 7},
            {10, 11, 16, 20},
            {23, 30, 34, 60}
        };
        System.out.println(s.searchMatrix(matrix, 3));  // Expected: true
        System.out.println(s.searchMatrix(matrix, 13)); // Expected: false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Each row is sorted, and the first element of every row is larger than the last element of the previous row. So reading the matrix **row by row** gives **one sorted list** of length `m × n`.

**Key insight:** run a normal binary search on a *virtual* 1-D index `0 .. m·n-1`, without copying the matrix. Convert each index back to matrix coordinates:
- `row = mid / n`
- `col = mid % n`

**Alternative:** binary search once to find the right row, then again inside that row. The complexity is the same.

**Pattern:** Binary search on a flattened index space.

#### 2. Algorithm Walkthrough
1. Set `left = 0` and `right = m·n - 1`.
2. While `left <= right`:
   - `mid = left + (right - left) / 2`, `r = mid / n`, `c = mid % n`.
   - If `matrix[r][c] == target`, return `true`.
   - If it is less than the target, `left = mid + 1`. Otherwise `right = mid - 1`.
3. Return `false`.

**Dry run:** `matrix = [[1, 3, 5, 7], [10, 11, 16, 20], [23, 30, 34, 60]]`, `target = 3` (m = 3, n = 4)

| left | right | mid | (r, c) | Value | Action |
|------|-------|-----|--------|-------|--------|
| 0 | 11 | 5 | (1, 1) | 11 | > 3, so right = 4 |
| 0 | 4 | 2 | (0, 2) | 5 | > 3, so right = 1 |
| 0 | 1 | 0 | (0, 0) | 1 | < 3, so left = 1 |
| 1 | 1 | 1 | (0, 1) | **3** | return `true` |

#### 3. Complexity Analysis
- **Time Complexity:** O(log(m · n)) = O(log m + log n).
- **Space Complexity:** O(1). No flattened copy is made.

<a id="problem-30"></a>

## 30. Koko Eating Bananas

**LeetCode:** [875. Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/)

[Back to Index](#index)

### Problem Description
Koko loves to eat bananas. There are `n` piles of bananas, the `i`-th pile has `piles[i]` bananas. Guards will return in `h` hours. Return the minimum integer `k` such that she can eat all the bananas within `h` hours.

#### Example 1:
```text
Input: piles = piles1, h = 8
Output: 4
```

#### Example 2:
```text
Input: piles = piles2, h = 5
Output: 30
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int minEatingSpeed(int[] piles, int h) {
        int left = 1;
        int right = 0;
        for (int pile : piles) {
            right = Math.max(right, pile);
        }

        int result = right;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            long hoursNeeded = 0;
            for (int pile : piles) {
                hoursNeeded += (pile + mid - 1L) / mid;
            }

            if (hoursNeeded <= h) {
                result = mid;
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        }
        return result;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] piles1 = {3, 6, 7, 11};
        System.out.println(s.minEatingSpeed(piles1, 8)); // Expected: 4
        int[] piles2 = {30, 11, 23, 4, 20};
        System.out.println(s.minEatingSpeed(piles2, 5)); // Expected: 30
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Koko needs the **minimum eating speed `k`** that finishes all piles within `h` hours. At speed `k`, a pile of size `p` takes `ceil(p / k)` hours. She cannot move to another pile within the same hour.

**Key insight (binary search on the answer):** the feasibility check `hours(k) ≤ h` is **monotonic** in `k`. If speed `k` works, every faster speed also works. The possible speeds look like this:
```text
k:      1  2  3 | 4  5  6 ... max(piles)
works?  F  F  F | T  T  T ...  T
```
So binary search can find the **first `T`**.
- **Lower bound:** 1 (she must eat at least one banana per hour).
- **Upper bound:** `max(piles)`. Any faster speed still takes 1 hour per pile, so it cannot help.

**Pattern:** Binary search on the answer space (minimize k such that feasible(k)).

#### 2. Algorithm Walkthrough
1. Set `left = 1`, `right = max(piles)`, and `result = right` (always feasible).
2. While `left <= right`:
   - `mid = left + (right - left) / 2`.
   - `hoursNeeded = Σ ceil(pile / mid)`, computed with integers as `(pile + mid - 1) / mid`. The `long` stops the sum from overflowing.
   - If `hoursNeeded <= h`, `mid` works. Record `result = mid` and try slower speeds with `right = mid - 1`.
   - Otherwise it is too slow, so `left = mid + 1`.
3. Return `result`.

**Dry run:** `piles = [3, 6, 7, 11]`, `h = 8`

| left | right | mid | Hours per pile | Total | Feasible? | Action |
|------|-------|-----|----------------|-------|-----------|--------|
| 1 | 11 | 6 | 1+1+2+2 | 6 | yes | result = 6, right = 5 |
| 1 | 5 | 3 | 1+2+3+4 | 10 | no | left = 4 |
| 4 | 5 | 4 | 1+2+2+3 | 8 | yes | result = 4, right = 3 |

`left > right`, so the loop ends. Result: **4**

#### 3. Complexity Analysis
- **Time Complexity:** O(n · log M), where M = `max(piles)`. There are log M binary-search steps, and each one sums over n piles.
- **Space Complexity:** O(1).

<a id="problem-31"></a>

## 31. Find Minimum in Rotated Sorted Array

**LeetCode:** [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)

[Back to Index](#index)

### Problem Description
Suppose an array of length `n` sorted in ascending order is rotated between `1` and `n` times. Given the sorted rotated array `nums` of unique elements, return the minimum element of this array.

#### Example 1:
```text
Input: nums = [3, 4, 5, 1, 2]
Output: 1
```

#### Example 2:
```text
Input: nums = [4, 5, 6, 7, 0, 1, 2]
Output: 0
```

#### Example 3:
```text
Input: nums = [11, 13, 15, 17]
Output: 11
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
class Solution {
    public int findMin(int[] nums) {
        int left = 0, right = nums.length - 1;

        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] > nums[right]) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }
        return nums[left];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] nums1 = {3, 4, 5, 1, 2};
        System.out.println(s.findMin(nums1)); // Expected: 1
        int[] nums2 = {4, 5, 6, 7, 0, 1, 2};
        System.out.println(s.findMin(nums2)); // Expected: 0
        int[] nums3 = {11, 13, 15, 17};
        System.out.println(s.findMin(nums3)); // Expected: 11
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A sorted array rotated at some pivot is made of **two sorted runs**, and every value in the second run is smaller than every value in the first. For example, `[3, 4, 5 | 1, 2]`. The minimum is the **first element of the second run**.

**Key insight:** compare `nums[mid]` with `nums[right]`:
- If `nums[mid] > nums[right]`, `mid` is in the **first (larger) run**, so the drop is somewhere to the right. Set `left = mid + 1`.
- Otherwise, `mid` is in the **second run** (or the array is not rotated). The minimum is at `mid` or to its left. Set `right = mid`, keeping `mid`, because it may be the answer.

Comparing with `right` rather than `left` avoids a special case for an array that is not rotated.

**Pattern:** Binary search on a rotated array, converging until `left == right`.

#### 2. Algorithm Walkthrough
1. Set `left = 0` and `right = n - 1`.
2. While `left < right` (stop when one candidate remains):
   - `mid = left + (right - left) / 2`.
   - If `nums[mid] > nums[right]`, `left = mid + 1`. Otherwise `right = mid`.
3. Return `nums[left]`.

**Dry run:** `nums = [3, 4, 5, 1, 2]`

| left | right | mid | nums[mid] vs nums[right] | Action |
|------|-------|-----|--------------------------|--------|
| 0 | 4 | 2 | 5 > 2 | left = 3 |
| 3 | 4 | 3 | 1 ≤ 2 | right = 3 |

`left == right == 3`, so the result is **1**. For `[11, 13, 15, 17]` (not rotated), every comparison moves `right` left, and the result is 11.

#### 3. Complexity Analysis
- **Time Complexity:** O(log n). The range halves each step. This relies on the problem guaranteeing unique values. With duplicates, the worst case becomes O(n).
- **Space Complexity:** O(1).

<a id="problem-32"></a>

## 32. Search in Rotated Sorted Array

**LeetCode:** [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)

[Back to Index](#index)

### Problem Description
Given the array `nums` after the possible rotation and an integer `target`, return the index of `target` if it is in `nums`, or `-1` if it is not in `nums`. You must write an algorithm with `O(log n)` runtime complexity.

#### Example 1:
```text
Input: nums = [4, 5, 6, 7, 0, 1, 2], target = 0
Output: 4
```

#### Example 2:
```text
Input: nums = [4, 5, 6, 7, 0, 1, 2], target = 3
Output: -1
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `-10^9 <= target <= 10^9`

### Solution
```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0, right = nums.length - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                return mid;
            }

            // Check if the left half is sorted
            if (nums[left] <= nums[mid]) {
                if (nums[left] <= target && target < nums[mid]) {
                    right = mid - 1;
                } else {
                    left = mid + 1;
                }
            } else { // Right half is sorted
                if (nums[mid] < target && target <= nums[right]) {
                    left = mid + 1;
                } else {
                    right = mid - 1;
                }
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] nums = {4, 5, 6, 7, 0, 1, 2};
        System.out.println(s.search(nums, 0)); // Expected: 4
        System.out.println(s.search(nums, 3)); // Expected: -1
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
After rotation, the array is no longer fully sorted. But whatever `mid` is, **at least one half, `[left..mid]` or `[mid..right]`, is still sorted**. Inside a sorted half, a simple range check shows whether the target is there.

**Key insight:**
1. Find which half is sorted. If `nums[left] <= nums[mid]`, the left half is sorted. Otherwise the right half is.
2. If the target is inside the sorted half's value range, search that half. Otherwise, search the other half.

Each step still throws away half the range, so the search stays O(log n).

**Pattern:** Modified binary search (pick the sorted half).

#### 2. Algorithm Walkthrough
1. Set `left = 0` and `right = n - 1`.
2. While `left <= right`:
   - `mid = left + (right - left) / 2`. If `nums[mid] == target`, return `mid`.
   - **Left half sorted** (`nums[left] <= nums[mid]`):
     - If `nums[left] <= target < nums[mid]`, `right = mid - 1`. Otherwise `left = mid + 1`.
   - **Right half sorted:**
     - If `nums[mid] < target <= nums[right]`, `left = mid + 1`. Otherwise `right = mid - 1`.
3. Return `-1`.

The `<=` in `nums[left] <= nums[mid]` matters when `left == mid`. A one-element left half counts as sorted.

**Dry run:** `nums = [4, 5, 6, 7, 0, 1, 2]`, `target = 0`

| left | right | mid (val) | Sorted half | Target in it? | Action |
|------|-------|-----------|-------------|---------------|--------|
| 0 | 6 | 3 (7) | left [4..7] | no | left = 4 |
| 4 | 6 | 5 (1) | left [0..1] | 0 ≤ 0 < 1, yes | right = 4 |
| 4 | 4 | 4 (**0**) | - | - | return 4 |

#### 3. Complexity Analysis
- **Time Complexity:** O(log n). The range halves each iteration. This assumes distinct values, as the problem guarantees.
- **Space Complexity:** O(1).

<a id="problem-33"></a>

## 33. Time Based Key-Value Store

**LeetCode:** [981. Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/)

[Back to Index](#index)

### Problem Description
Design a time-based key-value data structure that can store multiple values for the same key at different timestamps and retrieve the key's value at a certain timestamp.

#### Example 1:
```text
Input: ["TimeMap", "set", "get", "get", "set", "get", "get", "get"]
       [[], ["foo", "bar", 1], ["foo", 1], ["foo", 3], ["foo", "bar2", 4], ["foo", 4], ["foo", 5], ["foo", 0]]
Output: [null, null, "bar", "bar", null, "bar2", "bar2", ""]
Explanation: get("foo", 3) returns the value with the latest timestamp <= 3, which is "bar". get("foo", 0) returns "" because no timestamp is <= 0.
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

class Solution {
    static class TimeMap {
        static class Node {
            String value;
            int timestamp;
            Node(String value, int timestamp) {
                this.value = value;
                this.timestamp = timestamp;
            }
        }

        private Map<String, List<Node>> map;

        public TimeMap() {
            map = new HashMap<>();
        }

        public void set(String key, String value, int timestamp) {
            map.computeIfAbsent(key, k -> new ArrayList<>()).add(new Node(value, timestamp));
        }

        public String get(String key, int timestamp) {
            if (!map.containsKey(key)) {
                return "";
            }
            List<Node> list = map.get(key);
            int left = 0, right = list.size() - 1;
            String result = "";

            while (left <= right) {
                int mid = left + (right - left) / 2;
                if (list.get(mid).timestamp <= timestamp) {
                    result = list.get(mid).value;
                    left = mid + 1;
                } else {
                    right = mid - 1;
                }
            }
            return result;
        }
    }

    public static void main(String[] args) {
        TimeMap timeMap = new TimeMap();
        timeMap.set("foo", "bar", 1);
        System.out.println(timeMap.get("foo", 1)); // Expected: bar
        System.out.println(timeMap.get("foo", 3)); // Expected: bar
        timeMap.set("foo", "bar2", 4);
        System.out.println(timeMap.get("foo", 4)); // Expected: bar2
        System.out.println(timeMap.get("foo", 5)); // Expected: bar2
        System.out.println(timeMap.get("foo", 0)); // Expected: ""
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
`get(key, timestamp)` must return the value set at the **largest timestamp ≤ the given timestamp**. That is a **floor** lookup.

**Key insight:** the problem guarantees that `set` is called with **strictly increasing timestamps**. So each key's list of `(timestamp, value)` entries is **already sorted** just by appending. No sorting or TreeMap is needed, and `get` can binary search for the rightmost entry with `timestamp ≤ target`.

**Pattern:** Hash Map + binary search for the floor ("last true") on a sorted list.

#### 2. Algorithm Walkthrough
**`set(key, value, timestamp)`:** append `Node(value, timestamp)` to `map[key]`, creating the list if needed.

**`get(key, timestamp)`:**
1. If the key is missing, return `""`.
2. Binary search `list` with `left = 0`, `right = size - 1`, `result = ""`:
   - If `list[mid].timestamp <= timestamp`, `mid` is a candidate. Record its value and look further **right** for a later valid one (`left = mid + 1`).
   - Otherwise it is too new, so `right = mid - 1`.
3. Return `result`. It stays `""` if every stored timestamp is newer than the query.

**Dry run:**

| Call | List for "foo" | Search | Returns |
|------|----------------|--------|---------|
| set("foo", "bar", 1) | [(1, bar)] | | |
| get("foo", 1) | | mid=0: 1 ≤ 1, record bar | **"bar"** |
| get("foo", 3) | | mid=0: 1 ≤ 3, record bar | **"bar"** |
| set("foo", "bar2", 4) | [(1, bar), (4, bar2)] | | |
| get("foo", 4) | | mid=0: 1 ≤ 4, record bar, left=1; mid=1: 4 ≤ 4, record bar2 | **"bar2"** |
| get("foo", 0) | | mid=0: 1 > 0, right=-1 | **""** |

#### 3. Complexity Analysis
- **Time Complexity:**
  - `set`: O(1) amortized (hash lookup + `ArrayList.add`).
  - `get`: O(log k), where k is the number of entries for that key.
- **Space Complexity:** O(N), where N is the total number of `set` calls. Each call stores one node.

<a id="problem-34"></a>

## 34. Median of Two Sorted Arrays

**LeetCode:** [4. Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/)

[Back to Index](#index)

### Problem Description
Given two sorted arrays `nums1` and `nums2` of size `m` and `n` respectively, return the median of the two sorted arrays in `O(log(m + n))` runtime complexity.

#### Example 1:
```text
Input: nums1 = nums1, nums2 = nums2
Output: 2.0
```

#### Example 2:
```text
Input: nums1 = nums3, nums2 = nums4
Output: 2.5
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        if (nums1.length > nums2.length) {
            return findMedianSortedArrays(nums2, nums1);
        }

        int m = nums1.length, n = nums2.length;
        int left = 0, right = m;
        int halfLen = (m + n + 1) / 2;

        while (left <= right) {
            int i = left + (right - left) / 2;
            int j = halfLen - i;

            int nums1LeftMax = (i == 0) ? Integer.MIN_VALUE : nums1[i - 1];
            int nums1RightMin = (i == m) ? Integer.MAX_VALUE : nums1[i];
            int nums2LeftMax = (j == 0) ? Integer.MIN_VALUE : nums2[j - 1];
            int nums2RightMin = (j == n) ? Integer.MAX_VALUE : nums2[j];

            if (nums1LeftMax <= nums2RightMin && nums2LeftMax <= nums1RightMin) {
                if ((m + n) % 2 == 1) {
                    return Math.max(nums1LeftMax, nums2LeftMax);
                } else {
                    return (Math.max(nums1LeftMax, nums2LeftMax) + Math.min(nums1RightMin, nums2RightMin)) / 2.0;
                }
            } else if (nums1LeftMax > nums2RightMin) {
                right = i - 1;
            } else {
                left = i + 1;
            }
        }
        return 0.0;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] nums1 = {1, 3};
        int[] nums2 = {2};
        System.out.println(s.findMedianSortedArrays(nums1, nums2)); // Expected: 2.0

        int[] nums3 = {1, 2};
        int[] nums4 = {3, 4};
        System.out.println(s.findMedianSortedArrays(nums3, nums4)); // Expected: 2.5
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force:** merge the two arrays (O(m + n)) and pick the middle element. The problem asks for **O(log(m + n))**.

**Key insight (binary search on a partition):** the median splits the combined sorted array into a **left half** and a **right half** of equal size (the left half has one extra element when the total is odd). Choose `i` elements from `nums1` and `j = half - i` elements from `nums2` for the left half. The split is correct when **every left element ≤ every right element**:
- `nums1[i-1] ≤ nums2[j]` **and** `nums2[j-1] ≤ nums1[i]`

The cross-comparisons are enough because each array is already sorted on its own.

Binary search on `i` over `[0, m]`:
- If `nums1[i-1] > nums2[j]`, too many elements came from `nums1`, so decrease `i`.
- Otherwise `nums2[j-1] > nums1[i]`, so increase `i`.

Searching over the **shorter** array keeps `j` in range and makes the cost O(log min(m, n)).

**Sentinels:** use `Integer.MIN_VALUE` when a side's left part is empty, and `MAX_VALUE` when its right part is empty. This removes the boundary special cases.

**Pattern:** Binary search on a partition index.

#### 2. Algorithm Walkthrough
1. If `nums1` is longer, swap the arguments so that `m ≤ n`.
2. `halfLen = (m + n + 1) / 2`. The `+1` puts the extra element in the left half when the total is odd.
3. Binary search `i` in `[0, m]`, with `j = halfLen - i`:
   - Compute `nums1LeftMax`, `nums1RightMin`, `nums2LeftMax` and `nums2RightMin`, using sentinels at the edges.
   - If the partition is valid:
     - Odd total: return `max(nums1LeftMax, nums2LeftMax)`.
     - Even total: return `(max(leftMaxes) + min(rightMins)) / 2.0`.
   - Else if `nums1LeftMax > nums2RightMin`, `right = i - 1`.
   - Else `left = i + 1`.

**Dry run:** `nums1 = [1, 3]`, `nums2 = [2]`. After the swap, `nums1 = [2]` (m = 1) and `nums2 = [1, 3]` (n = 2), so `halfLen = 2`.

| i | j | L1 | R1 | L2 | R2 | Valid? | Action |
|---|---|----|----|----|----|--------|--------|
| 0 | 2 | -∞ | 2 | 3 | +∞ | L2=3 > R1=2, no | left = 1 |
| 1 | 1 | 2 | +∞ | 1 | 3 | 2 ≤ 3 and 1 ≤ +∞, **yes** | odd total, so max(2, 1) = **2.0** |

For `[1, 2]` and `[3, 4]`, the valid split is left {1, 2} and right {3, 4}, so the median is (2 + 3) / 2 = **2.5**.

#### 3. Complexity Analysis
- **Time Complexity:** O(log min(m, n)). The binary search runs only over the shorter array.
- **Space Complexity:** O(1). The swap is done by recursing once with the arguments reversed, which adds only a constant amount of stack.

<a id="cat-linked-list"></a>

# Linked List

<a id="problem-35"></a>

## 35. Reverse Linked List

**LeetCode:** [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)

[Back to Index](#index)

### Problem Description
Given the `head` of a singly linked list, reverse the list, and return the reversed list.

#### Example 1:
```text
Input: head = [1, 2, 3, 4, 5]
Output: [5, 4, 3, 2, 1]
```

#### Example 2:
```text
Input: head = []
Output: []
```

#### Constraints:
- The number of nodes in the list is in the range `[0, 5000]`.
- `-5000 <= Node.val <= 5000`

### Solution
```java
class Solution {
    static class ListNode {
        int val;
        ListNode next;
        ListNode(int val) { this.val = val; }
        ListNode(int val, ListNode next) { this.val = val; this.next = next; }
    }

    public ListNode reverseList(ListNode head) {
        ListNode prev = null;
        ListNode curr = head;
        while (curr != null) {
            ListNode nextTemp = curr.next;
            curr.next = prev;
            prev = curr;
            curr = nextTemp;
        }
        return prev;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        ListNode head = new ListNode(1, new ListNode(2, new ListNode(3, new ListNode(4, new ListNode(5)))));
        ListNode rev = s.reverseList(head);
        while (rev != null) {
            System.out.print(rev.val + (rev.next != null ? "->" : ""));
            rev = rev.next;
        }
        System.out.println(); // Expected: 5->4->3->2->1
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Reversing a singly linked list means making every `next` pointer point **backwards**. The difficulty is that once `curr.next` is overwritten, the link to the rest of the list is lost.

**Key insight:** walk the list with three references:
- `prev`: the head of the **already-reversed** part (starts as `null`).
- `curr`: the node being processed.
- `nextTemp`: a saved link to the rest of the list, **before** `curr.next` is overwritten.

At each step, cut `curr` off the front of the remaining list and attach it to the front of the reversed list.

**Pattern:** In-place pointer reversal with iteration.

#### 2. Algorithm Walkthrough
1. Set `prev = null` and `curr = head`.
2. While `curr != null`:
   - `nextTemp = curr.next` saves the rest of the list.
   - `curr.next = prev` flips the pointer.
   - `prev = curr` grows the reversed part.
   - `curr = nextTemp` moves forward.
3. Return `prev`, the new head (the old tail).

**Dry run:** `1 → 2 → 3 → 4 → 5`

| Step | curr | Reversed list (from prev) | Remaining |
|------|------|---------------------------|-----------|
| start | 1 | null | 1→2→3→4→5 |
| 1 | 2 | 1 | 2→3→4→5 |
| 2 | 3 | 2→1 | 3→4→5 |
| 3 | 4 | 3→2→1 | 4→5 |
| 4 | 5 | 4→3→2→1 | 5 |
| 5 | null | 5→4→3→2→1 | - |

Result: `5 → 4 → 3 → 2 → 1`

**Recursive version:** `reverse(head.next)`, then `head.next.next = head; head.next = null`. It is shorter to write, but it uses O(n) stack.

**Edge cases:** an empty list or a single node is returned unchanged by the same loop.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each node is visited once.
- **Space Complexity:** O(1). Only three pointers are used. The recursive version needs O(n).

<a id="problem-36"></a>

## 36. Merge Two Sorted Lists

**LeetCode:** [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)

[Back to Index](#index)

### Problem Description
You are given the heads of two sorted linked lists `list1` and `list2`. Merge the two lists into one sorted list by splicing together the nodes of the first two lists and return its head.

#### Example 1:
```text
Input: list1 = [1, 2, 4], list2 = [1, 3, 4]
Output: [1, 1, 2, 3, 4, 4]
```

#### Example 2:
```text
Input: list1 = [], list2 = [0]
Output: [0]
```

#### Constraints:
- The number of nodes in the list is in the range `[0, 5000]`.
- `-5000 <= Node.val <= 5000`

### Solution
```java
class Solution {
    static class ListNode {
        int val;
        ListNode next;
        ListNode(int val) { this.val = val; }
        ListNode(int val, ListNode next) { this.val = val; this.next = next; }
    }

    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        ListNode dummy = new ListNode(0);
        ListNode tail = dummy;

        while (list1 != null && list2 != null) {
            if (list1.val <= list2.val) {
                tail.next = list1;
                list1 = list1.next;
            } else {
                tail.next = list2;
                list2 = list2.next;
            }
            tail = tail.next;
        }

        tail.next = (list1 != null) ? list1 : list2;
        return dummy.next;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        ListNode l1 = new ListNode(1, new ListNode(2, new ListNode(4)));
        ListNode l2 = new ListNode(1, new ListNode(3, new ListNode(4)));
        ListNode merged = s.mergeTwoLists(l1, l2);
        while (merged != null) {
            System.out.print(merged.val + (merged.next != null ? "->" : ""));
            merged = merged.next;
        }
        System.out.println(); // Expected: 1->1->2->3->4->4
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
This is the **merge** step of merge sort. The smallest remaining element overall is always one of the two **current heads**. Take the smaller head, attach it to the result, and advance in that list.

**Key insight:** a **dummy (sentinel) node** in front of the result means there is no special case for "the result is still empty". `tail` always points at the last node added, and `dummy.next` is the real head at the end.

When one list runs out, the other is **already sorted**, so it can be attached in one step without walking it.

**Pattern:** Two-pointer merge with a dummy head.

#### 2. Algorithm Walkthrough
1. Set `dummy = new ListNode(0)` and `tail = dummy`.
2. While both lists are non-empty:
   - If `list1.val <= list2.val`, attach `list1` and advance it. Using `<=` keeps the merge **stable** (ties take from `list1` first).
   - Otherwise attach `list2` and advance it.
   - `tail = tail.next`.
3. `tail.next = (list1 != null) ? list1 : list2` attaches whatever is left.
4. Return `dummy.next`.

**Dry run:** `list1 = 1→2→4`, `list2 = 1→3→4`

| Compare | Take | Merged so far |
|---------|------|---------------|
| 1 vs 1 | list1's 1 | 1 |
| 2 vs 1 | list2's 1 | 1→1 |
| 2 vs 3 | 2 | 1→1→2 |
| 4 vs 3 | 3 | 1→1→2→3 |
| 4 vs 4 | list1's 4 | 1→1→2→3→4 |
| list1 empty | attach list2's remaining `4` | 1→1→2→3→4→4 |

**Edge cases:** if either list is empty, the loop is skipped and the other list is returned.

#### 3. Complexity Analysis
- **Time Complexity:** O(m + n). Each node is attached once. The final splice is O(1).
- **Space Complexity:** O(1). Existing nodes are re-linked, and the only new node is the dummy.

<a id="problem-37"></a>

## 37. Reorder List

**LeetCode:** [143. Reorder List](https://leetcode.com/problems/reorder-list/)

[Back to Index](#index)

### Problem Description
You are given the head of a singly linked-list `L0 → L1 → … → L(n-1) → Ln`. Reorder the list to be: `L0 → Ln → L1 → L(n-1) → L2 → L(n-2) → …` without modifying node values.

#### Example 1:
```text
Input: head = [1, 2, 3, 4]
Output: [1, 4, 2, 3]
```

#### Example 2:
```text
Input: head = [1, 2, 3, 4, 5]
Output: [1, 5, 2, 4, 3]
```

#### Constraints:
- The number of nodes in the list is in the range `[0, 5000]`.
- `-5000 <= Node.val <= 5000`

### Solution
```java
class Solution {
    static class ListNode {
        int val;
        ListNode next;
        ListNode(int val) { this.val = val; }
        ListNode(int val, ListNode next) { this.val = val; this.next = next; }
    }

    public void reorderList(ListNode head) {
        if (head == null || head.next == null) return;

        // 1. Find the middle of the list
        ListNode slow = head, fast = head;
        while (fast.next != null && fast.next.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }

        // 2. Reverse the second half
        ListNode prev = null, curr = slow.next;
        slow.next = null;
        while (curr != null) {
            ListNode nextTemp = curr.next;
            curr.next = prev;
            prev = curr;
            curr = nextTemp;
        }

        // 3. Merge first half and reversed second half
        ListNode first = head, second = prev;
        while (second != null) {
            ListNode tmp1 = first.next;
            ListNode tmp2 = second.next;

            first.next = second;
            second.next = tmp1;

            first = tmp1;
            second = tmp2;
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        ListNode head = new ListNode(1, new ListNode(2, new ListNode(3, new ListNode(4))));
        s.reorderList(head);
        while (head != null) {
            System.out.print(head.val + (head.next != null ? "->" : ""));
            head = head.next;
        }
        System.out.println(); // Expected: 1->4->2->3
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The target order is `L0 → Ln → L1 → Ln-1 → L2 → ...`. That means taking one node from the front, then one from the back, and repeating. A singly linked list cannot be walked backwards.

**Simple approach:** copy the nodes into an array, then use two pointers. This is O(n) time but O(n) extra space.

**Key insight (O(1) space):** split the job into three classic steps:
1. **Find the middle** with slow/fast pointers.
2. **Reverse the second half**, so the back half can be read from the end forward.
3. **Merge the two halves** by taking nodes from each half in turn.

**Pattern:** Fast/slow pointers + in-place reversal + alternating merge.

#### 2. Algorithm Walkthrough
1. **Middle:** `slow` and `fast` start at `head`. While `fast.next` and `fast.next.next` exist, move `slow` one step and `fast` two. `slow` ends at the **end of the first half** (the first half gets the extra node when the length is odd).
2. **Split and reverse:** `curr = slow.next`, then `slow.next = null` to cut the list. Reverse from `curr` using the standard prev/curr/next loop, so `prev` becomes the head of the reversed second half.
3. **Merge:** with `first = head` and `second = prev`, while `second != null`:
   - Save `tmp1 = first.next` and `tmp2 = second.next`.
   - Link `first → second → tmp1`.
   - Advance `first = tmp1` and `second = tmp2`.

**Dry run:** `1 → 2 → 3 → 4 → 5`
- Middle: `slow` moves 1 → 2 → 3, so the split is `1→2→3` and `4→5`.
- Reverse the second half: `5→4`.
- Merge:

| first | second | Result so far |
|-------|--------|---------------|
| 1 | 5 | 1→5→2 |
| 2 | 4 | 1→5→2→4→3 |
| 3 | null | stop |

Result: `1 → 5 → 2 → 4 → 3`. For `1→2→3→4` the split is `1→2` and `4→3`, giving `1→4→2→3`.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). The middle search is about n/2 steps, the reversal about n/2, and the merge about n/2.
- **Space Complexity:** O(1). All re-linking is done in place.

<a id="problem-38"></a>

## 38. Remove Nth Node From End of List

**LeetCode:** [19. Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)

[Back to Index](#index)

### Problem Description
Given the `head` of a linked list, remove the `n`-th node from the end of the list and return its head.

#### Example 1:
```text
Input: head = [1, 2, 3, 4, 5], n = 2
Output: [1, 2, 3, 5]
```

#### Example 2:
```text
Input: head = [1], n = 1
Output: []
```

#### Constraints:
- The number of nodes in the list is in the range `[0, 5000]`.
- `-5000 <= Node.val <= 5000`

### Solution
```java
class Solution {
    static class ListNode {
        int val;
        ListNode next;
        ListNode(int val) { this.val = val; }
        ListNode(int val, ListNode next) { this.val = val; this.next = next; }
    }

    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummy = new ListNode(0, head);
        ListNode fast = dummy;
        ListNode slow = dummy;

        for (int i = 0; i < n; i++) {
            fast = fast.next;
        }

        while (fast.next != null) {
            fast = fast.next;
            slow = slow.next;
        }

        slow.next = slow.next.next;
        return dummy.next;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        ListNode head = new ListNode(1, new ListNode(2, new ListNode(3, new ListNode(4, new ListNode(5)))));
        ListNode res = s.removeNthFromEnd(head, 2);
        while (res != null) {
            System.out.print(res.val + (res.next != null ? "->" : ""));
            res = res.next;
        }
        System.out.println(); // Expected: 1->2->3->5
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Two-pass approach:** count the length `L`, then walk `L - n` steps to the node before the target. This is O(n), but it needs two traversals.

**Key insight (one pass with a gap):** move `fast` **n steps ahead** of `slow`, then move both together. When `fast` reaches the **last node**, `slow` is exactly **one node before** the node to delete. The gap of n nodes between them makes that work.

A **dummy node** in front of `head` lets the same code delete the **head itself** (when `n == length`) without a special case.

**Pattern:** Two pointers with a fixed gap + dummy head.

#### 2. Algorithm Walkthrough
1. `dummy = new ListNode(0, head)`, and `fast = slow = dummy`.
2. Move `fast` forward `n` times.
3. While `fast.next != null`, move both `fast` and `slow` one step.
4. `slow.next = slow.next.next` skips the target node.
5. Return `dummy.next`. This may be a new head if the original head was removed.

**Dry run:** `1 → 2 → 3 → 4 → 5`, `n = 2`

| Phase | slow | fast |
|-------|------|------|
| start | D | D |
| fast moves 2 | D | 2 |
| move together | 1 | 3 |
| | 2 | 4 |
| | 3 | 5 (`fast.next == null`, stop) |

Delete `slow.next` (node 4). Result: `1 → 2 → 3 → 5`

**Edge case:** `[1]` with `n = 1`. After step 2, `fast` is node 1, and the loop does not run. `dummy.next = null`, so the result is an empty list.

#### 3. Complexity Analysis
- **Time Complexity:** O(L), where L is the list length. This is a single pass.
- **Space Complexity:** O(1). Only two pointers and a dummy node are used.

<a id="problem-39"></a>

## 39. Copy List with Random Pointer

**LeetCode:** [138. Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/)

[Back to Index](#index)

### Problem Description
A linked list of length `n` is given such that each node contains an additional `random` pointer, which could point to any node in the list, or `null`. Construct a deep copy of the list.

#### Example 1:
```text
Input: head = [[7, null], [13, 0], [11, 1]]
Explanation: each pair is [val, random_index]. 13.random -> 7 and 11.random -> 13.
Output: [[7, null], [13, 0], [11, 1]]
Explanation: the copy has the same values and random links, but every node is a new object.
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    static class Node {
        int val;
        Node next;
        Node random;
        Node(int val) {
            this.val = val;
            this.next = null;
            this.random = null;
        }
    }

    public Node copyRandomList(Node head) {
        if (head == null) return null;

        Map<Node, Node> map = new HashMap<>();

        Node curr = head;
        while (curr != null) {
            map.put(curr, new Node(curr.val));
            curr = curr.next;
        }

        curr = head;
        while (curr != null) {
            map.get(curr).next = map.get(curr.next);
            map.get(curr).random = map.get(curr.random);
            curr = curr.next;
        }

        return map.get(head);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        Node n1 = new Node(7);
        Node n2 = new Node(13);
        Node n3 = new Node(11);
        n1.next = n2;
        n2.next = n3;
        n2.random = n1;
        n3.random = n2;

        Node copy = s.copyRandomList(n1);
        System.out.println(copy.val + " next: " + copy.next.val); // Expected: 7 next: 13
        System.out.println(copy.next.val + " random: " + copy.next.random.val); // Expected: 13 random: 7
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A deep copy is tricky because a node's `random` pointer can point to a node **that has not been created yet**, or to an earlier one. The problem is how to point the copy's `random` at the **right clone**.

**Key insight:** keep a map from **original node → its clone**, and work in two passes:
1. **Pass 1:** create a clone for every node. Leave the links unset.
2. **Pass 2:** for every original `curr`, set `clone.next = map.get(curr.next)` and `clone.random = map.get(curr.random)`.

All clones exist by the time pass 2 starts, so every lookup succeeds. `map.get(null)` returns `null`, so `null` pointers need no special handling.

**Pattern:** Hash Map from old node to new node (clone a graph).

#### 2. Algorithm Walkthrough
1. If `head == null`, return `null`.
2. **Pass 1:** walk the list and `map.put(curr, new Node(curr.val))`.
3. **Pass 2:** walk again and wire `next` and `random` through the map.
4. Return `map.get(head)`.

**Dry run:** `[[7, null], [13, 0], [11, 4], [10, 2], [1, 0]]` (each pair is `[val, random index]`)

| Original | next → clone | random → clone |
|----------|--------------|----------------|
| 7 | 13' | null |
| 13 | 11' | 7' |
| 11 | 10' | 1' |
| 10 | 1' | 11' |
| 1 | null | 7' |

The result is a fully separate list with the same structure. No clone points back into the original list.

**O(1)-space alternative (interleaving):** insert each clone right after its original (`A → A' → B → B'`). Set `A'.random = A.random.next`, then separate the two lists.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There are two linear passes with O(1) map operations.
- **Space Complexity:** O(n) for the map (on top of the O(n) output). The interleaving method needs only O(1) extra space.

<a id="problem-40"></a>

## 40. Add Two Numbers

**LeetCode:** [2. Add Two Numbers](https://leetcode.com/problems/add-two-numbers/)

[Back to Index](#index)

### Problem Description
You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order, and each of their nodes contains a single digit. Add the two numbers and return the sum as a linked list.

#### Example 1:
```text
Input: l1 = [2, 4, 3], l2 = [5, 6, 4]
Output: [7, 0, 8]
Explanation: 342 + 465 = 807, stored in reverse order.
```

#### Example 2:
```text
Input: l1 = [9, 9], l2 = [1]
Output: [0, 0, 1]
Explanation: 99 + 1 = 100.
```

#### Constraints:
- The number of nodes in the list is in the range `[0, 5000]`.
- `-5000 <= Node.val <= 5000`

### Solution
```java
class Solution {
    static class ListNode {
        int val;
        ListNode next;
        ListNode(int val) { this.val = val; }
        ListNode(int val, ListNode next) { this.val = val; this.next = next; }
    }

    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        int carry = 0;

        while (l1 != null || l2 != null || carry != 0) {
            int sum = carry;
            if (l1 != null) {
                sum += l1.val;
                l1 = l1.next;
            }
            if (l2 != null) {
                sum += l2.val;
                l2 = l2.next;
            }

            carry = sum / 10;
            curr.next = new ListNode(sum % 10);
            curr = curr.next;
        }

        return dummy.next;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        ListNode l1 = new ListNode(2, new ListNode(4, new ListNode(3)));
        ListNode l2 = new ListNode(5, new ListNode(6, new ListNode(4)));
        ListNode res = s.addTwoNumbers(l1, l2);
        while (res != null) {
            System.out.print(res.val + (res.next != null ? "->" : ""));
            res = res.next;
        }
        System.out.println(); // Expected: 7->0->8
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The digits are stored in **reverse order** (least significant digit first). That is exactly the order used for grade-school addition, from the ones place up. So the two lists can be walked together, adding digit by digit and carrying as needed.

Turning the lists into integers would overflow for long lists (up to 100 digits), so digit-by-digit addition is required.

**Key insight:** loop **while either list has digits or a carry remains**. This handles three cases with one loop:
- Lists of different lengths (a missing digit counts as 0).
- A final carry that makes the result one digit longer, such as `5 + 5 = 10`.

**Pattern:** Simulated addition with a carry + dummy head.

#### 2. Algorithm Walkthrough
1. Set `dummy = new ListNode(0)`, `curr = dummy` and `carry = 0`.
2. While `l1 != null || l2 != null || carry != 0`:
   - `sum = carry + (l1 ? l1.val : 0) + (l2 ? l2.val : 0)`, advancing whichever lists are non-null.
   - `carry = sum / 10`.
   - Append `new ListNode(sum % 10)` and move `curr` forward.
3. Return `dummy.next`.

**Dry run:** `l1 = 2→4→3` (342), `l2 = 5→6→4` (465)

| Digits | carry in | sum | Digit out | carry out |
|--------|----------|-----|-----------|-----------|
| 2 + 5 | 0 | 7 | 7 | 0 |
| 4 + 6 | 0 | 10 | 0 | 1 |
| 3 + 4 | 1 | 8 | 8 | 0 |

Result: `7 → 0 → 8` (807 = 342 + 465)

**Edge case:** `[9, 9]` + `[1]` gives 0 (carry 1), then 0 (carry 1), then 1 from the final carry. The result is `0 → 0 → 1`.

#### 3. Complexity Analysis
- **Time Complexity:** O(max(m, n)). There is one iteration per digit of the longer list, plus at most one more for the final carry.
- **Space Complexity:** O(1) extra. The output list has max(m, n) + 1 nodes, but that is the required result.

<a id="problem-41"></a>

## 41. Linked List Cycle Detection

**LeetCode:** [141. Linked List Cycle Detection](https://leetcode.com/problems/linked-list-cycle/)

[Back to Index](#index)

### Problem Description
Given `head`, the head of a linked list, determine if the linked list has a cycle in it.

#### Example 1:
```text
Input: head = n1
Output: true
```

#### Example 2:
```text
Input: head = n5
Output: false
```

#### Constraints:
- The number of nodes in the list is in the range `[0, 5000]`.
- `-5000 <= Node.val <= 5000`

### Solution
```java
class Solution {
    static class ListNode {
        int val;
        ListNode next;
        ListNode(int val) { this.val = val; }
    }

    public boolean hasCycle(ListNode head) {
        ListNode slow = head;
        ListNode fast = head;

        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) {
                return true;
            }
        }
        return false;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        ListNode n1 = new ListNode(3);
        ListNode n2 = new ListNode(2);
        ListNode n3 = new ListNode(0);
        ListNode n4 = new ListNode(-4);
        n1.next = n2;
        n2.next = n3;
        n3.next = n4;
        n4.next = n2; // cycle pointing to n2

        System.out.println(s.hasCycle(n1)); // Expected: true

        ListNode n5 = new ListNode(1);
        System.out.println(s.hasCycle(n5)); // Expected: false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Hash set approach:** store every visited node, and report a cycle if a node appears twice. This is O(n) time and O(n) space.

**Key insight (Floyd's Tortoise & Hare):** move `slow` one step and `fast` two steps at a time.
- **No cycle:** `fast` reaches `null` first.
- **Cycle:** once both pointers are inside the loop, `fast` gains **one node on `slow` per iteration**. The gap shrinks by 1 every step, so `fast` must land exactly on `slow` within one lap. It cannot jump over it.

**Pattern:** Fast/slow pointers (Floyd's cycle detection).

#### 2. Algorithm Walkthrough
1. Set `slow = fast = head`.
2. While `fast != null && fast.next != null` (so `fast` can safely take two steps):
   - `slow = slow.next` and `fast = fast.next.next`.
   - If `slow == fast` (the same node, compared by reference), return `true`.
3. Return `false`, because `fast` reached the end of the list.

**Dry run:** `3 → 2 → 0 → -4 → (back to 2)`

| Step | slow | fast |
|------|------|------|
| start | 3 | 3 |
| 1 | 2 | 0 |
| 2 | 0 | 2 (0 → -4 → 2) |
| 3 | -4 | -4 (2 → 0 → -4), **meet** |

Result: `true`

**Edge cases:** an empty list or a single node with no self-loop returns `false` right away.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). With no cycle, `fast` takes n/2 steps. With a cycle, `slow` enters the loop within n steps, and they meet within one more lap.
- **Space Complexity:** O(1). Only two pointers are used.

<a id="problem-42"></a>

## 42. Find the Duplicate Number

**LeetCode:** [287. Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/)

[Back to Index](#index)

### Problem Description
Given an array of integers `nums` containing `n + 1` integers where each integer is in the range `[1, n]` inclusive, return the duplicate number without modifying the array and using only constant extra space.

#### Example 1:
```text
Input: nums = [1, 3, 4, 2, 2]
Output: 2
```

#### Example 2:
```text
Input: nums = [3, 1, 3, 4, 2]
Output: 3
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
class Solution {
    public int findDuplicate(int[] nums) {
        int slow = nums[0];
        int fast = nums[0];

        // Phase 1: Detect cycle
        do {
            slow = nums[slow];
            fast = nums[nums[fast]];
        } while (slow != fast);

        // Phase 2: Find cycle entrance
        slow = nums[0];
        while (slow != fast) {
            slow = nums[slow];
            fast = nums[fast];
        }

        return slow;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] nums1 = {1, 3, 4, 2, 2};
        System.out.println(s.findDuplicate(nums1)); // Expected: 2

        int[] nums2 = {3, 1, 3, 4, 2};
        System.out.println(s.findDuplicate(nums2)); // Expected: 3
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The constraints are: `n + 1` numbers, each in `[1, n]`, exactly one repeated value (possibly repeated more than once), **no changes to the array**, and **O(1) extra space**. These rule out sorting (it changes the array) and a hash set (it uses O(n) space).

**Key insight:** treat the array as a **linked list** in which index `i` points to index `nums[i]`.
- Index 0 is never pointed to (values are ≥ 1), so it is a clean starting point.
- Two different indices hold the same value, so **two nodes point to the same next node**. That is the **entrance of a cycle**, and the duplicate value is that entrance.

This is the **Linked List Cycle II** problem in disguise. Floyd's algorithm finds the cycle entrance:
1. **Phase 1:** the tortoise moves 1 step and the hare 2 steps until they meet inside the cycle.
2. **Phase 2:** reset one pointer to the start, then move both 1 step at a time. They meet at the **cycle entrance**. The math: if the start-to-entrance distance is `a` and the meeting point is `b` into the cycle of length `c`, then `2(a+b) = a + b + kc`, so `a = kc - b`.

**Pattern:** Floyd's cycle detection on an implicit linked list.

#### 2. Algorithm Walkthrough
1. Set `slow = fast = nums[0]`, starting one hop from index 0.
2. **Phase 1:** `do { slow = nums[slow]; fast = nums[nums[fast]]; } while (slow != fast);`
3. **Phase 2:** `slow = nums[0]`. While `slow != fast`, move `slow = nums[slow]` and `fast = nums[fast]`.
4. Return `slow`, the cycle entrance, which is the duplicate value.

**Dry run:** `nums = [1, 3, 4, 2, 2]`. The implicit list is `0 → 1 → 3 → 2 → 4 → 2 → 4 ...`, and the cycle is `2 ↔ 4`.

| Phase | slow | fast |
|-------|------|------|
| init | 1 | 1 |
| P1 step 1 | nums[1] = 3 | nums[nums[1]] = nums[3] = 2 |
| P1 step 2 | nums[3] = 2 | nums[nums[2]] = nums[4] = 2, **meet** |
| P2 reset | nums[0] = 1 | 2 |
| P2 step | 3 | nums[2] = 4 |
| P2 step | 2 | nums[4] = **2**, meet |

Result: **2**

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each phase takes at most O(n) steps, which is the length of the path to the cycle plus one lap.
- **Space Complexity:** O(1). Only two integer pointers are used, and the array is never changed.

<a id="problem-43"></a>

## 43. LRU Cache

**LeetCode:** [146. LRU Cache](https://leetcode.com/problems/lru-cache/)

[Back to Index](#index)

### Problem Description
Design a data structure that follows the constraints of a Least Recently Used (LRU) cache supporting `get` and `put` in `O(1)` average time complexity.

#### Example 1:
```text
Input: ["LRUCache", "put", "put", "get", "put", "get", "put", "get", "get", "get"]
       [[2], [1, 1], [2, 2], [1], [3, 3], [2], [4, 4], [1], [3], [4]]
Output: [null, null, null, 1, null, -1, null, -1, 3, 4]
Explanation: put(3, 3) evicts key 2 (least recently used), and put(4, 4) evicts key 1.
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    static class LRUCache {
        static class Node {
            int key, val;
            Node prev, next;
            Node(int key, int val) {
                this.key = key;
                this.val = val;
            }
        }

        private final int capacity;
        private final Map<Integer, Node> cache;
        private final Node head;
        private final Node tail;

        public LRUCache(int capacity) {
            this.capacity = capacity;
            this.cache = new HashMap<>();
            this.head = new Node(0, 0);
            this.tail = new Node(0, 0);
            head.next = tail;
            tail.prev = head;
        }

        private void remove(Node node) {
            node.prev.next = node.next;
            node.next.prev = node.prev;
        }

        private void insert(Node node) {
            node.next = head.next;
            node.prev = head;
            head.next.prev = node;
            head.next = node;
        }

        public int get(int key) {
            if (!cache.containsKey(key)) {
                return -1;
            }
            Node node = cache.get(key);
            remove(node);
            insert(node);
            return node.val;
        }

        public void put(int key, int value) {
            if (cache.containsKey(key)) {
                remove(cache.get(key));
            }
            Node node = new Node(key, value);
            insert(node);
            cache.put(key, node);

            if (cache.size() > capacity) {
                Node lru = tail.prev;
                remove(lru);
                cache.remove(lru.key);
            }
        }
    }

    public static void main(String[] args) {
        LRUCache lRUCache = new LRUCache(2);
        lRUCache.put(1, 1);
        lRUCache.put(2, 2);
        System.out.println(lRUCache.get(1)); // Expected: 1
        lRUCache.put(3, 3);                 // evicts key 2
        System.out.println(lRUCache.get(2)); // Expected: -1
        lRUCache.put(4, 4);                 // evicts key 1
        System.out.println(lRUCache.get(1)); // Expected: -1
        System.out.println(lRUCache.get(3)); // Expected: 3
        System.out.println(lRUCache.get(4)); // Expected: 4
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Both `get` and `put` must run in **O(1)**, and the cache must evict the **least recently used** key when it is full. Two operations need to be fast:
- **Finding a key:** a `HashMap<key, Node>`.
- **Reordering by recency (move to front, remove from back):** a **doubly linked list**. With a node reference in hand, it can be unlinked and relinked in O(1).

Together, the map gives O(1) access to a node, and the list keeps the nodes in recency order. **Most recently used is next to `head`, and least recently used is next to `tail`.**

The **sentinel `head` and `tail` nodes** mean `remove` and `insert` never deal with `null` neighbours.

Each node stores its **key** too, so that when the LRU node is evicted from the list, its map entry can be removed as well.

**Pattern:** Hash Map + doubly linked list.

#### 2. Algorithm Walkthrough
- `remove(node)`: `node.prev.next = node.next` and `node.next.prev = node.prev`.
- `insert(node)`: link the node right after `head`, making it the most recently used.
- `get(key)`:
  1. If the key is not in the map, return `-1`.
  2. Otherwise `remove(node)` then `insert(node)` to mark it as recently used, and return `node.val`.
- `put(key, value)`:
  1. If the key exists, `remove` its old node.
  2. Create a new node, `insert` it at the front, and put it in the map.
  3. If `size > capacity`, `lru = tail.prev`. `remove(lru)` and `cache.remove(lru.key)`.

**Dry run:** `capacity = 2`

| Operation | List (MRU → LRU) | Returns |
|-----------|------------------|---------|
| put(1, 1) | [1] | |
| put(2, 2) | [2, 1] | |
| get(1) | [1, 2] | **1** |
| put(3, 3) | [3, 1, 2], then evict 2, giving [3, 1] | |
| get(2) | [3, 1] | **-1** |
| put(4, 4) | [4, 3, 1], then evict 1, giving [4, 3] | |
| get(1) | | **-1** |
| get(3) | [3, 4] | **3** |
| get(4) | [4, 3] | **4** |

**Java shortcut:** `LinkedHashMap` with `accessOrder = true` and an overridden `removeEldestEntry` does the same thing internally.

#### 3. Complexity Analysis
- **Time Complexity:** O(1) for both `get` and `put`. Each does a hash lookup plus a constant number of pointer changes.
- **Space Complexity:** O(capacity). The map and the list hold at most capacity + 1 nodes (briefly, before an eviction), plus 2 sentinels.

<a id="problem-44"></a>

## 44. Merge k Sorted Lists

**LeetCode:** [23. Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)

[Back to Index](#index)

### Problem Description
You are given an array of `k` linked-lists `lists`, each linked-list is sorted in ascending order. Merge all the linked-lists into one sorted linked-list and return it.

#### Example 1:
```text
Input: lists = [[1, 4, 5], [1, 3, 4], [2, 6]]
Output: [1, 1, 2, 3, 4, 4, 5, 6]
```

#### Example 2:
```text
Input: lists = []
Output: []
```

#### Constraints:
- The number of nodes in the list is in the range `[0, 5000]`.
- `-5000 <= Node.val <= 5000`

### Solution
```java
import java.util.PriorityQueue;

class Solution {
    static class ListNode {
        int val;
        ListNode next;
        ListNode(int val) { this.val = val; }
        ListNode(int val, ListNode next) { this.val = val; this.next = next; }
    }

    public ListNode mergeKLists(ListNode[] lists) {
        if (lists == null || lists.length == 0) return null;

        PriorityQueue<ListNode> minHeap = new PriorityQueue<>((a, b) -> Integer.compare(a.val, b.val));
        for (ListNode node : lists) {
            if (node != null) {
                minHeap.offer(node);
            }
        }

        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;

        while (!minHeap.isEmpty()) {
            ListNode smallest = minHeap.poll();
            curr.next = smallest;
            curr = curr.next;

            if (smallest.next != null) {
                minHeap.offer(smallest.next);
            }
        }

        return dummy.next;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        ListNode l1 = new ListNode(1, new ListNode(4, new ListNode(5)));
        ListNode l2 = new ListNode(1, new ListNode(3, new ListNode(4)));
        ListNode l3 = new ListNode(2, new ListNode(6));

        ListNode[] lists = {l1, l2, l3};
        ListNode res = s.mergeKLists(lists);
        while (res != null) {
            System.out.print(res.val + (res.next != null ? "->" : ""));
            res = res.next;
        }
        System.out.println(); // Expected: 1->1->2->3->4->4->5->6
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force options:**
- Collect all values, sort them, and rebuild the list. This is O(N log N) time and O(N) space.
- Merge the lists one at a time. This is O(k · N), because the merged list grows each time.

**Key insight:** at any moment, the next node of the output is the **smallest among the k current heads**. A **min-heap of size ≤ k** gives that smallest head in O(log k). After a node is taken, push its `next` so that list is still represented in the heap.

**Pattern:** K-way merge with a min-heap (priority queue).

#### 2. Algorithm Walkthrough
1. Return `null` for an empty input.
2. Push every non-null list head into a `PriorityQueue` ordered by `val`.
3. With `dummy` and `curr`, while the heap is not empty:
   - `smallest = poll()`. Append it with `curr.next = smallest` and `curr = smallest`.
   - If `smallest.next != null`, push it.
4. Return `dummy.next`.

**Dry run:** `lists = [[1, 4, 5], [1, 3, 4], [2, 6]]`

| Heap (values) | Poll | Push | Output |
|---------------|------|------|--------|
| {1a, 1b, 2} | 1a | 4a | 1 |
| {1b, 2, 4a} | 1b | 3 | 1→1 |
| {2, 3, 4a} | 2 | 6 | →2 |
| {3, 4a, 6} | 3 | 4b | →3 |
| {4a, 4b, 6} | 4 | 5 or 4b | →4 |
| ... | ... | ... | →4→5→6 |

Result: `1 → 1 → 2 → 3 → 4 → 4 → 5 → 6`

**Alternative:** divide and conquer by merging lists in pairs, then merging the results in pairs (log k rounds). This is also O(N log k), with O(1) extra space if done iteratively.

#### 3. Complexity Analysis
- **Time Complexity:** O(N log k), where N is the total number of nodes and k is the number of lists. Each node is pushed and polled once, at O(log k) per operation.
- **Space Complexity:** O(k) for the heap. The output reuses the existing nodes.

<a id="problem-45"></a>

## 45. Reverse Nodes in k-Group

**LeetCode:** [25. Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/)

[Back to Index](#index)

### Problem Description
Given the `head` of a linked list, reverse the nodes of the list `k` at a time, and return the modified list. If the number of nodes is not a multiple of `k` then left-out nodes at the end should remain as-is.

#### Example 1:
```text
Input: head = [1, 2, 3, 4, 5], k = 2
Output: [2, 1, 4, 3, 5]
```

#### Example 2:
```text
Input: head = [1, 2, 3, 4, 5], k = 3
Output: [3, 2, 1, 4, 5]
Explanation: the last group [4, 5] has fewer than k nodes, so it stays as it is.
```

#### Constraints:
- The number of nodes in the list is in the range `[0, 5000]`.
- `-5000 <= Node.val <= 5000`

### Solution
```java
class Solution {
    static class ListNode {
        int val;
        ListNode next;
        ListNode(int val) { this.val = val; }
        ListNode(int val, ListNode next) { this.val = val; this.next = next; }
    }

    public ListNode reverseKGroup(ListNode head, int k) {
        ListNode dummy = new ListNode(0, head);
        ListNode groupPrev = dummy;

        while (true) {
            ListNode kth = getKth(groupPrev, k);
            if (kth == null) {
                break;
            }
            ListNode groupNext = kth.next;

            // Reverse current group
            ListNode prev = groupNext;
            ListNode curr = groupPrev.next;
            while (curr != groupNext) {
                ListNode tmp = curr.next;
                curr.next = prev;
                prev = curr;
                curr = tmp;
            }

            ListNode tmp = groupPrev.next;
            groupPrev.next = kth;
            groupPrev = tmp;
        }

        return dummy.next;
    }

    private ListNode getKth(ListNode curr, int k) {
        while (curr != null && k > 0) {
            curr = curr.next;
            k--;
        }
        return curr;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        ListNode head = new ListNode(1, new ListNode(2, new ListNode(3, new ListNode(4, new ListNode(5)))));
        ListNode res = s.reverseKGroup(head, 2);
        while (res != null) {
            System.out.print(res.val + (res.next != null ? "->" : ""));
            res = res.next;
        }
        System.out.println(); // Expected: 2->1->4->3->5

        ListNode head2 = new ListNode(1, new ListNode(2, new ListNode(3, new ListNode(4, new ListNode(5)))));
        ListNode res2 = s.reverseKGroup(head2, 3);
        while (res2 != null) {
            System.out.print(res2.val + (res2.next != null ? "->" : ""));
            res2 = res2.next;
        }
        System.out.println(); // Expected: 3->2->1->4->5
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The list is reversed in **blocks of k nodes**, and a final block with fewer than k nodes stays as it is. Every block needs a regular in-place reversal **plus** correct links on both sides:
- The node **before** the group (`groupPrev`) must point to the group's new first node (the old k-th node).
- The group's new last node (the old first node) must point to the **next group** (`groupNext`).

**Key insight:** start the reversal with `prev = groupNext` instead of `null`. The first node reversed (the group's old head) then automatically points to the next group, so no separate step is needed to reconnect the tail.

A **dummy** node before `head` means the first group has a `groupPrev` as well.

**Pattern:** Reversing linked-list segments with a dummy head.

#### 2. Algorithm Walkthrough
1. `dummy → head`, and `groupPrev = dummy`.
2. Loop:
   - `kth = getKth(groupPrev, k)` walks k steps. If it returns `null`, fewer than k nodes remain, so stop.
   - `groupNext = kth.next`.
   - **Reverse the group:** `prev = groupNext`, `curr = groupPrev.next`. Then while `curr != groupNext`, do the standard reversal step.
   - **Reconnect:**
     - `tmp = groupPrev.next` is the old first node, which is now the group's tail.
     - `groupPrev.next = kth` links the previous part to the new head.
     - `groupPrev = tmp` makes this group's tail the `groupPrev` for the next group.
3. Return `dummy.next`.

**Dry run:** `1 → 2 → 3 → 4 → 5`, `k = 2`

| Group | kth | groupNext | After the reversal | List |
|-------|-----|-----------|--------------------|------|
| [1, 2] | 2 | 3 | 2→1→3... | D→2→1→3→4→5 |
| [3, 4] | 4 | 5 | 4→3→5 | D→2→1→4→3→5 |
| [5] | null | - | fewer than k nodes, stop | - |

Result: `2 → 1 → 4 → 3 → 5`

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each node is visited about twice: once by `getKth` and once during the reversal.
- **Space Complexity:** O(1). The work is iterative and in place. A recursive version would use O(n/k) stack.

<a id="cat-trees"></a>

# Trees

<a id="problem-46"></a>

## 46. Invert Binary Tree

**LeetCode:** [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)

[Back to Index](#index)

### Problem Description
Given the root of a binary tree, invert the tree (mirror all left and right subtrees), and return its root.

#### Example 1:
```text
Input: root = [4, 2, 7, 1, 3, 6, 9]
Output: [4, 7, 2, 9, 6, 3, 1]
```

#### Example 2:
```text
Input: root = [2, 1, 3]
Output: [2, 3, 1]
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    public TreeNode invertTree(TreeNode root) {
        if (root == null) {
            return null;
        }
        TreeNode temp = root.left;
        root.left = invertTree(root.right);
        root.right = invertTree(temp);
        return root;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        // Tree: [4, 2, 7, 1, 3, 6, 9]
        TreeNode root = new TreeNode(4,
            new TreeNode(2, new TreeNode(1), new TreeNode(3)),
            new TreeNode(7, new TreeNode(6), new TreeNode(9))
        );
        TreeNode inverted = s.invertTree(root);
        System.out.println(inverted.val + " left:" + inverted.left.val + " right:" + inverted.right.val); // Output: 4 left:7 right:2 (expected: 4 left:7 right:2)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Inverting (mirroring) a tree means **swapping the left and right children of every node**. The mirror of a tree is a root whose new left subtree is the mirror of the old right subtree, and whose new right subtree is the mirror of the old left subtree. That recursive definition maps directly onto code.

**Pattern:** Tree DFS (post-order: transform the children, then attach them).

#### 2. Algorithm Walkthrough
1. **Base case:** if `root == null`, return `null`.
2. Save `temp = root.left`. It is overwritten in the next step.
3. `root.left = invertTree(root.right)`.
4. `root.right = invertTree(temp)`.
5. Return `root`.

**Dry run:** `[4, 2, 7, 1, 3, 6, 9]`
```text
Before:        4                After:        4
             /   \                          /   \
            2     7                        7     2
           / \   / \                      / \   / \
          1   3 6   9                    9   6 3   1
```
The calls finish bottom-up. The leaves 1, 3, 6 and 9 return themselves, then nodes 2 and 7 swap their children, and finally node 4 swaps its two subtrees.

**Iterative alternative:** BFS with a queue. Pop a node, swap its children, and push the non-null children. This avoids deep recursion on very skewed trees.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each node is visited exactly once and does O(1) work.
- **Space Complexity:** O(h) recursion stack, where h is the tree height. That is O(log n) for a balanced tree and O(n) for a skewed one.

<a id="problem-47"></a>

## 47. Maximum Depth of Binary Tree

**LeetCode:** [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)

[Back to Index](#index)

### Problem Description
Given the root of a binary tree, return its maximum depth, defined as the number of nodes along the longest path from the root node down to the farthest leaf node.

#### Example 1:
```text
Input: root = [3, 9, 20, null, null, 15, 7]
Output: 3
```

#### Example 2:
```text
Input: root = [1, null, 2]
Output: 2
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    public int maxDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }
        return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        // Tree: [3, 9, 20, null, null, 15, 7]
        TreeNode root = new TreeNode(3,
            new TreeNode(9),
            new TreeNode(20, new TreeNode(15), new TreeNode(7))
        );
        System.out.println(s.maxDepth(root)); // Output: 3 (expected: 3)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The depth of a tree is **1 (for the root) + the larger of its two subtree depths**. An empty tree has depth 0. Each subtree's depth is the same smaller problem, so recursion fits directly.

**Alternative (BFS):** count the levels with a queue. Each full pass over one level adds 1.

**Pattern:** Tree DFS that computes a value from the bottom up.

#### 2. Algorithm Walkthrough
1. If `root == null`, return 0.
2. Otherwise return `1 + max(maxDepth(root.left), maxDepth(root.right))`.

**Dry run:** `[3, 9, 20, null, null, 15, 7]`
```text
        3
       / \
      9   20
         /  \
        15   7
```
| Node | Left depth | Right depth | Returns |
|------|------------|-------------|---------|
| 9 | 0 | 0 | 1 |
| 15 | 0 | 0 | 1 |
| 7 | 0 | 0 | 1 |
| 20 | 1 | 1 | 2 |
| 3 | 1 | 2 | **3** |

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Every node is visited once.
- **Space Complexity:** O(h) for the recursion stack. That is O(log n) when balanced and O(n) when skewed. The BFS version uses O(w), where w is the maximum width of a level.

<a id="problem-48"></a>

## 48. Diameter of Binary Tree

**LeetCode:** [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/)

[Back to Index](#index)

### Problem Description
Given the root of a binary tree, return the length of the diameter of the tree, which is the length of the longest path between any two nodes in a tree (measured in number of edges).

#### Example 1:
```text
Input: root = [1, 2, 3, 4, 5]
Output: 3
Explanation: the longest path is 4 -> 2 -> 1 -> 3 (or 5 -> 2 -> 1 -> 3), which has 3 edges.
```

#### Example 2:
```text
Input: root = [1, 2]
Output: 1
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    private int maxDiameter = 0;

    public int diameterOfBinaryTree(TreeNode root) {
        maxDiameter = 0;
        maxDepth(root);
        return maxDiameter;
    }

    private int maxDepth(TreeNode node) {
        if (node == null) {
            return 0;
        }
        int left = maxDepth(node.left);
        int right = maxDepth(node.right);
        maxDiameter = Math.max(maxDiameter, left + right);
        return 1 + Math.max(left, right);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        // Tree: [1, 2, 3, 4, 5]
        TreeNode root = new TreeNode(1,
            new TreeNode(2, new TreeNode(4), new TreeNode(5)),
            new TreeNode(3)
        );
        System.out.println(s.diameterOfBinaryTree(root)); // Output: 3 (expected: 3)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The **diameter** is the number of **edges** on the longest path between any two nodes. That path does **not have to pass through the root**.

**Key insight:** every path has one **highest node**, where it turns from going up to going down. A path whose highest node is `node` has length at most `depth(node.left) + depth(node.right)`. So:
- Compute the depths with a post-order DFS (children first).
- At every node, try `left + right` as a candidate diameter, and keep the largest in `maxDiameter`.
- Return `1 + max(left, right)` to the parent, which is the height used by the node above.

This answers two questions in one pass. The return value gives the **height**, and a separate variable tracks the **diameter**.

**Pattern:** Post-order DFS with a global maximum.

#### 2. Algorithm Walkthrough
1. Reset `maxDiameter = 0`. This matters if the same object is reused.
2. `maxDepth(node)`:
   - If `null`, return 0.
   - `left = maxDepth(node.left)`, `right = maxDepth(node.right)`.
   - `maxDiameter = max(maxDiameter, left + right)`.
   - Return `1 + max(left, right)`.
3. Return `maxDiameter`.

**Dry run:** `[1, 2, 3, 4, 5]`
```text
        1
       / \
      2   3
     / \
    4   5
```
| Node | left | right | left + right | maxDiameter | Returns |
|------|------|-------|--------------|-------------|---------|
| 4 | 0 | 0 | 0 | 0 | 1 |
| 5 | 0 | 0 | 0 | 0 | 1 |
| 2 | 1 | 1 | 2 | 2 | 2 |
| 3 | 0 | 0 | 0 | 2 | 1 |
| 1 | 2 | 1 | **3** | **3** | 3 |

Result: **3** (the path `4 → 2 → 1 → 3`)

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There is a single DFS, and each node does O(1) work.
- **Space Complexity:** O(h) for the recursion stack. That is O(log n) when balanced and O(n) when skewed.

<a id="problem-49"></a>

## 49. Balanced Binary Tree

**LeetCode:** [110. Balanced Binary Tree](https://leetcode.com/problems/balanced-binary-tree/)

[Back to Index](#index)

### Problem Description
Given a binary tree, determine if it is height-balanced, meaning the depth of the two subtrees of every node never differs by more than one.

#### Example 1:
```text
Input: root = [3, 9, 20, null, null, 15, 7]
Output: true
```

#### Example 2:
```text
Input: root = [1, 2, 2, 3, 3, null, null, 4, 4]
Output: false
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    public boolean isBalanced(TreeNode root) {
        return checkHeight(root) != -1;
    }

    private int checkHeight(TreeNode node) {
        if (node == null) {
            return 0;
        }
        int leftHeight = checkHeight(node.left);
        if (leftHeight == -1) return -1;

        int rightHeight = checkHeight(node.right);
        if (rightHeight == -1) return -1;

        if (Math.abs(leftHeight - rightHeight) > 1) {
            return -1;
        }
        return 1 + Math.max(leftHeight, rightHeight);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        // Balanced Tree: [3, 9, 20, null, null, 15, 7]
        TreeNode root1 = new TreeNode(3,
            new TreeNode(9),
            new TreeNode(20, new TreeNode(15), new TreeNode(7))
        );
        System.out.println(s.isBalanced(root1)); // Output: true (expected: true)

        // Unbalanced Tree: [1, 2, 2, 3, 3, null, null, 4, 4]
        TreeNode root2 = new TreeNode(1,
            new TreeNode(2,
                new TreeNode(3, new TreeNode(4), new TreeNode(4)),
                new TreeNode(3)
            ),
            new TreeNode(2)
        );
        System.out.println(s.isBalanced(root2)); // Output: false (expected: false)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A tree is **height-balanced** when, at **every** node, the heights of the left and right subtrees differ by at most 1.

**Naive top-down approach:** at each node, call a separate `height()` on both children, then recurse. Height is recomputed many times, which costs O(n log n) on balanced trees and O(n²) on skewed ones.

**Key insight (bottom-up):** compute height and balance **in the same post-order pass**. Each call returns the subtree's height, or the **sentinel `-1`** when an imbalance has already been found below. The `-1` then passes straight up, and the remaining work is skipped.

**Pattern:** Post-order DFS that returns either a value or a failure sentinel.

#### 2. Algorithm Walkthrough
1. `isBalanced(root)` returns `checkHeight(root) != -1`.
2. `checkHeight(node)`:
   - If `null`, return height 0.
   - `leftHeight = checkHeight(left)`. If it is `-1`, return `-1` immediately.
   - `rightHeight = checkHeight(right)`. If it is `-1`, return `-1`.
   - If `|leftHeight - rightHeight| > 1`, return `-1`.
   - Otherwise return `1 + max(leftHeight, rightHeight)`.

**Dry run:** an unbalanced tree `[1, 2, 2, 3, 3, null, null, 4, 4]`
```text
          1
         / \
        2   2
       / \
      3   3
     / \
    4   4
```
| Node | Left h | Right h | Diff | Returns |
|------|--------|---------|------|---------|
| 4, 4 (leaves) | 0 | 0 | 0 | 1 |
| 3 (with children 4, 4) | 1 | 1 | 0 | 2 |
| 3 (leaf) | 0 | 0 | 0 | 1 |
| 2 (left) | 2 | 1 | 1 | 3 |
| 2 (right, leaf) | 0 | 0 | 0 | 1 |
| 1 | 3 | 1 | **2** | **-1** |

Result: `false`. For `[3, 9, 20, null, null, 15, 7]`, every difference is ≤ 1, so the result is `true`.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each node is visited once, and the early `-1` returns can only reduce the work.
- **Space Complexity:** O(h) for the recursion stack. That is O(log n) when balanced and O(n) when skewed.

<a id="problem-50"></a>

## 50. Same Tree

**LeetCode:** [100. Same Tree](https://leetcode.com/problems/same-tree/)

[Back to Index](#index)

### Problem Description
Given the roots of two binary trees `p` and `q`, write a function to check if they are the same (structurally identical and all corresponding nodes have the same values).

#### Example 1:
```text
Input: p = t1, q = t2
Output: true
```

#### Example 2:
```text
Input: p = t1, q = t3
Output: false
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    public boolean isSameTree(TreeNode p, TreeNode q) {
        if (p == null && q == null) {
            return true;
        }
        if (p == null || q == null || p.val != q.val) {
            return false;
        }
        return isSameTree(p.left, q.left) && isSameTree(p.right, q.right);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        TreeNode t1 = new TreeNode(1, new TreeNode(2), new TreeNode(3));
        TreeNode t2 = new TreeNode(1, new TreeNode(2), new TreeNode(3));
        TreeNode t3 = new TreeNode(1, new TreeNode(2), null);

        System.out.println(s.isSameTree(t1, t2)); // Output: true (expected: true)
        System.out.println(s.isSameTree(t1, t3)); // Output: false (expected: false)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Two trees are the same exactly when:
1. Both are empty, **or**
2. Both are non-empty, the roots have **equal values**, **and** the left subtrees are the same **and** the right subtrees are the same.

That definition is already recursive, so the code follows it directly.

**Pattern:** Parallel DFS over two trees.

#### 2. Algorithm Walkthrough
1. If `p == null && q == null`, return `true`. Two empty trees match.
2. If exactly one is `null`, or `p.val != q.val`, return `false`.
3. Return `isSameTree(p.left, q.left) && isSameTree(p.right, q.right)`. `&&` short-circuits, so the right side is skipped once the left side fails.

**Dry run:**
- `p = [1, 2, 3]`, `q = [1, 2, 3]`: the roots match (1 = 1), the left subtrees (2, 2) match, the right subtrees (3, 3) match, and all the leaf children are null pairs. Result: `true`.
- `p = [1, 2]`, `q = [1, null, 2]`: the roots match, but the left children are `2` vs `null`, so the result is `false`.

**Edge cases:** two empty trees give `true`. Same shape with one different value gives `false`.

#### 3. Complexity Analysis
- **Time Complexity:** O(min(n, m)). The comparison stops at the first mismatch. In the worst case (identical trees) it visits all n nodes.
- **Space Complexity:** O(min(h₁, h₂)) for the recursion stack.

<a id="problem-51"></a>

## 51. Subtree of Another Tree

**LeetCode:** [572. Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/)

[Back to Index](#index)

### Problem Description
Given the roots of two binary trees `root` and `subRoot`, return `true` if there is a subtree of `root` with the same structure and node values as `subRoot`, and `false` otherwise.

#### Example 1:
```text
Input: root = [3, 4, 5, 1, 2], subRoot = [4, 1, 2]
Output: true
```

#### Example 2:
```text
Input: root = [3, 4, 5, 1, 2, null, null, null, null, 0], subRoot = [4, 1, 2]
Output: false
Explanation: the node 4 in root has an extra descendant (0), so its subtree is not identical to subRoot.
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    public boolean isSubtree(TreeNode root, TreeNode subRoot) {
        if (root == null) {
            return false;
        }
        if (isSameTree(root, subRoot)) {
            return true;
        }
        return isSubtree(root.left, subRoot) || isSubtree(root.right, subRoot);
    }

    private boolean isSameTree(TreeNode p, TreeNode q) {
        if (p == null && q == null) return true;
        if (p == null || q == null || p.val != q.val) return false;
        return isSameTree(p.left, q.left) && isSameTree(p.right, q.right);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        TreeNode root = new TreeNode(3,
            new TreeNode(4, new TreeNode(1), new TreeNode(2)),
            new TreeNode(5)
        );
        TreeNode subRoot = new TreeNode(4, new TreeNode(1), new TreeNode(2));
        System.out.println(s.isSubtree(root, subRoot)); // Output: true (expected: true)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
`subRoot` is a subtree of `root` if **some node** in `root` is the root of a tree **identical** to `subRoot`, including all of that node's descendants.

**Approach:** visit every node of `root` (DFS). At each node, run the **Same Tree** check (problem 50) against `subRoot`. Return `true` as soon as any node matches.

**Faster alternative:** serialize both trees with null markers and leading delimiters (for example `",3,4,#,#,5,#,#"`). Then check whether the second string is a substring of the first, using KMP. This runs in O(m + n).

**Pattern:** DFS + a tree-equality check at each node.

#### 2. Algorithm Walkthrough
1. `isSubtree(root, subRoot)`:
   - If `root == null`, return `false`. There are no more nodes to try.
   - If `isSameTree(root, subRoot)`, return `true`.
   - Otherwise return `isSubtree(root.left, subRoot) || isSubtree(root.right, subRoot)`.
2. `isSameTree` is the same as in problem 50.

**Dry run:** `root = [3, 4, 5, 1, 2]`, `subRoot = [4, 1, 2]`
```text
root:       3            subRoot:   4
           / \                     / \
          4   5                   1   2
         / \
        1   2
```
| Node tried | isSameTree? | Reason |
|------------|-------------|--------|
| 3 | no | 3 ≠ 4 |
| 4 | **yes** | 4 = 4, 1 = 1, 2 = 2, and all children are null pairs |

Result: `true`. If node 2 had an extra child 0, the match at 4 would fail. Nodes 1, 2, 5 and 0 would not match either, so the result would be `false`.

#### 3. Complexity Analysis
- **Time Complexity:** O(m · n), where m = |root| and n = |subRoot|. In the worst case, every one of the m nodes starts an O(n) comparison. The serialization + KMP approach is O(m + n).
- **Space Complexity:** O(h_root + h_sub) for the nested recursion stacks.

<a id="problem-52"></a>

## 52. Lowest Common Ancestor of a Binary Search Tree

**LeetCode:** [235. Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/)

[Back to Index](#index)

### Problem Description
Given a binary search tree (BST) and two nodes `p` and `q`, find the lowest common ancestor (LCA) of `p` and `q`.

#### Example 1:
```text
Input: root = [6, 2, 8, 0, 4, 7, 9, null, null, 3, 5], p = 2, q = 8
Output: 6
```

#### Example 2:
```text
Input: root = [6, 2, 8, 0, 4, 7, 9, null, null, 3, 5], p = 2, q = 4
Output: 2
Explanation: a node can be its own ancestor.
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        TreeNode curr = root;
        while (curr != null) {
            if (p.val < curr.val && q.val < curr.val) {
                curr = curr.left;
            } else if (p.val > curr.val && q.val > curr.val) {
                curr = curr.right;
            } else {
                return curr;
            }
        }
        return null;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        TreeNode node0 = new TreeNode(0);
        TreeNode node3 = new TreeNode(3);
        TreeNode node5 = new TreeNode(5);
        TreeNode node4 = new TreeNode(4, node3, node5);
        TreeNode node2 = new TreeNode(2, node0, node4);
        TreeNode node7 = new TreeNode(7);
        TreeNode node9 = new TreeNode(9);
        TreeNode node8 = new TreeNode(8, node7, node9);
        TreeNode root = new TreeNode(6, node2, node8);

        TreeNode lca1 = s.lowestCommonAncestor(root, node2, node8);
        System.out.println(lca1.val); // Output: 6 (expected: 6)

        TreeNode lca2 = s.lowestCommonAncestor(root, node2, node4);
        System.out.println(lca2.val); // Output: 2 (expected: 2)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
In a **BST**, every value in a node's left subtree is smaller than the node, and every value in its right subtree is larger. Starting from the root:
- If **both** `p` and `q` are smaller than `curr`, both are in the left subtree, so the LCA is too.
- If **both** are larger, go right.
- Otherwise they **split** here (one on each side), or one of them **is** `curr`. Either way, `curr` is the lowest node that has both as descendants.

There is no need to search both subtrees, as a general binary tree would require. The BST order tells us which way to go at every step.

**Pattern:** BST-guided descent (iterative).

#### 2. Algorithm Walkthrough
1. `curr = root`.
2. While `curr != null`:
   - If `p.val < curr.val && q.val < curr.val`, `curr = curr.left`.
   - Else if `p.val > curr.val && q.val > curr.val`, `curr = curr.right`.
   - Else return `curr`. This is the split point.
3. Return `null`. This is unreachable when both nodes are in the tree.

**Dry run:** BST `[6, 2, 8, 0, 4, 7, 9, null, null, 3, 5]`
```text
          6
        /   \
       2     8
      / \   / \
     0   4 7   9
        / \
       3   5
```
| p, q | Path | Result |
|------|------|--------|
| 2, 8 | at 6: 2 < 6 < 8, a split | **6** |
| 2, 4 | at 6: both < 6, go left. At 2: p == curr | **2** |
| 3, 5 | 6 → 2 → at 4: 3 < 4 < 5, a split | **4** |

#### 3. Complexity Analysis
- **Time Complexity:** O(h). There is one step per level, so O(log n) when balanced and O(n) when skewed.
- **Space Complexity:** O(1). The loop is iterative. A recursive version would use O(h) stack.

<a id="problem-53"></a>

## 53. Binary Tree Level Order Traversal

**LeetCode:** [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)

[Back to Index](#index)

### Problem Description
Given the root of a binary tree, return the level order traversal of its nodes' values (i.e., from left to right, level by level).

#### Example 1:
```text
Input: root = [3, 9, 20, null, null, 15, 7]
Output: [[3], [9, 20], [15, 7]]
```

#### Example 2:
```text
Input: root = []
Output: []
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        if (root == null) {
            return result;
        }

        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);

        while (!queue.isEmpty()) {
            int levelSize = queue.size();
            List<Integer> currentLevel = new ArrayList<>(levelSize);
            for (int i = 0; i < levelSize; i++) {
                TreeNode curr = queue.poll();
                currentLevel.add(curr.val);
                if (curr.left != null) queue.offer(curr.left);
                if (curr.right != null) queue.offer(curr.right);
            }
            result.add(currentLevel);
        }
        return result;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        TreeNode root = new TreeNode(3,
            new TreeNode(9),
            new TreeNode(20, new TreeNode(15), new TreeNode(7))
        );
        System.out.println(s.levelOrder(root)); // Output: [[3], [9, 20], [15, 7]] (expected: [[3], [9, 20], [15, 7]])
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Level order means visiting the nodes **level by level, left to right**. That is **Breadth-First Search**, which processes nodes in the order they were discovered, so it uses a **queue** (first in, first out).

**Key insight:** the values must be grouped **per level**. At the start of each round, the queue holds **exactly one full level**. Saving `levelSize = queue.size()` before polling means exactly that many nodes are processed. Their children, which form the next level, are queued behind them and handled in the next round.

**Pattern:** BFS with a level-size snapshot.

#### 2. Algorithm Walkthrough
1. If `root == null`, return `[]`.
2. `queue.offer(root)`.
3. While the queue is not empty:
   - `levelSize = queue.size()`.
   - Repeat `levelSize` times: poll a node, add its value to `currentLevel`, and queue its non-null left child and then its right child.
   - Append `currentLevel` to `result`.
4. Return `result`.

**Dry run:** `[3, 9, 20, null, null, 15, 7]`

| Round | Queue at start | levelSize | currentLevel | Queue at end |
|-------|----------------|-----------|--------------|--------------|
| 1 | [3] | 1 | [3] | [9, 20] |
| 2 | [9, 20] | 2 | [9, 20] | [15, 7] |
| 3 | [15, 7] | 2 | [15, 7] | [] |

Result: `[[3], [9, 20], [15, 7]]`

**DFS alternative:** pass `depth` into the recursion and add the value to `result.get(depth)`, creating that list when it is first needed.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each node is added to the queue once and removed once.
- **Space Complexity:** O(w), where w is the maximum width of a level. For a complete tree the last level holds about n/2 nodes, so this is O(n). The output also stores n values.

<a id="problem-54"></a>

## 54. Binary Tree Right Side View

**LeetCode:** [199. Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/)

[Back to Index](#index)

### Problem Description
Given the root of a binary tree, imagine yourself standing on the right side of it; return the values of the nodes you can see ordered from top to bottom.

#### Example 1:
```text
Input: root = [1, 2, 3, null, 5, null, 4]
Output: [1, 3, 4]
```

#### Example 2:
```text
Input: root = [1, null, 3]
Output: [1, 3]
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    public List<Integer> rightSideView(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        if (root == null) {
            return result;
        }

        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);

        while (!queue.isEmpty()) {
            int size = queue.size();
            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();
                if (i == size - 1) {
                    result.add(node.val);
                }
                if (node.left != null) queue.offer(node.left);
                if (node.right != null) queue.offer(node.right);
            }
        }
        return result;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        // Tree: [1, 2, 3, null, 5, null, 4]
        TreeNode root = new TreeNode(1,
            new TreeNode(2, null, new TreeNode(5)),
            new TreeNode(3, null, new TreeNode(4))
        );
        System.out.println(s.rightSideView(root)); // Output: [1, 3, 4] (expected: [1, 3, 4])
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Looking from the right, you see **exactly one node per level: the rightmost one**. A tall node on the left can still be visible when the right side is shorter.

**Key insight:** run a level-order BFS (like problem 53). The **last node polled in each level** (`i == size - 1`) is the rightmost node of that level, so it is the visible one.

**DFS alternative:** visit the **right child first**. Record a node the first time its `depth` equals `result.size()` (a new level).

**Pattern:** BFS by level, keeping the last node of each level.

#### 2. Algorithm Walkthrough
1. If `root == null`, return `[]`.
2. Add `root` to the queue.
3. While the queue is not empty:
   - `size = queue.size()`.
   - For `i = 0 .. size-1`: poll `node`. If `i == size - 1`, add `node.val` to the result. Then queue its left and right children.
4. Return `result`.

**Dry run:** `[1, 2, 3, null, 5, null, 4]`
```text
       1
      / \
     2   3
      \   \
       5   4
```
| Level | Nodes (left → right) | Last node |
|-------|----------------------|-----------|
| 0 | 1 | **1** |
| 1 | 2, 3 | **3** |
| 2 | 5, 4 | **4** |

Result: `[1, 3, 4]`. If node 3 had no right child 4, level 2 would only contain 5, and 5 would be visible from the right.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Every node is added to and removed from the queue once.
- **Space Complexity:** O(w) for the queue, where w is the maximum level width (O(n) in the worst case). The DFS variant uses O(h).

<a id="problem-55"></a>

## 55. Count Good Nodes in Binary Tree

**LeetCode:** [1448. Count Good Nodes in Binary Tree](https://leetcode.com/problems/count-good-nodes-in-binary-tree/)

[Back to Index](#index)

### Problem Description
Given a binary tree root, a node X in the tree is named good if in the path from the root to X there are no nodes with a value greater than X. Return the number of good nodes in the binary tree.

#### Example 1:
```text
Input: root = [3, 1, 4, 3, null, 1, 5]
Output: 4
Explanation: the good nodes are the root 3, the 3 under 1, the 4, and the 5.
```

#### Example 2:
```text
Input: root = [3, 3, null, 4, 2]
Output: 3
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    public int goodNodes(TreeNode root) {
        return dfs(root, root.val);
    }

    private int dfs(TreeNode node, int maxVal) {
        if (node == null) {
            return 0;
        }
        int count = 0;
        if (node.val >= maxVal) {
            count = 1;
            maxVal = node.val;
        }
        count += dfs(node.left, maxVal);
        count += dfs(node.right, maxVal);
        return count;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        // Tree: [3, 1, 4, 3, null, 1, 5]
        TreeNode root = new TreeNode(3,
            new TreeNode(1, new TreeNode(3), null),
            new TreeNode(4, new TreeNode(1), new TreeNode(5))
        );
        System.out.println(s.goodNodes(root)); // Output: 4 (expected: 4)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A node is **good** if no node on the path from the root to it has a **greater** value. In other words, `node.val ≥ max(values on the root-to-node path)`.

**Key insight:** this depends only on the path **above** the node, so pass the **running maximum down** the DFS. Each node:
- Is good if `node.val >= maxVal`.
- Passes `max(maxVal, node.val)` to its children.
- Returns the number of good nodes in its subtree to its parent.

**Pattern:** Pre-order DFS carrying the path state downward.

#### 2. Algorithm Walkthrough
1. `goodNodes(root)` returns `dfs(root, root.val)`. The root is always good.
2. `dfs(node, maxVal)`:
   - If `null`, return 0.
   - If `node.val >= maxVal`, then `count = 1` and `maxVal = node.val`.
   - `count += dfs(left, maxVal) + dfs(right, maxVal)`.
   - Return `count`.

**Dry run:** `[3, 1, 4, 3, null, 1, 5]`
```text
        3
       / \
      1   4
     /   / \
    3   1   5
```
| Node (path) | maxVal coming in | Good? | maxVal passed down |
|-------------|------------------|-------|--------------------|
| 3 (root) | 3 | yes | 3 |
| 1 (3→1) | 3 | no | 3 |
| 3 (3→1→3) | 3 | **yes** (3 ≥ 3) | 3 |
| 4 (3→4) | 3 | yes | 4 |
| 1 (3→4→1) | 4 | no | 4 |
| 5 (3→4→5) | 4 | yes | 5 |

Result: **4** good nodes

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each node is visited once.
- **Space Complexity:** O(h) for the recursion stack.

<a id="problem-56"></a>

## 56. Validate Binary Search Tree

**LeetCode:** [98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/)

[Back to Index](#index)

### Problem Description
Given the root of a binary tree, determine if it is a valid binary search tree (BST). A valid BST requires that all nodes in the left subtree have values strictly less than the node's value, and all nodes in the right subtree have values strictly greater than the node's value, recursively for all subtrees.

#### Example 1:
```text
Input: root = validRoot
Output: true
```

#### Example 2:
```text
Input: root = invalidRoot
Output: false
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    public boolean isValidBST(TreeNode root) {
        return validate(root, null, null);
    }

    private boolean validate(TreeNode node, Long min, Long max) {
        if (node == null) {
            return true;
        }
        if ((min != null && node.val <= min) || (max != null && node.val >= max)) {
            return false;
        }
        return validate(node.left, min, (long) node.val) && validate(node.right, (long) node.val, max);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        TreeNode validRoot = new TreeNode(2, new TreeNode(1), new TreeNode(3));
        System.out.println(s.isValidBST(validRoot)); // Output: true (expected: true)

        TreeNode invalidRoot = new TreeNode(5,
            new TreeNode(1),
            new TreeNode(4, new TreeNode(3), new TreeNode(6))
        );
        System.out.println(s.isValidBST(invalidRoot)); // Output: false (expected: false)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Common mistake:** checking only `left.val < node.val < right.val` at each node. The BST rule applies to **whole subtrees**. Every node in the right subtree of `5` must be greater than `5`, not just its direct child.

**Key insight:** each node must lie inside an **open interval `(min, max)`** set by its ancestors:
- Going **left** keeps the same `min`, and the new upper bound becomes `node.val`.
- Going **right** keeps the same `max`, and the new lower bound becomes `node.val`.

The bounds are `Long` objects, where `null` means "no bound". This avoids two traps:
- Node values can be exactly `Integer.MIN_VALUE` or `Integer.MAX_VALUE`, so integer sentinels would wrongly reject them.
- A `Long` holds every `int`, so the comparison never overflows.

**Pattern:** DFS that passes the valid range down to each node.

#### 2. Algorithm Walkthrough
1. Call `validate(root, null, null)`.
2. `validate(node, min, max)`:
   - If `null`, return `true`.
   - If `node.val <= min` or `node.val >= max` (for the bounds that exist), return `false`. The comparison is strict because duplicates are not allowed.
   - Return `validate(left, min, node.val) && validate(right, node.val, max)`.

**Dry run:** `[5, 1, 4, null, null, 3, 6]`
```text
       5
      / \
     1   4
        / \
       3   6
```
| Node | Allowed range | Valid? |
|------|---------------|--------|
| 5 | (-∞, +∞) | yes |
| 1 | (-∞, 5) | yes |
| 4 | (5, +∞) | **no**, 4 ≤ 5 |

Result: `false`. The tree `[2, 1, 3]` passes every check, so the result is `true`.

**Alternative:** an in-order traversal of a valid BST is **strictly increasing**. Track the previous value and fail on any value that is not larger.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each node is checked once, and the check stops at the first violation.
- **Space Complexity:** O(h) for the recursion stack.

<a id="problem-57"></a>

## 57. Kth Smallest Element in a BST

**LeetCode:** [230. Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/)

[Back to Index](#index)

### Problem Description
Given the root of a binary search tree, and an integer `k`, return the `k`th smallest value (1-indexed) of all the values of the nodes in the tree.

#### Example 1:
```text
Input: root = [3, 1, 4, null, 2], k = 1
Output: 1
```

#### Example 2:
```text
Input: root = [5, 3, 6, 2, 4, null, null, 1], k = 3
Output: 3
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    private int count = 0;
    private int result = -1;

    public int kthSmallest(TreeNode root, int k) {
        count = 0;
        result = -1;
        inorder(root, k);
        return result;
    }

    private void inorder(TreeNode node, int k) {
        if (node == null || count >= k) {
            return;
        }
        inorder(node.left, k);
        count++;
        if (count == k) {
            result = node.val;
            return;
        }
        inorder(node.right, k);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        // Tree: [3, 1, 4, null, 2], k = 1
        TreeNode root = new TreeNode(3,
            new TreeNode(1, null, new TreeNode(2)),
            new TreeNode(4)
        );
        System.out.println(s.kthSmallest(root, 1)); // Output: 1 (expected: 1)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
An **in-order traversal** of a BST (left, node, right) visits the values in **ascending order**. So the k-th node visited in order is the k-th smallest value.

**Brute force:** collect the entire in-order traversal into a list and return `list.get(k-1)`. This is O(n) time and O(n) space.

**Key insight:** count nodes **during** the traversal and **stop as soon as the k-th one is reached**. There is no need to store the values or to visit the rest of the tree.

**Pattern:** In-order DFS with an early exit.

#### 2. Algorithm Walkthrough
1. Reset `count = 0` and `result = -1`, then call `inorder(root, k)`.
2. `inorder(node, k)`:
   - If `node == null` or `count >= k`, return. This prunes the search once the answer is found.
   - `inorder(node.left, k)`.
   - `count++`. If `count == k`, set `result = node.val` and return.
   - `inorder(node.right, k)`.
3. Return `result`.

**Dry run:** `[5, 3, 6, 2, 4, null, null, 1]`, `k = 3`
```text
          5
         / \
        3   6
       / \
      2   4
     /
    1
```
In-order visits 1 (count 1), 2 (count 2), then **3 (count 3 = k)**. The result is **3**. Nodes 4, 5 and 6 are never visited.

**Iterative alternative:** use an explicit stack. Push left children, pop one node, decrement k, and return when k reaches 0. This version handles the follow-up about frequent queries more easily, and augmenting each node with its subtree size makes each query O(h).

#### 3. Complexity Analysis
- **Time Complexity:** O(h + k). The traversal goes down about h nodes to reach the minimum, then visits k nodes in order.
- **Space Complexity:** O(h) for the recursion stack.

<a id="problem-58"></a>

## 58. Construct Binary Tree from Preorder and Inorder Traversal

**LeetCode:** [105. Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)

[Back to Index](#index)

### Problem Description
Given two integer arrays `preorder` and `inorder` where `preorder` is the preorder traversal of a binary tree and `inorder` is the inorder traversal of the same tree, construct and return the binary tree.

#### Example 1:
```text
Input: preorder = [3, 9, 20, 15, 7], inorder = [9, 3, 15, 20, 7]
Output: [3, 9, 20, null, null, 15, 7]
```

#### Example 2:
```text
Input: preorder = [-1], inorder = [-1]
Output: [-1]
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    private int preorderIndex = 0;
    private Map<Integer, Integer> inorderIndexMap;

    public TreeNode buildTree(int[] preorder, int[] inorder) {
        preorderIndex = 0;
        inorderIndexMap = new HashMap<>();
        for (int i = 0; i < inorder.length; i++) {
            inorderIndexMap.put(inorder[i], i);
        }
        return build(preorder, 0, inorder.length - 1);
    }

    private TreeNode build(int[] preorder, int left, int right) {
        if (left > right) {
            return null;
        }
        int rootVal = preorder[preorderIndex++];
        TreeNode root = new TreeNode(rootVal);
        int mid = inorderIndexMap.get(rootVal);

        root.left = build(preorder, left, mid - 1);
        root.right = build(preorder, mid + 1, right);
        return root;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] preorder = {3, 9, 20, 15, 7};
        int[] inorder = {9, 3, 15, 20, 7};
        TreeNode root = s.buildTree(preorder, inorder);
        System.out.println(root.val + " left:" + root.left.val + " right:" + root.right.val); // Output: 3 left:9 right:20 (expected: 3 left:9 right:20)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Two facts about the traversals make the tree recoverable:
- **Preorder** (root, left, right): the **first** element is the root of the current subtree.
- **Inorder** (left, root, right): everything **to the left** of the root's position is in the left subtree, and everything **to the right** is in the right subtree.

**Key insight:** take roots from preorder one at a time. Find each root's position in inorder to split the remaining range into its left and right subtrees, then recurse.

Two details make this O(n):
- A **HashMap from value to inorder index** finds the root's position in O(1) instead of an O(n) scan. Values are unique.
- A **single global `preorderIndex`**. Preorder visits the root, then the whole left subtree, then the right subtree, which is the same order the recursion builds them. So the next unused preorder element is always the next root.

**Pattern:** Divide and conquer on the inorder range + index map.

#### 2. Algorithm Walkthrough
1. Build `inorderIndexMap` (value → index), and set `preorderIndex = 0`.
2. `build(left, right)` builds the subtree from the inorder range `[left, right]`:
   - If `left > right`, return `null` (empty range).
   - `rootVal = preorder[preorderIndex++]`, and `mid = inorderIndexMap.get(rootVal)`.
   - `root.left = build(left, mid - 1)`. This **must be built first**, to match the preorder order.
   - `root.right = build(mid + 1, right)`.
   - Return `root`.

**Dry run:** `preorder = [3, 9, 20, 15, 7]`, `inorder = [9, 3, 15, 20, 7]`

| Call (inorder range) | Root from preorder | mid | Left range | Right range |
|----------------------|--------------------|-----|------------|-------------|
| [0, 4] | 3 | 1 | [0, 0] | [2, 4] |
| [0, 0] | 9 | 0 | empty | empty |
| [2, 4] | 20 | 3 | [2, 2] | [4, 4] |
| [2, 2] | 15 | 2 | empty | empty |
| [4, 4] | 7 | 4 | empty | empty |

Result:
```text
    3
   / \
  9   20
     /  \
    15   7
```

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Building the map is O(n), and each node is created once with an O(1) lookup. Scanning inorder for every root would make it O(n²).
- **Space Complexity:** O(n) for the map, plus O(h) for the recursion stack.

<a id="problem-59"></a>

## 59. Binary Tree Maximum Path Sum

**LeetCode:** [124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)

[Back to Index](#index)

### Problem Description
A path in a binary tree is a sequence of nodes where each pair of adjacent nodes has an edge connecting them. Return the maximum path sum of any non-empty path in the tree.

#### Example 1:
```text
Input: root = [-10, 9, 20, null, null, 15, 7]
Output: 42
Explanation: the best path is 15 -> 20 -> 7, with sum 15 + 20 + 7 = 42.
```

#### Example 2:
```text
Input: root = [1, 2, 3]
Output: 6
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    private int maxSum = Integer.MIN_VALUE;

    public int maxPathSum(TreeNode root) {
        maxSum = Integer.MIN_VALUE;
        gainFromSubtree(root);
        return maxSum;
    }

    private int gainFromSubtree(TreeNode node) {
        if (node == null) {
            return 0;
        }
        // Discard negative paths by taking max with 0
        int leftGain = Math.max(0, gainFromSubtree(node.left));
        int rightGain = Math.max(0, gainFromSubtree(node.right));

        // Path passing through this node as highest point
        int priceNewPath = node.val + leftGain + rightGain;
        maxSum = Math.max(maxSum, priceNewPath);

        // For parent node, return max single branch gain
        return node.val + Math.max(leftGain, rightGain);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        // Tree: [-10, 9, 20, null, null, 15, 7]
        TreeNode root = new TreeNode(-10,
            new TreeNode(9),
            new TreeNode(20, new TreeNode(15), new TreeNode(7))
        );
        System.out.println(s.maxPathSum(root)); // Output: 42 (expected: 42)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A **path** can start and end at **any** nodes, but it cannot branch. Every path has one **highest node** where it turns: it comes up from at most one child and goes down into at most one other child.

**Key insight:** at each node, two different values are needed:
1. **The best path that turns here:** `node.val + leftGain + rightGain`. This is a candidate for the global answer.
2. **The best path going upward through this node:** `node.val + max(leftGain, rightGain)`. A path continuing to the parent can only use **one** branch, so this is what the node returns.

**Ignore negative branches:** `max(0, childGain)`. Leaving out a branch with a negative sum always makes the path better.

The global maximum starts at `Integer.MIN_VALUE`, not 0, because a tree of only negative values must return its largest single value.

**Pattern:** Post-order DFS that returns the single-branch gain and updates a global maximum.

#### 2. Algorithm Walkthrough
1. `maxSum = Integer.MIN_VALUE`, then call `gainFromSubtree(root)`.
2. `gainFromSubtree(node)`:
   - If `null`, return 0.
   - `leftGain = max(0, gain(left))`, `rightGain = max(0, gain(right))`.
   - `maxSum = max(maxSum, node.val + leftGain + rightGain)`.
   - Return `node.val + max(leftGain, rightGain)`.
3. Return `maxSum`.

**Dry run:** `[-10, 9, 20, null, null, 15, 7]`
```text
      -10
      /  \
     9    20
         /  \
        15   7
```
| Node | leftGain | rightGain | Path that turns here | maxSum | Returns |
|------|----------|-----------|----------------------|--------|---------|
| 9 | 0 | 0 | 9 | 9 | 9 |
| 15 | 0 | 0 | 15 | 15 | 15 |
| 7 | 0 | 0 | 7 | 15 | 7 |
| 20 | 15 | 7 | **42** | 42 | 35 |
| -10 | 9 | 35 | 34 | 42 | 25 |

Result: **42** (`15 → 20 → 7`)

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There is one post-order visit per node.
- **Space Complexity:** O(h) for the recursion stack.

<a id="problem-60"></a>

## 60. Serialize and Deserialize Binary Tree

**LeetCode:** [297. Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/)

[Back to Index](#index)

### Problem Description
Design an algorithm to serialize a binary tree into a string and deserialize that string back into the original binary tree structure.

#### Example 1:
```text
Input: root = [1, 2, 3, null, null, 4, 5]
Output: [1, 2, 3, null, null, 4, 5]
Explanation: serialize() produces "1,2,N,N,3,4,N,N,5,N,N," and deserialize() rebuilds the same tree.
```

#### Example 2:
```text
Input: root = []
Output: []
```

#### Constraints:
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

### Solution
```java
import java.util.*;

class Solution {
    static class TreeNode {
        int val;
        TreeNode left, right;
        TreeNode(int val) { this.val = val; }
        TreeNode(int val, TreeNode left, TreeNode right) {
            this.val = val;
            this.left = left;
            this.right = right;
        }
    }

    // Encodes a tree to a single string.
    public String serialize(TreeNode root) {
        StringBuilder sb = new StringBuilder();
        serializeHelper(root, sb);
        return sb.toString();
    }

    private void serializeHelper(TreeNode node, StringBuilder sb) {
        if (node == null) {
            sb.append("N,");
            return;
        }
        sb.append(node.val).append(",");
        serializeHelper(node.left, sb);
        serializeHelper(node.right, sb);
    }

    // Decodes your encoded data to tree.
    public TreeNode deserialize(String data) {
        Queue<String> nodes = new LinkedList<>(Arrays.asList(data.split(",")));
        return deserializeHelper(nodes);
    }

    private TreeNode deserializeHelper(Queue<String> nodes) {
        String val = nodes.poll();
        if (val == null || val.equals("N")) {
            return null;
        }
        TreeNode node = new TreeNode(Integer.parseInt(val));
        node.left = deserializeHelper(nodes);
        node.right = deserializeHelper(nodes);
        return node;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        // Tree: [1, 2, 3, null, null, 4, 5]
        TreeNode root = new TreeNode(1,
            new TreeNode(2),
            new TreeNode(3, new TreeNode(4), new TreeNode(5))
        );
        String serialized = s.serialize(root);
        System.out.println("Serialized: " + serialized); // Output: Serialized: 1,2,N,N,3,4,N,N,5,N,N,
        TreeNode deserialized = s.deserialize(serialized);
        System.out.println("Deserialized root: " + deserialized.val + " left:" + deserialized.left.val + " right:" + deserialized.right.val); // Output: Deserialized root: 1 left:2 right:3 (expected: Deserialized root: 1 left:2 right:3)
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A traversal on its own cannot rebuild a tree. Many trees share the same preorder sequence. Adding **explicit null markers** fixes this: a **preorder sequence with nulls** describes exactly one tree, because each `N` marks precisely where a subtree ends.

**Key insight:** serialize and deserialize with **the same preorder recursion**:
- **Serialize:** write the node's value, then serialize the left subtree, then the right. Write `N` for `null`.
- **Deserialize:** read tokens in order from a queue. The first token is the root, then recursively build the left subtree (which reads exactly the tokens it needs), then the right.

**Pattern:** Preorder DFS with null markers (BFS with null markers also works).

#### 2. Algorithm Walkthrough
**`serialize(root)`:**
1. `helper(node)`: if it is `null`, append `"N,"`. Otherwise append `val + ","`, then `helper(left)` and `helper(right)`.

**`deserialize(data)`:**
1. Split on `,` into a `Queue<String>`. Java's `split` drops the trailing empty string after the final comma.
2. `helper()`: poll a token. If it is `"N"` (or the queue is empty), return `null`. Otherwise create a node, then `node.left = helper()` and `node.right = helper()`.

**Dry run:** `[1, 2, 3, null, null, 4, 5]`
```text
      1
     / \
    2   3
       / \
      4   5
```
- Serialize: `"1,2,N,N,3,4,N,N,5,N,N,"`
- Deserialize, reading tokens in order:

| Token | Action |
|-------|--------|
| 1 | create root 1, then build left |
| 2 | create 2 as 1.left |
| N, N | 2 has no children, so return to 1 and build right |
| 3 | create 3 as 1.right |
| 4 | create 4 as 3.left |
| N, N | 4 is a leaf |
| 5 | create 5 as 3.right |
| N, N | 5 is a leaf. Done |

The rebuilt tree is the same as the original.

#### 3. Complexity Analysis
- **Time Complexity:** O(n) for both directions. Each node and each null marker is written or read once.
- **Space Complexity:** O(n) for the string or queue (about 2n+1 tokens), plus O(h) for the recursion stack.

<a id="cat-tries"></a>

# Tries

<a id="problem-61"></a>

## 61. Implement Trie (Prefix Tree)

**LeetCode:** [208. Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/)

[Back to Index](#index)

### Problem Description
Implement a trie (prefix tree) data structure with `insert`, `search`, and `startsWith` methods for lowercase English letters.

#### Example 1:
```text
Input: ["Trie", "insert", "search", "search", "startsWith", "insert", "search"]
       [[], ["apple"], ["apple"], ["app"], ["app"], ["app"], ["app"]]
Output: [null, null, true, false, true, null, true]
Explanation: "app" is only a prefix until it is inserted as a word.
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    static class Trie {
        private final TrieNode root;

        private static class TrieNode {
            TrieNode[] children = new TrieNode[26];
            boolean isEndOfWord = false;
        }

        public Trie() {
            root = new TrieNode();
        }

        public void insert(String word) {
            TrieNode node = root;
            for (char c : word.toCharArray()) {
                int index = c - 'a';
                if (node.children[index] == null) {
                    node.children[index] = new TrieNode();
                }
                node = node.children[index];
            }
            node.isEndOfWord = true;
        }

        public boolean search(String word) {
            TrieNode node = findNode(word);
            return node != null && node.isEndOfWord;
        }

        public boolean startsWith(String prefix) {
            return findNode(prefix) != null;
        }

        private TrieNode findNode(String prefix) {
            TrieNode node = root;
            for (char c : prefix.toCharArray()) {
                int index = c - 'a';
                if (node.children[index] == null) {
                    return null;
                }
                node = node.children[index];
            }
            return node;
        }
    }

    public static void main(String[] args) {
        Trie trie = new Trie();
        trie.insert("apple");
        System.out.println(trie.search("apple"));   // true
        System.out.println(trie.search("app"));     // false
        System.out.println(trie.startsWith("app")); // true
        trie.insert("app");
        System.out.println(trie.search("app"));     // true
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A **Trie** stores strings **character by character along tree paths**. Words that share a prefix share the nodes for that prefix. Each node has:
- `children[26]`: one slot per lowercase letter, giving O(1) access to the next character.
- `isEndOfWord`: whether a complete word **ends** at this node.

`isEndOfWord` is what separates the **word** `"app"` from a **prefix** of `"apple"`. Both reach the same node, but only an inserted word marks it.

**Why not a HashSet?** A set answers `search` in O(L), but `startsWith` would have to scan every word. In a trie, both operations follow a single path of length L.

**Pattern:** Trie (prefix tree).

#### 2. Algorithm Walkthrough
- **`insert(word)`:** start at `root`. For each character, create the child if it is missing, then move to it. Mark `isEndOfWord = true` at the last node.
- **`findNode(prefix)`** (shared helper): follow the path. Return `null` as soon as a child is missing. Otherwise return the last node.
- **`search(word)`:** `findNode(word) != null && node.isEndOfWord`.
- **`startsWith(prefix)`:** `findNode(prefix) != null`.

**Dry run:**

| Operation | Path / check | Result |
|-----------|--------------|--------|
| insert("apple") | create a→p→p→l→e, mark e | |
| search("apple") | path exists, e is marked | **true** |
| search("app") | path exists, but the second p is not marked | **false** |
| startsWith("app") | path exists | **true** |
| insert("app") | reuse a→p→p, mark the second p | |
| search("app") | marked now | **true** |

#### 3. Complexity Analysis
- **Time Complexity:** O(L) per operation, where L is the length of the word or prefix. There is one array step per character.
- **Space Complexity:** O(N · 26) in the worst case, where N is the total number of inserted characters. Each new node allocates 26 child slots. Shared prefixes reduce the real usage. A `HashMap` for children saves memory on sparse tries.

<a id="problem-62"></a>

## 62. Design Add and Search Words Data Structure

**LeetCode:** [211. Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/)

[Back to Index](#index)

### Problem Description
Design a data structure that supports adding new words and finding if a string matches any previously added string, supporting the wildcard character `.` which matches any letter.

#### Example 1:
```text
Input: ["WordDictionary", "addWord", "addWord", "addWord", "search", "search", "search", "search"]
       [[], ["bad"], ["dad"], ["mad"], ["pad"], ["bad"], [".ad"], ["b.."]]
Output: [null, null, null, null, false, true, true, true]
Explanation: "." matches any single letter.
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    static class WordDictionary {
        private static class TrieNode {
            TrieNode[] children = new TrieNode[26];
            boolean isEndOfWord = false;
        }

        private final TrieNode root;

        public WordDictionary() {
            root = new TrieNode();
        }

        public void addWord(String word) {
            TrieNode node = root;
            for (char c : word.toCharArray()) {
                int index = c - 'a';
                if (node.children[index] == null) {
                    node.children[index] = new TrieNode();
                }
                node = node.children[index];
            }
            node.isEndOfWord = true;
        }

        public boolean search(String word) {
            return searchInNode(word, 0, root);
        }

        private boolean searchInNode(String word, int index, TrieNode curr) {
            if (curr == null) {
                return false;
            }
            if (index == word.length()) {
                return curr.isEndOfWord;
            }

            char c = word.charAt(index);
            if (c == '.') {
                for (TrieNode child : curr.children) {
                    if (child != null && searchInNode(word, index + 1, child)) {
                        return true;
                    }
                }
                return false;
            } else {
                int childIndex = c - 'a';
                return searchInNode(word, index + 1, curr.children[childIndex]);
            }
        }
    }

    public static void main(String[] args) {
        WordDictionary wd = new WordDictionary();
        wd.addWord("bad");
        wd.addWord("dad");
        wd.addWord("mad");
        System.out.println(wd.search("pad")); // false
        System.out.println(wd.search("bad")); // true
        System.out.println(wd.search(".ad")); // true
        System.out.println(wd.search("b..")); // true
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
This is a Trie (see problem 61) with one extra feature: in `search`, the wildcard `'.'` **matches any single letter**.

**Key insight:** a normal character leads to **at most one** child, so the search follows a single path. A `'.'` means **any** child could be the right one, so the search must **branch** with DFS and **try each non-null child**, returning `true` as soon as one branch succeeds. Backtracking happens through recursion.

**Pattern:** Trie + DFS for wildcard matching.

#### 2. Algorithm Walkthrough
- **`addWord`:** a standard trie insert.
- **`searchInNode(word, index, curr)`:**
  1. If `curr == null`, the path does not exist, so return `false`.
  2. If `index == word.length()`, return `curr.isEndOfWord`.
  3. If `word[index] == '.'`, recurse into every non-null child with `index + 1`. Return `true` on the first success, or `false` if none succeeds.
  4. Otherwise, recurse into `children[c - 'a']`. Passing a possibly-null child is safe, because step 1 handles it.

**Dry run:** `addWord("bad")`, `addWord("dad")`, `addWord("mad")`

| search | Exploration | Result |
|--------|-------------|--------|
| "pad" | no `p` child at the root | **false** |
| "bad" | b → a → d, marked | **true** |
| ".ad" | try b: a → d ✔, success | **true** |
| "b.." | b, then `.` tries a, then `.` tries d ✔ | **true** |
| "b.d." | b → a → d, then `.` finds no children | **false** |

#### 3. Complexity Analysis
- **Time Complexity:**
  - `addWord`: O(L).
  - `search`: O(L) without dots. In the worst case (all dots) it is O(26^L), bounded by the number of trie nodes at depth ≤ L. In practice that is O(total trie nodes).
- **Space Complexity:** O(N · 26) for the trie, plus O(L) recursion depth for `search`.

<a id="problem-63"></a>

## 63. Word Search II

**LeetCode:** [212. Word Search II](https://leetcode.com/problems/word-search-ii/)

[Back to Index](#index)

### Problem Description
Given an `m x n` board of characters and a list of strings `words`, return all words on the board where words must be constructed from letters of sequentially adjacent cells (horizontally or vertically neighboring).

#### Example 1:
```text
Input: board = [["o","a","a","n"],
         ["e","t","a","e"],
         ["i","h","k","r"],
         ["i","f","l","v"]],
       words = ["oath", "pea", "eat", "rain"]
Output: ["oath", "eat"]
```

#### Example 2:
```text
Input: board = [["a","b"],
         ["c","d"]],
       words = ["abcb"]
Output: []
```

#### Constraints:
- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 200`

### Solution
```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    private static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        String word = null; // Stores word directly at leaf to avoid string building
    }

    public List<String> findWords(char[][] board, String[] words) {
        TrieNode root = new TrieNode();
        for (String w : words) {
            TrieNode node = root;
            for (char c : w.toCharArray()) {
                int index = c - 'a';
                if (node.children[index] == null) {
                    node.children[index] = new TrieNode();
                }
                node = node.children[index];
            }
            node.word = w;
        }

        List<String> result = new ArrayList<>();
        int rows = board.length, cols = board[0].length;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                dfs(board, r, c, root, result);
            }
        }

        return result;
    }

    private void dfs(char[][] board, int r, int c, TrieNode node, List<String> result) {
        if (r < 0 || r >= board.length || c < 0 || c >= board[0].length) {
            return;
        }

        char ch = board[r][c];
        if (ch == '#' || node.children[ch - 'a'] == null) {
            return;
        }

        node = node.children[ch - 'a'];
        if (node.word != null) {
            result.add(node.word);
            node.word = null; // Deduplicate so the word is added only once
        }

        board[r][c] = '#'; // Mark cell as visited

        dfs(board, r + 1, c, node, result);
        dfs(board, r - 1, c, node, result);
        dfs(board, r, c + 1, node, result);
        dfs(board, r, c - 1, node, result);

        board[r][c] = ch; // Backtrack
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        char[][] board = {
            {'o', 'a', 'a', 'n'},
            {'e', 't', 'a', 'e'},
            {'i', 'h', 'k', 'r'},
            {'i', 'f', 'l', 'v'}
        };
        String[] words = {"oath", "pea", "eat", "rain"};
        System.out.println(s.findWords(board, words)); // [oath, eat]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force:** run the single-word **Word Search** DFS (problem 76) once for each word. That is O(W · M · N · 4^L), and it repeats the same board exploration for words that share prefixes.

**Key insight:** put **all the words into a Trie** and run **one DFS from each cell**, moving down the trie as the path moves across the board:
- When the board path stops matching any prefix (there is no trie child for that letter), **prune** right away.
- When a trie node holds a complete `word`, record it.

All words are searched at the same time, and prefixes are shared.

**Optimizations in the code:**
- Each trie node stores the **whole `word`** at its terminal node, so the path never needs to be rebuilt into a string.
- `node.word = null` after a word is found, so **each word is reported once**.
- Cells are marked visited by changing them to `'#'` in place and restored afterwards. This avoids a separate visited array.

**Pattern:** Trie + grid DFS backtracking.

#### 2. Algorithm Walkthrough
1. Build a trie from `words`, storing `node.word = w` at each terminal node.
2. For each cell `(r, c)`, call `dfs(r, c, root)`.
3. `dfs(r, c, node)`:
   - Return if the cell is out of bounds, already visited (`'#'`), or has no matching trie child.
   - `node = node.children[ch]`. If `node.word != null`, add it to `result` and set it to `null`.
   - Mark `board[r][c] = '#'`, recurse in 4 directions, then **restore** `board[r][c] = ch`.

**Dry run:** `words = ["oath", "pea", "eat", "rain"]`
```text
o a a n
e t a e
i h k r
i f l v
```
- Starting at (0,0) `'o'`: o → a(0,1) → t(1,1) → h(2,1), which completes **"oath"**.
- Starting at (1,3) `'e'`: e → a(1,2) → t(1,1), which completes **"eat"**.
- "pea": there is no `'p'` on the board, so the root's `p` child is never followed.
- "rain": r(2,3) → no neighbouring `'a'`, so the search is pruned.

Result: `["oath", "eat"]`

**Further optimization:** remove trie nodes that have no children left after their word is found. Later searches then skip those dead branches.

#### 3. Complexity Analysis
- **Time Complexity:** O(M · N · 4 · 3^(L-1)), where L is the maximum word length. Each cell starts a DFS. The first step has 4 directions, and each later step has at most 3, because it cannot go back. Trie pruning makes the real cost much lower. Building the trie is O(total characters in `words`).
- **Space Complexity:** O(total characters in `words`) for the trie, plus O(L) recursion depth.

<a id="cat-heap-priority-queue"></a>

# Heap / Priority Queue

<a id="problem-64"></a>

## 64. Kth Largest Element in a Stream

**LeetCode:** [703. Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/)

[Back to Index](#index)

### Problem Description
Design a class to find the `k`th largest element in a stream.

#### Example 1:
```text
Input: ["KthLargest", "add", "add", "add", "add", "add"]
       [[3, [4, 5, 8, 2]], [3], [5], [10], [9], [4]]
Output: [null, 4, 5, 5, 8, 8]
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `1 <= k <= nums.length`

### Solution
```java
import java.util.PriorityQueue;

class Solution {
    static class KthLargest {
        private final PriorityQueue<Integer> minHeap;
        private final int k;

        public KthLargest(int k, int[] nums) {
            this.k = k;
            this.minHeap = new PriorityQueue<>(k);
            for (int num : nums) {
                add(num);
            }
        }

        public int add(int val) {
            minHeap.offer(val);
            if (minHeap.size() > k) {
                minHeap.poll();
            }
            return minHeap.peek();
        }
    }

    public static void main(String[] args) {
        KthLargest kthLargest = new KthLargest(3, new int[]{4, 5, 8, 2});
        System.out.println(kthLargest.add(3));  // 4
        System.out.println(kthLargest.add(5));  // 5
        System.out.println(kthLargest.add(10)); // 5
        System.out.println(kthLargest.add(9));  // 8
        System.out.println(kthLargest.add(4));  // 8
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
After every `add`, the **k-th largest** value seen so far must be returned.

**Brute force:** keep a sorted list and insert into it. Each insert is O(n).

**Key insight:** only the **k largest** values matter. Keep them in a **min-heap of size k**. The **smallest** of those k values, which is the heap's root, is exactly the k-th largest overall. A new value smaller than the root can never be among the k largest. Pushing it and then popping the root gets rid of it right away.

**Pattern:** Size-k min-heap for "top k" in a stream.

#### 2. Algorithm Walkthrough
1. **Constructor:** store `k` and call `add(num)` for each initial number. This fills the heap and trims it to size k.
2. **`add(val)`:**
   - `minHeap.offer(val)`.
   - If `size > k`, `poll()` to remove the smallest.
   - Return `minHeap.peek()`.

**Dry run:** `k = 3`, `nums = [4, 5, 8, 2]`. After the constructor, the heap is `{4, 5, 8}` (2 was pushed and then popped).

| add | Heap after push | Popped | Heap | Returns |
|-----|-----------------|--------|------|---------|
| 3 | {3, 4, 5, 8} | 3 | {4, 5, 8} | **4** |
| 5 | {4, 5, 5, 8} | 4 | {5, 5, 8} | **5** |
| 10 | {5, 5, 8, 10} | 5 | {5, 8, 10} | **5** |
| 9 | {5, 8, 9, 10} | 5 | {8, 9, 10} | **8** |
| 4 | {4, 8, 9, 10} | 4 | {8, 9, 10} | **8** |

#### 3. Complexity Analysis
- **Time Complexity:**
  - Constructor: O(n log k).
  - `add`: O(log k). One offer and at most one poll on a heap of size ≤ k+1.
- **Space Complexity:** O(k). The heap never holds more than k+1 elements.

<a id="problem-65"></a>

## 65. Last Stone Weight

**LeetCode:** [1046. Last Stone Weight](https://leetcode.com/problems/last-stone-weight/)

[Back to Index](#index)

### Problem Description
You are given an array of integers `stones` where `stones[i]` is the weight of the `i`th stone. Each turn, the two heaviest stones `x` and `y` (`x <= y`) are smashed together. If `x == y`, both stones are destroyed. If `x != y`, stone `x` is destroyed and stone `y` has new weight `y - x`. Return the weight of the last remaining stone, or 0 if none remain.

#### Example 1:
```text
Input: stones = [2, 7, 4, 1, 8, 1]
Output: 1
```

#### Example 2:
```text
Input: stones = [1]
Output: 1
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Collections;
import java.util.PriorityQueue;

class Solution {
    public int lastStoneWeight(int[] stones) {
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
        for (int stone : stones) {
            maxHeap.offer(stone);
        }

        while (maxHeap.size() > 1) {
            int y = maxHeap.poll();
            int x = maxHeap.poll();
            if (y != x) {
                maxHeap.offer(y - x);
            }
        }

        return maxHeap.isEmpty() ? 0 : maxHeap.peek();
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.lastStoneWeight(new int[]{2, 7, 4, 1, 8, 1})); // 1
        System.out.println(s.lastStoneWeight(new int[]{1}));                // 1
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Each turn, the **two heaviest** stones are smashed together. If their weights differ, a stone weighing the **difference** goes back into the pile.

**Brute force:** sort the stones before every turn, which is O(n² log n).

**Key insight:** the operation needed over and over is "remove the two largest, maybe add one back". A **max-heap** does each of those in O(log n). Java's `PriorityQueue` is a min-heap by default, so `Collections.reverseOrder()` turns it into a max-heap.

**Pattern:** Max-heap simulation.

#### 2. Algorithm Walkthrough
1. Push all the stones into the max-heap.
2. While `size > 1`:
   - `y = poll()` (heaviest) and `x = poll()` (second heaviest).
   - If `y != x`, `offer(y - x)`. If they are equal, both are destroyed.
3. Return `peek()` if a stone remains, otherwise 0.

**Dry run:** `stones = [2, 7, 4, 1, 8, 1]`

| Heap (sorted descending) | y, x | Pushed back |
|--------------------------|------|-------------|
| [8, 7, 4, 2, 1, 1] | 8, 7 | 1 |
| [4, 2, 1, 1, 1] | 4, 2 | 2 |
| [2, 1, 1, 1] | 2, 1 | 1 |
| [1, 1, 1] | 1, 1 | - (equal, both destroyed) |
| [1] | stop | |

Result: **1**

#### 3. Complexity Analysis
- **Time Complexity:** O(n log n). Building the heap with n offers is O(n log n). There are at most n-1 smash rounds, each costing O(log n).
- **Space Complexity:** O(n) for the heap.

<a id="problem-66"></a>

## 66. K Closest Points to Origin

**LeetCode:** [973. K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/)

[Back to Index](#index)

### Problem Description
Given an array of points where `points[i] = [xi, yi]` represents a point on the X-Y plane and an integer `k`, return the `k` closest points to the origin `(0, 0)`.

#### Example 1:
```text
Input: points = [[1, 3], [-2, 2]], k = 1
Output: [[-2, 2]]
Explanation: the squared distances are 10 and 8, so [-2, 2] is closer.
```

#### Example 2:
```text
Input: points = [[3, 3], [5, -1], [-2, 4]], k = 2
Output: [[3, 3], [-2, 4]]
Explanation: any order is accepted. The code prints [[-2, 4], [3, 3]].
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Arrays;
import java.util.PriorityQueue;

class Solution {
    public int[][] kClosest(int[][] points, int k) {
        // Max-heap storing points by Euclidean distance squared descending
        PriorityQueue<int[]> maxHeap = new PriorityQueue<>(
            (a, b) -> Integer.compare(b[0] * b[0] + b[1] * b[1], a[0] * a[0] + a[1] * a[1])
        );

        for (int[] point : points) {
            maxHeap.offer(point);
            if (maxHeap.size() > k) {
                maxHeap.poll();
            }
        }

        int[][] result = new int[k][2];
        for (int i = 0; i < k; i++) {
            result[i] = maxHeap.poll();
        }
        return result;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] pts1 = {{1, 3}, {-2, 2}};
        System.out.println(Arrays.deepToString(s.kClosest(pts1, 1))); // [[-2, 2]]

        int[][] pts2 = {{3, 3}, {5, -1}, {-2, 4}};
        System.out.println(Arrays.deepToString(s.kClosest(pts2, 2))); // [[3, 3], [-2, 4]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to return the k points closest to `(0, 0)`. Comparing **squared distances** `x² + y²` gives the same order as real distances, without slow `sqrt` calls or floating-point error.

**Brute force:** sort all the points by distance, which is O(n log n).

**Key insight:** keep a **max-heap of size k**, ordered by distance. The root is the **farthest** of the k closest points found so far. When a new point is added and the heap grows to k+1, remove the root. Whatever remains is always the k closest.

When k is much smaller than n, this is O(n log k), which beats a full sort.

**Pattern:** Size-k max-heap for "k smallest".

#### 2. Algorithm Walkthrough
1. Build a max-heap with comparator `dist(b) vs dist(a)` (reversed, so the farthest point is on top).
2. For each point: `offer`, and if `size > k`, `poll` the farthest.
3. Poll the k remaining points into `result`. The problem accepts any order.

**Dry run:** `points = [[3, 3], [5, -1], [-2, 4]]`, `k = 2`

| Point | dist² | Heap after offer (farthest first) | Poll? | Heap |
|-------|-------|-----------------------------------|-------|------|
| [3, 3] | 18 | {18} | no | {[3,3]} |
| [5, -1] | 26 | {26, 18} | no | {[5,-1], [3,3]} |
| [-2, 4] | 20 | {26, 20, 18} | yes, remove 26 | {[-2,4], [3,3]} |

Result: `[[-2, 4], [3, 3]]`

**Alternative:** Quickselect on distance gives O(n) on average.

#### 3. Complexity Analysis
- **Time Complexity:** O(n log k). There are n offers and up to n-k polls, each O(log k) on a heap of size ≤ k+1.
- **Space Complexity:** O(k) for the heap, apart from the output.

<a id="problem-67"></a>

## 67. Kth Largest Element in an Array

**LeetCode:** [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)

[Back to Index](#index)

### Problem Description
Given an integer array `nums` and an integer `k`, return the `k`th largest element in the array without sorting.

#### Example 1:
```text
Input: nums = [3, 2, 1, 5, 6, 4], k = 2
Output: 5
```

#### Example 2:
```text
Input: nums = [3, 2, 3, 1, 2, 4, 5, 5, 6], k = 4
Output: 4
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `1 <= k <= nums.length`

### Solution
```java
import java.util.PriorityQueue;

class Solution {
    public int findKthLargest(int[] nums, int k) {
        PriorityQueue<Integer> minHeap = new PriorityQueue<>(k);

        for (int num : nums) {
            minHeap.offer(num);
            if (minHeap.size() > k) {
                minHeap.poll();
            }
        }

        return minHeap.peek();
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.findKthLargest(new int[]{3, 2, 1, 5, 6, 4}, 2));          // 5
        System.out.println(s.findKthLargest(new int[]{3, 2, 3, 1, 2, 4, 5, 5, 6}, 4)); // 4
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force:** sort the array and return `nums[n - k]`, which is O(n log n).

**Key insight:** this is the same idea as problem 64. A **min-heap that keeps only the k largest values** has the k-th largest at its root. Each new value is pushed, and if the heap grows past k, the smallest value is removed. It cannot be among the top k.

**Alternative (Quickselect):** partition the array as in QuickSort, but recurse only into the side that contains index `n - k`. This is O(n) on average and O(n²) in the worst case, which a random pivot makes unlikely.

**Pattern:** Size-k min-heap (or Quickselect).

#### 2. Algorithm Walkthrough
1. For each `num`: `minHeap.offer(num)`. If `size > k`, `poll()`.
2. Return `minHeap.peek()`.

**Dry run:** `nums = [3, 2, 1, 5, 6, 4]`, `k = 2`

| num | Heap after offer | Poll | Heap |
|-----|------------------|------|------|
| 3 | {3} | - | {3} |
| 2 | {2, 3} | - | {2, 3} |
| 1 | {1, 2, 3} | 1 | {2, 3} |
| 5 | {2, 3, 5} | 2 | {3, 5} |
| 6 | {3, 5, 6} | 3 | {5, 6} |
| 4 | {4, 5, 6} | 4 | {5, 6} |

Result: `peek()` = **5**

#### 3. Complexity Analysis
- **Time Complexity:** O(n log k). There are n heap operations on a heap of size ≤ k+1. Quickselect is O(n) on average.
- **Space Complexity:** O(k) for the heap. Quickselect works in place with O(1) extra space (O(log n) stack if written recursively).

<a id="problem-68"></a>

## 68. Task Scheduler

**LeetCode:** [621. Task Scheduler](https://leetcode.com/problems/task-scheduler/)

[Back to Index](#index)

### Problem Description
Given a characters array `tasks` representing tasks a CPU needs to do and an integer cooldown period `n` between two identical tasks, return the minimum number of CPU intervals needed to finish all tasks.

#### Example 1:
```text
Input: tasks = ['A', 'A', 'A', 'B', 'B', 'B'], n = 2
Output: 8
```

#### Example 2:
```text
Input: tasks = ['A', 'A', 'A', 'B', 'B', 'B'], n = 0
Output: 6
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int leastInterval(char[] tasks, int n) {
        int[] freq = new int[26];
        int maxFreq = 0;
        for (char c : tasks) {
            freq[c - 'A']++;
            maxFreq = Math.max(maxFreq, freq[c - 'A']);
        }

        int countMaxFreq = 0;
        for (int f : freq) {
            if (f == maxFreq) {
                countMaxFreq++;
            }
        }

        // Formula for slots needed based on the most frequent task(s)
        int intervals = (maxFreq - 1) * (n + 1) + countMaxFreq;
        return Math.max(tasks.length, intervals);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.leastInterval(new char[]{'A', 'A', 'A', 'B', 'B', 'B'}, 2)); // 8
        System.out.println(s.leastInterval(new char[]{'A', 'A', 'A', 'B', 'B', 'B'}, 0)); // 6
        System.out.println(s.leastInterval(new char[]{'A', 'A', 'A', 'A', 'A', 'A', 'B', 'C', 'D', 'E', 'F', 'G'}, 2)); // 16
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Tasks with the same letter must be separated by at least `n` intervals. The question is how many intervals are needed in total, including idle ones.

**Key insight (counting formula):** the **most frequent task** decides the layout. If task `A` appears `maxFreq` times, it creates `maxFreq - 1` **gaps**, each of size `n`, and each gap plus its `A` forms a **frame of length `n + 1`**:
```text
A _ _ | A _ _ | A        (maxFreq = 3, n = 2)
```
- That gives `(maxFreq - 1) × (n + 1)` slots for the full frames.
- The last frame holds only the tasks that share the maximum frequency, so add `countMaxFreq`.
- Every other task fits into the idle slots.

If there are **more tasks than slots**, no idle time is needed, and the answer is just `tasks.length`. That is why the result is `max(tasks.length, formula)`.

**Pattern:** Greedy counting (an alternative is a max-heap + cooldown queue simulation).

#### 2. Algorithm Walkthrough
1. Count the frequencies in `freq[26]` and track `maxFreq`.
2. `countMaxFreq` = the number of letters with `freq == maxFreq`.
3. `intervals = (maxFreq - 1) * (n + 1) + countMaxFreq`.
4. Return `max(tasks.length, intervals)`.

**Dry run 1:** `tasks = [A, A, A, B, B, B]`, `n = 2`
- `maxFreq = 3` and `countMaxFreq = 2` (A and B).
- `intervals = 2 × 3 + 2 = 8`, and `max(6, 8) = 8`.
- Schedule: `A B idle | A B idle | A B`

**Dry run 2:** `tasks = [A, A, A, B, B, B]`, `n = 0`
- `intervals = 2 × 1 + 2 = 4`, and `max(6, 4) = 6`. No idle time is needed.

**Dry run 3:** `tasks = [A×3, B, C, D, E, F, G]`, `n = 2`
- `intervals = 2 × 3 + 1 = 7`, and `max(9, 7) = 9`. There are enough other tasks to fill every gap.

#### 3. Complexity Analysis
- **Time Complexity:** O(T), where T is the number of tasks. The counting pass is O(T), and the scan over 26 letters is O(1).
- **Space Complexity:** O(1). The frequency array has a fixed size of 26. A heap-based simulation would be O(T log 26) time.

<a id="problem-69"></a>

## 69. Design Twitter

**LeetCode:** [355. Design Twitter](https://leetcode.com/problems/design-twitter/)

[Back to Index](#index)

### Problem Description
Design a simplified Twitter service supporting posting tweets, following/unfollowing users, and retrieving the 10 most recent tweets in a user's news feed.

#### Example 1:
```text
Input: ["Twitter", "postTweet", "getNewsFeed", "follow", "postTweet", "getNewsFeed", "unfollow", "getNewsFeed"]
       [[], [1, 5], [1], [1, 2], [2, 6], [1], [1, 2], [1]]
Output: [null, null, [5], null, null, [6, 5], null, [5]]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    static class Twitter {
        private static int timestamp = 0;

        private static class Tweet {
            int id;
            int time;
            Tweet next;

            Tweet(int id, int time) {
                this.id = id;
                this.time = time;
                this.next = null;
            }
        }

        private static class User {
            int id;
            Set<Integer> followed;
            Tweet tweetHead;

            User(int id) {
                this.id = id;
                this.followed = new HashSet<>();
                follow(id); // Follow self so self's tweets appear in feed
                this.tweetHead = null;
            }

            void follow(int id) {
                followed.add(id);
            }

            void unfollow(int id) {
                if (id != this.id) { // Cannot unfollow self
                    followed.remove(id);
                }
            }

            void post(int id) {
                Tweet tweet = new Tweet(id, timestamp++);
                tweet.next = tweetHead;
                tweetHead = tweet;
            }
        }

        private final Map<Integer, User> userMap;

        public Twitter() {
            userMap = new HashMap<>();
        }

        public void postTweet(int userId, int tweetId) {
            userMap.computeIfAbsent(userId, User::new).post(tweetId);
        }

        public List<Integer> getNewsFeed(int userId) {
            List<Integer> feed = new ArrayList<>();
            if (!userMap.containsKey(userId)) {
                return feed;
            }

            Set<Integer> followed = userMap.get(userId).followed;
            // Max-heap comparing tweets by global timestamp
            PriorityQueue<Tweet> maxHeap = new PriorityQueue<>((a, b) -> Integer.compare(b.time, a.time));

            for (int followeeId : followed) {
                User followee = userMap.get(followeeId);
                if (followee != null && followee.tweetHead != null) {
                    maxHeap.offer(followee.tweetHead);
                }
            }

            int count = 0;
            while (!maxHeap.isEmpty() && count < 10) {
                Tweet top = maxHeap.poll();
                feed.add(top.id);
                count++;
                if (top.next != null) {
                    maxHeap.offer(top.next);
                }
            }

            return feed;
        }

        public void follow(int followerId, int followeeId) {
            userMap.computeIfAbsent(followerId, User::new);
            userMap.computeIfAbsent(followeeId, User::new);
            userMap.get(followerId).follow(followeeId);
        }

        public void unfollow(int followerId, int followeeId) {
            if (userMap.containsKey(followerId) && followerId != followeeId) {
                userMap.get(followerId).unfollow(followeeId);
            }
        }
    }

    public static void main(String[] args) {
        Twitter twitter = new Twitter();
        twitter.postTweet(1, 5);
        System.out.println(twitter.getNewsFeed(1)); // [5]
        twitter.follow(1, 2);
        twitter.postTweet(2, 6);
        System.out.println(twitter.getNewsFeed(1)); // [6, 5]
        twitter.unfollow(1, 2);
        System.out.println(twitter.getNewsFeed(1)); // [5]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The data structure must support posting tweets, following and unfollowing users, and returning the **10 most recent tweets** from the user and everyone they follow.

**Key ideas:**
- Each `User` keeps a **linked list of its own tweets, newest first**. Posting adds a new head in O(1).
- A **global increasing `timestamp`** gives every tweet a total order across all users.
- A user **follows themselves**, so their own tweets appear in their feed without a special case. Unfollowing yourself is blocked.
- **The feed is a merge of k sorted lists** (like problem 44). Push each followed user's newest tweet into a **max-heap by time**. Then pop 10 times, and each time push the popped tweet's `next`, the following tweet from the same user.

**Pattern:** Hash Map + per-user linked lists + K-way merge with a heap.

#### 2. Algorithm Walkthrough
- **`postTweet(u, t)`:** create the user if needed, then prepend `Tweet(t, timestamp++)` to their list.
- **`getNewsFeed(u)`:**
  1. Return `[]` for an unknown user.
  2. For each followee with tweets, push their `tweetHead` into the max-heap.
  3. Up to 10 times: poll the newest tweet, add its id to the feed, and if `top.next != null`, push it.
- **`follow(a, b)`:** create both users if needed, then `a.followed.add(b)`.
- **`unfollow(a, b)`:** remove `b` from `a.followed`, unless `a == b`.

**Dry run:**

| Call | State / heap work | Returns |
|------|-------------------|---------|
| postTweet(1, 5) | user1: [5 (t=0)] | |
| getNewsFeed(1) | heap {5} | **[5]** |
| follow(1, 2) | user1 follows {1, 2} | |
| postTweet(2, 6) | user2: [6 (t=1)] | |
| getNewsFeed(1) | heap {6 (t=1), 5 (t=0)}, poll 6 then 5 | **[6, 5]** |
| unfollow(1, 2) | user1 follows {1} | |
| getNewsFeed(1) | heap {5} | **[5]** |

**Note:** `timestamp` is `static`, so it is shared by every `Twitter` instance. The order is still correct within each instance, but an instance field would be cleaner.

#### 3. Complexity Analysis
- **Time Complexity:**
  - `postTweet`, `follow`, `unfollow`: O(1) on average.
  - `getNewsFeed`: O(F + 10 log F), where F is the number of followees. Building the heap takes F offers (O(F log F) with `offer`, or O(F) with heapify), followed by at most 10 polls and pushes.
- **Space Complexity:** O(U + T + E) for users, tweets and follow edges. The feed's heap uses O(F).

<a id="problem-70"></a>

## 70. Find Median from Data Stream

**LeetCode:** [295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/)

[Back to Index](#index)

### Problem Description
Design a data structure that supports adding integer numbers from a data stream and finding the median of all elements seen so far.

#### Example 1:
```text
Input: ["MedianFinder", "addNum", "addNum", "findMedian", "addNum", "findMedian"]
       [[], [1], [2], [], [3], []]
Output: [null, null, null, 1.5, null, 2.0]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Collections;
import java.util.PriorityQueue;

class Solution {
    static class MedianFinder {
        // Max-heap stores the smaller half of numbers
        private final PriorityQueue<Integer> small;
        // Min-heap stores the larger half of numbers
        private final PriorityQueue<Integer> large;

        public MedianFinder() {
            small = new PriorityQueue<>(Collections.reverseOrder());
            large = new PriorityQueue<>();
        }

        public void addNum(int num) {
            small.offer(num);
            large.offer(small.poll());

            // Balance heaps so small.size() == large.size() or small.size() == large.size() + 1
            if (large.size() > small.size()) {
                small.offer(large.poll());
            }
        }

        public double findMedian() {
            if (small.size() > large.size()) {
                return small.peek();
            }
            return (small.peek() + large.peek()) / 2.0;
        }
    }

    public static void main(String[] args) {
        MedianFinder mf = new MedianFinder();
        mf.addNum(1);
        mf.addNum(2);
        System.out.println(mf.findMedian()); // 1.5
        mf.addNum(3);
        System.out.println(mf.findMedian()); // 2.0
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The median of a growing stream must be available at any time.

**Brute force:** keep a sorted list. Each insert is O(n) because elements shift, and the median is O(1). Sorting on every query would be O(n log n).

**Key insight (two heaps):** split the numbers into two halves:
- `small`: a **max-heap** with the **smaller half**. Its top is the largest of the small numbers.
- `large`: a **min-heap** with the **larger half**. Its top is the smallest of the large numbers.

Two rules are kept at all times:
1. **Order:** every value in `small` ≤ every value in `large`.
2. **Size:** `small.size() == large.size()` or `small.size() == large.size() + 1`.

The median is then `small.peek()` when the count is odd, or the average of the two tops when it is even.

**The push-through trick:** every number goes into `small` first, then the top of `small` moves to `large`. That keeps the **order** rule without any comparisons. If `large` ends up bigger, move its top back to `small` to restore the **size** rule.

**Pattern:** Two heaps (max-heap + min-heap) for a running median.

#### 2. Algorithm Walkthrough
- **`addNum(num)`:**
  1. `small.offer(num)`.
  2. `large.offer(small.poll())`. The largest of the small half moves up.
  3. If `large.size() > small.size()`, `small.offer(large.poll())`.
- **`findMedian()`:** return `small.peek()` if `small` is bigger. Otherwise return `(small.peek() + large.peek()) / 2.0`.

**Dry run:** `addNum(1)`, `findMedian()`, `addNum(2)`, `findMedian()`, `addNum(3)`, `findMedian()`

| Operation | After step 1 | After step 2 | After rebalance | Median |
|-----------|--------------|--------------|-----------------|--------|
| add 1 | small {1} | small {}, large {1} | small {1}, large {} | **1.0** |
| add 2 | small {2, 1} | small {1}, large {2} | no change | **1.5** |
| add 3 | small {3, 1} | small {1}, large {2, 3} | small {2, 1}, large {3} | **2.0** |

#### 3. Complexity Analysis
- **Time Complexity:**
  - `addNum`: O(log n). There are at most 3 heap operations.
  - `findMedian`: O(1). It only peeks at the two tops.
- **Space Complexity:** O(n). All the numbers are stored across the two heaps.

<a id="cat-backtracking"></a>

# Backtracking

<a id="problem-71"></a>

## 71. Subsets

**LeetCode:** [78. Subsets](https://leetcode.com/problems/subsets/)

[Back to Index](#index)

### Problem Description
Given an array `nums` of unique integers, return all possible subsets (the power set) of `nums`.

The solution set must not contain duplicate subsets. You may return the solution in any order.

#### Example 1:
```text
Input: nums = [1,2,3]
Output: [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]
```

#### Example 2:
```text
Input: nums = [7]
Output: [[],[7]]
```

#### Constraints:
- `1 <= nums.length <= 10`
- `-10 <= nums[i] <= 10`
- All the numbers of `nums` are **unique**.

### Solution

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] nums, int start, List<Integer> current, List<List<Integer>> result) {
        result.add(new ArrayList<>(current));

        for (int i = start; i < nums.length; i++) {
            current.add(nums[i]);
            backtrack(nums, i + 1, current, result);
            current.remove(current.size() - 1);
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.subsets(new int[]{1, 2, 3})); 
        // [[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A set of `n` distinct elements has exactly **2ⁿ subsets**, because each element is either **included** or **excluded**. The task is to list all of them.

**Key insight (backtracking over start indices):** build subsets as increasing index sequences, so each subset is produced exactly once and `[1, 2]` and `[2, 1]` are never both produced.
- **Every node in the recursion tree is a valid subset**, so record `current` as soon as the function is entered. This is a pre-order snapshot, and it includes the empty set at the root.
- From index `start`, try adding each `nums[i]` with `i ≥ start`, recurse with `i + 1`, then **undo** the choice.

```text
                    []
           /         |        \
         [1]        [2]       [3]
        /    \       |
    [1,2]   [1,3]  [2,3]
      |
   [1,2,3]
```

**Alternative (bitmask):** every integer `mask` in `[0, 2ⁿ)` is one subset. Bit `j` set means `nums[j]` is included.

**Pattern:** Backtracking (choose → explore → un-choose).

#### 2. Algorithm Walkthrough
1. Call `backtrack(nums, 0, [], result)`.
2. `backtrack(nums, start, current, result)`:
   - `result.add(new ArrayList<>(current))`. A **copy** is stored, because `current` keeps changing.
   - For `i = start .. n-1`:
     - `current.add(nums[i])` (choose).
     - `backtrack(nums, i + 1, current, result)` (explore only elements to the right).
     - `current.remove(current.size() - 1)` (un-choose).
3. When `start == n`, the loop does not run and the call returns. No explicit base case is needed.

**Dry run:** `nums = [1, 2, 3]`

| Call (start, current) | Recorded | Next choices |
|-----------------------|----------|--------------|
| (0, []) | [] | 1, 2, 3 |
| (1, [1]) | [1] | 2, 3 |
| (2, [1, 2]) | [1, 2] | 3 |
| (3, [1, 2, 3]) | [1, 2, 3] | - |
| (3, [1, 3]) | [1, 3] | - |
| (2, [2]) | [2] | 3 |
| (3, [2, 3]) | [2, 3] | - |
| (3, [3]) | [3] | - |

Result: `[[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]` (8 = 2³ subsets)

#### 3. Complexity Analysis
- **Time Complexity:** O(n · 2ⁿ). There are 2ⁿ subsets, and copying each one costs up to O(n).
- **Space Complexity:** O(n) extra, for the recursion depth and `current`. The output itself holds O(n · 2ⁿ) elements.

<a id="problem-72"></a>

## 72. Combination Sum

**LeetCode:** [39. Combination Sum](https://leetcode.com/problems/combination-sum/)

[Back to Index](#index)

### Problem Description
Given an array of distinct integers `candidates` and a target integer `target`, return all unique combinations of `candidates` where the chosen numbers sum to `target`. Each number may be used an unlimited number of times.

#### Example 1:
```text
Input: candidates = [2, 3, 6, 7], target = 7
Output: [[2, 2, 3], [7]]
```

#### Example 2:
```text
Input: candidates = [2, 3, 5], target = 8
Output: [[2, 2, 2, 2], [2, 3, 3], [3, 5]]
```

#### Constraints:
- `1 <= nums.length <= 15`
- `-10 <= nums[i] <= 10`

### Solution
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();
        Arrays.sort(candidates);
        backtrack(candidates, target, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] candidates, int remain, int start, List<Integer> current, List<List<Integer>> result) {
        if (remain == 0) {
            result.add(new ArrayList<>(current));
            return;
        }

        for (int i = start; i < candidates.length; i++) {
            if (candidates[i] > remain) {
                break; // Array is sorted, so subsequent candidates are even larger
            }
            current.add(candidates[i]);
            // Stay at index i since the same element can be reused
            backtrack(candidates, remain - candidates[i], i, current, result);
            current.remove(current.size() - 1);
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.combinationSum(new int[]{2, 3, 6, 7}, 7)); // [[2, 2, 3], [7]]
        System.out.println(s.combinationSum(new int[]{2, 3, 5}, 8));    // [[2, 2, 2, 2], [2, 3, 3], [3, 5]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to find every **unique combination** of candidates that sums to `target`, where **each candidate can be used any number of times**.

**Key insight (backtracking):** build each combination step by step and track `remain = target - sum(current)`.
- **Reuse:** after choosing `candidates[i]`, recurse with the **same `i`**, so it can be chosen again.
- **No duplicate orderings:** never choose an index **smaller** than the current one (start from `start`). `[2, 2, 3]` is produced, but `[2, 3, 2]` and `[3, 2, 2]` are not.
- **Pruning:** **sort** the candidates first. Once `candidates[i] > remain`, every later candidate is larger too, so `break` out of the loop.

**Pattern:** Backtracking with reuse (an unbounded-knapsack-style search).

#### 2. Algorithm Walkthrough
1. Sort `candidates`, then call `backtrack(remain = target, start = 0, [])`.
2. `backtrack`:
   - If `remain == 0`, record a copy of `current` and return.
   - For `i = start .. n-1`:
     - If `candidates[i] > remain`, `break`.
     - Add it, recurse with `(remain - candidates[i], i)`, then remove it.

**Dry run:** `candidates = [2, 3, 6, 7]`, `target = 7`
```text
[] r=7
├─ 2 → r=5
│  ├─ 2 → r=3
│  │  ├─ 2 → r=1  (2 > 1, break)
│  │  └─ 3 → r=0  ✔ [2,2,3]
│  └─ 3 → r=2  (3 > 2, break)
├─ 3 → r=4
│  └─ 3 → r=1  (3 > 1, break)
├─ 6 → r=1  (6 > 1, break)
└─ 7 → r=0  ✔ [7]
```
Result: `[[2, 2, 3], [7]]`

#### 3. Complexity Analysis
- **Time Complexity:** O(N^(T/M + 1)), where N is the number of candidates, T is the target and M is the smallest candidate. The recursion depth is at most T/M, and each level branches into at most N choices. Copying a found combination costs O(T/M). Pruning makes the real cost much lower.
- **Space Complexity:** O(T/M) for the recursion depth and `current`, apart from the output.

<a id="problem-73"></a>

## 73. Permutations

**LeetCode:** [46. Permutations](https://leetcode.com/problems/permutations/)

[Back to Index](#index)

### Problem Description
Given an array `nums` of distinct integers, return all the possible permutations.

#### Example 1:
```text
Input: nums = [1, 2, 3]
Output: [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```

#### Constraints:
- `1 <= nums.length <= 15`
- `-10 <= nums[i] <= 10`

### Solution
```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        boolean[] used = new boolean[nums.length];
        backtrack(nums, used, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] nums, boolean[] used, List<Integer> current, List<List<Integer>> result) {
        if (current.size() == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }

        for (int i = 0; i < nums.length; i++) {
            if (used[i]) {
                continue;
            }
            used[i] = true;
            current.add(nums[i]);
            backtrack(nums, used, current, result);
            current.remove(current.size() - 1);
            used[i] = false;
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.permute(new int[]{1, 2, 3})); 
        // [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A permutation uses **every** element exactly once, and **order matters**. There are n choices for the first position, n-1 for the second, and so on, so there are **n!** permutations.

**Key insight:** fill the positions one at a time. At each step, try **every element not used yet**. A `boolean[] used` array tracks which elements are already in `current`, with O(1) checks. Unlike subsets or combinations, the loop **always starts at 0**, because earlier elements can appear later in the order.

**Pattern:** Backtracking with a `used[]` array.

#### 2. Algorithm Walkthrough
1. Call `backtrack(used = all false, current = [])`.
2. `backtrack`:
   - If `current.size() == n`, record a copy and return.
   - For `i = 0 .. n-1`:
     - Skip it if `used[i]`.
     - Mark `used[i] = true` and add `nums[i]`, recurse, then remove it and set `used[i] = false`.

**Dry run:** `nums = [1, 2, 3]`
```text
[]
├─ 1 → [1]
│   ├─ 2 → [1,2] → 3 → [1,2,3] ✔
│   └─ 3 → [1,3] → 2 → [1,3,2] ✔
├─ 2 → [2]
│   ├─ 1 → [2,1,3] ✔
│   └─ 3 → [2,3,1] ✔
└─ 3 → [3]
    ├─ 1 → [3,1,2] ✔
    └─ 2 → [3,2,1] ✔
```
Result: 6 permutations, which is 3!.

**Alternative:** swap-based backtracking. Swap `nums[start]` with each `nums[i ≥ start]`, recurse, then swap back. This avoids the `used` array.

#### 3. Complexity Analysis
- **Time Complexity:** O(n · n!). There are n! leaves, each costing an O(n) copy. The inner nodes add about e · n! more steps, which is still O(n · n!).
- **Space Complexity:** O(n) for the recursion depth, `current` and `used`. The output holds O(n · n!) values.

<a id="problem-74"></a>

## 74. Subsets II

**LeetCode:** [90. Subsets II](https://leetcode.com/problems/subsets-ii/)

[Back to Index](#index)

### Problem Description
Given an integer array `nums` that may contain duplicates, return all possible subsets (the power set) without duplicate subsets.

#### Example 1:
```text
Input: nums = [1, 2, 2]
Output: [[], [1], [1, 2], [1, 2, 2], [2], [2, 2]]
```

#### Constraints:
- `1 <= nums.length <= 15`
- `-10 <= nums[i] <= 10`

### Solution
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        Arrays.sort(nums);
        backtrack(nums, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] nums, int start, List<Integer> current, List<List<Integer>> result) {
        result.add(new ArrayList<>(current));

        for (int i = start; i < nums.length; i++) {
            // Skip duplicate values at the same recursive level
            if (i > start && nums[i] == nums[i - 1]) {
                continue;
            }
            current.add(nums[i]);
            backtrack(nums, i + 1, current, result);
            current.remove(current.size() - 1);
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.subsetsWithDup(new int[]{1, 2, 2})); 
        // [[], [1], [1, 2], [1, 2, 2], [2], [2, 2]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
This is the same as **Subsets** (problem 71), except that `nums` **may contain duplicates**, and the result must not contain duplicate subsets. For example, with `[1, 2, 2]`, the subset `[1, 2]` must appear only once, not once for each `2`.

**Key insight:** **sort** the array so equal values sit next to each other. Then, **at the same recursion level**, use **only the first** of a run of equal values. `i > start && nums[i] == nums[i-1]` means "this value was already tried at this position", so skip it.

The duplicate value can still be used **deeper in the recursion**. When `i == start`, the condition does not skip it. That is how `[2, 2]` is still generated.

**Pattern:** Backtracking + sort + skipping duplicates at the same level.

#### 2. Algorithm Walkthrough
1. Sort `nums`, then call `backtrack(start = 0, [])`.
2. `backtrack`:
   - Record a copy of `current`. Every node is a subset.
   - For `i = start .. n-1`:
     - If `i > start && nums[i] == nums[i-1]`, `continue`.
     - Add `nums[i]`, recurse with `i + 1`, then remove it.

**Dry run:** `nums = [1, 2, 2]` (already sorted)
```text
[]                        record []
├─ i=0: 1 → [1]           record [1]
│   ├─ i=1: 2 → [1,2]     record [1,2]
│   │   └─ i=2: 2 → [1,2,2]  record [1,2,2]   (i == start, allowed)
│   └─ i=2: skip (nums[2] == nums[1], i > start)
├─ i=1: 2 → [2]           record [2]
│   └─ i=2: 2 → [2,2]     record [2,2]
└─ i=2: skip (a duplicate 2 at the root level)
```
Result: `[[], [1], [1, 2], [1, 2, 2], [2], [2, 2]]`

#### 3. Complexity Analysis
- **Time Complexity:** O(n · 2ⁿ) in the worst case, when all the values are distinct. Sorting adds O(n log n).
- **Space Complexity:** O(n) for the recursion depth and `current`, apart from the output.

<a id="problem-75"></a>

## 75. Combination Sum II

**LeetCode:** [40. Combination Sum II](https://leetcode.com/problems/combination-sum-ii/)

[Back to Index](#index)

### Problem Description
Given a collection of candidate numbers `candidates` and a target number `target`, find all unique combinations in `candidates` where the candidate numbers sum to `target`. Each number in `candidates` may only be used once in the combination, and the solution must not contain duplicate combinations.

#### Example 1:
```text
Input: candidates = [10, 1, 2, 7, 6, 1, 5], target = 8
Output: [[1, 1, 6], [1, 2, 5], [1, 7], [2, 6]]
```

#### Example 2:
```text
Input: candidates = [2, 5, 2, 1, 2], target = 5
Output: [[1, 2, 2], [5]]
```

#### Constraints:
- `1 <= nums.length <= 15`
- `-10 <= nums[i] <= 10`

### Solution
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();
        Arrays.sort(candidates);
        backtrack(candidates, target, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] candidates, int remain, int start, List<Integer> current, List<List<Integer>> result) {
        if (remain == 0) {
            result.add(new ArrayList<>(current));
            return;
        }

        for (int i = start; i < candidates.length; i++) {
            if (candidates[i] > remain) {
                break; // Candidates are sorted; remaining items will also exceed
            }
            // Skip duplicate candidate at same decision level
            if (i > start && candidates[i] == candidates[i - 1]) {
                continue;
            }
            current.add(candidates[i]);
            backtrack(candidates, remain - candidates[i], i + 1, current, result);
            current.remove(current.size() - 1);
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.combinationSum2(new int[]{10, 1, 2, 7, 6, 1, 5}, 8)); 
        // [[1, 1, 6], [1, 2, 5], [1, 7], [2, 6]]
        System.out.println(s.combinationSum2(new int[]{2, 5, 2, 1, 2}, 5)); 
        // [[1, 2, 2], [5]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
This combines **Combination Sum** (problem 72) with **Subsets II** (problem 74):
- Each candidate can be used **at most once**, so recurse with `i + 1` instead of `i`.
- The candidates **may contain duplicates**, but the combinations must be unique. Sort them, and **skip equal values at the same level** with `i > start && c[i] == c[i-1]`.
- **Pruning:** the array is sorted, so `break` once `candidates[i] > remain`.

**Pattern:** Backtracking + sort + duplicate skipping + pruning.

#### 2. Algorithm Walkthrough
1. Sort the candidates, then call `backtrack(remain = target, start = 0, [])`.
2. `backtrack`:
   - If `remain == 0`, record a copy and return.
   - For `i = start .. n-1`:
     - If `candidates[i] > remain`, `break`.
     - If `i > start && candidates[i] == candidates[i-1]`, `continue`.
     - Add it, recurse with `(remain - c[i], i + 1)`, then remove it.

**Dry run:** `candidates = [10, 1, 2, 7, 6, 1, 5]` sorted to `[1, 1, 2, 5, 6, 7, 10]`, `target = 8`

| Path | remain | Outcome |
|------|--------|---------|
| 1, 1, 6 | 0 | ✔ `[1, 1, 6]` |
| 1, 2, 5 | 0 | ✔ `[1, 2, 5]` |
| 1, 7 | 0 | ✔ `[1, 7]` |
| second 1 at the root level | - | skipped (a duplicate at the same level) |
| 2, 6 | 0 | ✔ `[2, 6]` |
| 5, then 6 | 3 → 6 > 3 | break |
| 10 at the root | 10 > 8 | break |

Result: `[[1, 1, 6], [1, 2, 5], [1, 7], [2, 6]]`

#### 3. Complexity Analysis
- **Time Complexity:** O(2ⁿ · n) in the worst case. Each element is in or out, and each result takes an O(n) copy. Sorting is O(n log n), and pruning greatly reduces the real cost.
- **Space Complexity:** O(n) for the recursion depth and `current`, apart from the output.

<a id="problem-76"></a>

## 76. Word Search

**LeetCode:** [79. Word Search](https://leetcode.com/problems/word-search/)

[Back to Index](#index)

### Problem Description
Given an `m x n` grid of characters `board` and a string `word`, return `true` if `word` exists in the grid constructed from sequentially adjacent cells without reusing any cell.

#### Example 1:
```text
Input: board = [["A","B","C","E"],
         ["S","F","C","S"],
         ["A","D","E","E"]], word = "ABCCED"
Output: true
```

#### Example 2:
```text
Input: board = [["A","B","C","E"],
         ["S","F","C","S"],
         ["A","D","E","E"]], word = "SEE"
Output: true
```

#### Example 3:
```text
Input: board = [["A","B","C","E"],
         ["S","F","C","S"],
         ["A","D","E","E"]], word = "ABCB"
Output: false
Explanation: the path would need to reuse the cell "B".
```

#### Constraints:
- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 200`

### Solution
```java
class Solution {
    public boolean exist(char[][] board, String word) {
        int rows = board.length;
        int cols = board[0].length;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (dfs(board, word, r, c, 0)) {
                    return true;
                }
            }
        }
        return false;
    }

    private boolean dfs(char[][] board, String word, int r, int c, int index) {
        if (index == word.length()) {
            return true;
        }
        if (r < 0 || r >= board.length || c < 0 || c >= board[0].length || board[r][c] != word.charAt(index)) {
            return false;
        }

        char temp = board[r][c];
        board[r][c] = '#'; // Mark cell as visited

        boolean found = dfs(board, word, r + 1, c, index + 1)
                     || dfs(board, word, r - 1, c, index + 1)
                     || dfs(board, word, r, c + 1, index + 1)
                     || dfs(board, word, r, c - 1, index + 1);

        board[r][c] = temp; // Backtrack
        return found;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        char[][] board = {
            {'A', 'B', 'C', 'E'},
            {'S', 'F', 'C', 'S'},
            {'A', 'D', 'E', 'E'}
        };
        System.out.println(s.exist(board, "ABCCED")); // true
        System.out.println(s.exist(board, "SEE"));    // true
        System.out.println(s.exist(board, "ABCB"));   // false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The word must be built from a path of **adjacent cells** (up, down, left or right), and **no cell can be used twice**.

**Key insight (DFS backtracking):** try every cell as a starting point. From a cell that matches `word[index]`, explore the four neighbours for `word[index + 1]`.
- **Visited marking:** temporarily overwrite the cell with `'#'`. It can then never match a letter, so the same path cannot reuse it. **Restore** the cell after exploring, so other paths can use it.
- **Pruning:** return `false` as soon as a cell does not match the needed letter.
- **Short-circuit `||`:** stop exploring other directions once one of them succeeds.

**Pattern:** Grid DFS with backtracking.

#### 2. Algorithm Walkthrough
1. For every `(r, c)`, return `true` if `dfs(r, c, 0)` succeeds.
2. `dfs(r, c, index)`:
   - If `index == word.length()`, every letter matched, so return `true`.
   - If the cell is out of bounds or `board[r][c] != word[index]`, return `false`. A visited cell holds `'#'`, so it also fails this check.
   - Save `temp`, then set `board[r][c] = '#'`.
   - `found` = DFS in the 4 directions with `index + 1`.
   - Restore `board[r][c] = temp`, then return `found`.

**Dry run:** `word = "ABCCED"`
```text
A B C E
S F C S
A D E E
```
| index | Letter | Cell | Next |
|-------|--------|------|------|
| 0 | A | (0,0) | right |
| 1 | B | (0,1) | right |
| 2 | C | (0,2) | down (right is E, a mismatch) |
| 3 | C | (1,2) | down |
| 4 | E | (2,2) | left |
| 5 | D | (2,1) | index becomes 6, which is the word length, so ✔ |

Result: `true`. For `"ABCB"`, the second `B` would need (0,1) again, but it is marked `'#'`, so the result is `false`.

#### 3. Complexity Analysis
- **Time Complexity:** O(M · N · 4 · 3^(L-1)), where L is the word length. Each of the M·N cells starts a DFS. The first step has 4 directions, and every later step has at most 3, because it cannot go back.
- **Space Complexity:** O(L) for the recursion depth. The board is marked in place, so no visited array is needed.

<a id="problem-77"></a>

## 77. Palindrome Partitioning

**LeetCode:** [131. Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/)

[Back to Index](#index)

### Problem Description
Given a string `s`, partition `s` such that every substring of the partition is a palindrome. Return all possible palindrome partitionings of `s`.

#### Example 1:
```text
Input: s = "aab"
Output: [[a, a, b], [aa, b]]
```

#### Example 2:
```text
Input: s = "a"
Output: [[a]]
```

#### Constraints:
- `1 <= nums.length <= 15`
- `-10 <= nums[i] <= 10`

### Solution
```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<List<String>> partition(String s) {
        List<List<String>> result = new ArrayList<>();
        backtrack(s, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(String s, int start, List<String> current, List<List<String>> result) {
        if (start == s.length()) {
            result.add(new ArrayList<>(current));
            return;
        }

        for (int end = start; end < s.length(); end++) {
            if (isPalindrome(s, start, end)) {
                current.add(s.substring(start, end + 1));
                backtrack(s, end + 1, current, result);
                current.remove(current.size() - 1);
            }
        }
    }

    private boolean isPalindrome(String s, int left, int right) {
        while (left < right) {
            if (s.charAt(left++) != s.charAt(right--)) {
                return false;
            }
        }
        return true;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.partition("aab")); // [[a, a, b], [aa, b]]
        System.out.println(s.partition("a"));   // [[a]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The string must be split into pieces so that **every piece is a palindrome**, and all such splits must be listed.

**Key insight (backtracking over cut positions):** at position `start`, try **every end index** `end ≥ start`. If `s[start..end]` is a palindrome, take it as the next piece and solve the rest from `end + 1`. When `start` reaches the end of the string, the current pieces form one valid partition.

The palindrome check prunes the search, because branches whose next piece is not a palindrome are never explored.

**Optimization:** precompute a DP table `isPal[i][j] = s[i]==s[j] && isPal[i+1][j-1]` in O(n²). Each check then takes O(1) instead of O(n).

**Pattern:** Backtracking (partitioning a string).

#### 2. Algorithm Walkthrough
1. Call `backtrack(start = 0, [])`.
2. `backtrack(start)`:
   - If `start == s.length()`, record a copy of `current`.
   - For `end = start .. n-1`:
     - If `isPalindrome(s, start, end)` (a two-pointer check), add `s.substring(start, end+1)`, recurse with `end + 1`, then remove it.

**Dry run:** `s = "aab"`
```text
start=0
├─ "a" ✔ → start=1
│   ├─ "a" ✔ → start=2
│   │   └─ "b" ✔ → start=3  record [a, a, b]
│   └─ "ab" ✘
├─ "aa" ✔ → start=2
│   └─ "b" ✔ → start=3  record [aa, b]
└─ "aab" ✘
```
Result: `[[a, a, b], [aa, b]]`

#### 3. Complexity Analysis
- **Time Complexity:** O(n · 2ⁿ). A string of length n has 2^(n-1) ways to place cuts. Each piece needs an O(n) palindrome check and substring copy. This worst case happens with strings like `"aaaa"`, where every split is valid.
- **Space Complexity:** O(n) for the recursion depth and `current`, apart from the output. The DP optimization adds O(n²).

<a id="problem-78"></a>

## 78. Letter Combinations of a Phone Number

**LeetCode:** [17. Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)

[Back to Index](#index)

### Problem Description
Given a string containing digits from `2-9` inclusive, return all possible letter combinations that the number could represent based on classic telephone keypad buttons.

#### Example 1:
```text
Input: digits = "23"
Output: [ad, ae, af, bd, be, bf, cd, ce, cf]
```

#### Example 2:
```text
Input: digits = ""
Output: []
```

#### Constraints:
- `1 <= nums.length <= 15`
- `-10 <= nums[i] <= 10`

### Solution
```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    private static final String[] KEYPAD = {
        "",     // 0
        "",     // 1
        "abc",  // 2
        "def",  // 3
        "ghi",  // 4
        "jkl",  // 5
        "mno",  // 6
        "pqrs", // 7
        "tuv",  // 8
        "wxyz"  // 9
    };

    public List<String> letterCombinations(String digits) {
        List<String> result = new ArrayList<>();
        if (digits == null || digits.isEmpty()) {
            return result;
        }
        backtrack(digits, 0, new StringBuilder(), result);
        return result;
    }

    private void backtrack(String digits, int index, StringBuilder current, List<String> result) {
        if (index == digits.length()) {
            result.add(current.toString());
            return;
        }

        String letters = KEYPAD[digits.charAt(index) - '0'];
        for (char c : letters.toCharArray()) {
            current.append(c);
            backtrack(digits, index + 1, current, result);
            current.deleteCharAt(current.length() - 1);
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.letterCombinations("23")); // [ad, ae, af, bd, be, bf, cd, ce, cf]
        System.out.println(s.letterCombinations(""));   // []
        System.out.println(s.letterCombinations("2"));  // [a, b, c]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Each digit maps to 3 or 4 letters. The answer is the **Cartesian product** of the letter sets, one letter per digit, in the order of the digits.

**Key insight:** the recursion depth equals the position in `digits`. At depth `index`, try each letter for `digits[index]`, append it, and recurse to the next digit. When `index == digits.length()`, one combination is complete.

A shared `StringBuilder` with append and delete avoids creating a new string at every step.

**Pattern:** Backtracking over a Cartesian product.

#### 2. Algorithm Walkthrough
1. If `digits` is empty, return `[]`. Without this check, the code would return `[""]`.
2. Call `backtrack(index = 0, sb = "")`.
3. `backtrack`:
   - If `index == digits.length()`, add `sb.toString()`.
   - `letters = KEYPAD[digits[index] - '0']`.
   - For each letter: append it, recurse with `index + 1`, then delete the last character.

**Dry run:** `digits = "23"` (`2 → abc`, `3 → def`)
```text
""
├─ a → ad, ae, af
├─ b → bd, be, bf
└─ c → cd, ce, cf
```
Result: `[ad, ae, af, bd, be, bf, cd, ce, cf]` (3 × 3 = 9)

#### 3. Complexity Analysis
- **Time Complexity:** O(4ⁿ · n), where n is the number of digits. There are at most 4ⁿ combinations (digits 7 and 9 have 4 letters), and each one is built in O(n).
- **Space Complexity:** O(n) for the recursion depth and the `StringBuilder`, apart from the output.

<a id="problem-79"></a>

## 79. N-Queens

**LeetCode:** [51. N-Queens](https://leetcode.com/problems/n-queens/)

[Back to Index](#index)

### Problem Description
Place `n` queens on an `n x n` chessboard such that no two queens attack each other, returning all distinct board configurations.

#### Example 1:
```text
Input: n = 4
Output: [[".Q..", "...Q", "Q...", "..Q."], ["..Q.", "Q...", "...Q", ".Q.."]]
Explanation: there are 2 ways to place 4 queens so that none attack each other.
```

#### Example 2:
```text
Input: n = 1
Output: [["Q"]]
```

#### Constraints:
- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 200`

### Solution
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> result = new ArrayList<>();
        char[][] board = new char[n][n];
        for (char[] row : board) {
            Arrays.fill(row, '.');
        }

        Set<Integer> cols = new HashSet<>();
        Set<Integer> posDiag = new HashSet<>(); // r + c
        Set<Integer> negDiag = new HashSet<>(); // r - c

        backtrack(0, n, board, cols, posDiag, negDiag, result);
        return result;
    }

    private void backtrack(int r, int n, char[][] board,
                           Set<Integer> cols, Set<Integer> posDiag, Set<Integer> negDiag,
                           List<List<String>> result) {
        if (r == n) {
            List<String> configuration = new ArrayList<>();
            for (char[] row : board) {
                configuration.add(new String(row));
            }
            result.add(configuration);
            return;
        }

        for (int c = 0; c < n; c++) {
            if (cols.contains(c) || posDiag.contains(r + c) || negDiag.contains(r - c)) {
                continue;
            }

            board[r][c] = 'Q';
            cols.add(c);
            posDiag.add(r + c);
            negDiag.add(r - c);

            backtrack(r + 1, n, board, cols, posDiag, negDiag, result);

            board[r][c] = '.';
            cols.remove(c);
            posDiag.remove(r + c);
            negDiag.remove(r - c);
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        List<List<String>> res = s.solveNQueens(4);
        System.out.println("Solutions count: " + res.size());
        for (List<String> board : res) {
            System.out.println(board);
        }
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to place `n` queens on an `n × n` board so that no two attack each other. That means no shared **row**, **column** or **diagonal**.

**Key insights:**
- **One queen per row.** Place the queens **row by row**, which handles the row rule automatically.
- **O(1) conflict checks** using three sets:
  - `cols`: columns already used.
  - `posDiag` (`r + c`): every cell on a "/" anti-diagonal has the same `r + c`.
  - `negDiag` (`r - c`): every cell on a "\" diagonal has the same `r - c`.
- Backtrack: place a queen, recurse to the next row, then remove the queen and its set entries.

**Pattern:** Backtracking with constraint sets.

#### 2. Algorithm Walkthrough
1. Fill the board with `'.'`, then call `backtrack(r = 0)`.
2. `backtrack(r)`:
   - If `r == n`, every row has a queen. Turn each row into a string and record the board.
   - For each column `c`:
     - Skip it if `c`, `r + c` or `r - c` is already used.
     - Place `'Q'` and add `c`, `r+c` and `r-c` to the sets.
     - Recurse with `r + 1`.
     - Undo: put back `'.'` and remove the three entries.

**Dry run:** `n = 4`, first solution

| Row | Columns tried | Placed | Reason |
|-----|---------------|--------|--------|
| 0 | 0 | c=0 | - |
| 1 | 0 ✘ col, 1 ✘ diag, 2 | c=2 | - |
| 2 | 0..3 all ✘ | - | **dead end**, so backtrack and move row 1 to c=3 |
| 1 | 3 | c=3 | - |
| 2 | 1 | c=1 | - |
| 3 | 0..3 all ✘ | - | dead end, so backtrack to row 0 and move to c=1 |
| 0 | 1 | c=1 | - |
| 1 | 3 | c=3 | - |
| 2 | 0 | c=0 | - |
| 3 | 2 | c=2 | ✔ `[".Q..", "...Q", "Q...", "..Q."]` |

The search continues and finds the mirror solution `["..Q.", "Q...", "...Q", ".Q.."]`. `n = 4` has 2 solutions in total.

#### 3. Complexity Analysis
- **Time Complexity:** O(n!). Row 0 has n options, row 1 at most n-1 that do not conflict, and so on. Copying each solution costs O(n²).
- **Space Complexity:** O(n²) for the board, plus O(n) for the sets and the recursion depth.

<a id="cat-graphs"></a>

# Graphs

<a id="problem-80"></a>

## 80. Number of Islands

**LeetCode:** [200. Number of Islands](https://leetcode.com/problems/number-of-islands/)

[Back to Index](#index)

### Problem Description
Given an `m x n` 2D binary grid `grid` which represents a map of `'1'`s (land) and `'0'`s (water), return the number of islands. An island is surrounded by water and is formed by connecting adjacent lands horizontally or vertically.

#### Example 1:
```text
Input: grid = grid
Output: 1
```

#### Constraints:
- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 200`

### Solution
```java
import java.util.*;

class Solution {
    public int numIslands(char[][] grid) {
        if (grid == null || grid.length == 0) return 0;
        int m = grid.length, n = grid[0].length;
        int count = 0;

        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {
                if (grid[r][c] == '1') {
                    count++;
                    dfs(grid, r, c);
                }
            }
        }
        return count;
    }

    private void dfs(char[][] grid, int r, int c) {
        if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] != '1') {
            return;
        }
        grid[r][c] = '0'; // mark visited
        dfs(grid, r + 1, c);
        dfs(grid, r - 1, c);
        dfs(grid, r, c + 1);
        dfs(grid, r, c - 1);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        char[][] grid = {
            {'1', '1', '1', '1', '0'},
            {'1', '1', '0', '1', '0'},
            {'1', '1', '0', '0', '0'},
            {'0', '0', '0', '0', '0'}
        };
        System.out.println(s.numIslands(grid)); // Expected: 1
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
An island is a group of `'1'` cells connected **horizontally or vertically**. Counting islands means counting **connected components** in the grid graph.

**Key insight (flood fill):** scan the grid. When an unvisited `'1'` appears, it belongs to a **new island**, so add 1 to the count. Then **sink** the whole island with DFS by turning every connected `'1'` into `'0'`. None of those cells will be counted again. Changing the grid in place works as the visited marker.

**Pattern:** Grid DFS / flood fill. BFS or Union-Find also work.

#### 2. Algorithm Walkthrough
1. For every cell `(r, c)`: if `grid[r][c] == '1'`, do `count++` and call `dfs(r, c)`.
2. `dfs(r, c)`:
   - Return if the cell is out of bounds or not `'1'`.
   - Set `grid[r][c] = '0'`.
   - Recurse into the 4 neighbours.
3. Return `count`.

**Dry run:**
```text
1 1 0 0 0
1 1 0 0 0
0 0 1 0 0
0 0 0 1 1
```
| Scan finds | count | DFS sinks |
|------------|-------|-----------|
| (0,0) | 1 | (0,0), (1,0), (1,1), (0,1) |
| (2,2) | 2 | (2,2) |
| (3,3) | 3 | (3,3), (3,4) |

Result: **3**. In the first example from the problem statement, all the `1`s are connected, so the result is 1.

#### 3. Complexity Analysis
- **Time Complexity:** O(M · N). Each cell is scanned once, and each land cell is sunk exactly once.
- **Space Complexity:** O(M · N) recursion depth in the worst case, for example when the whole grid is land in a snake shape. BFS uses O(min(M, N)) queue space.

<a id="problem-81"></a>

## 81. Clone Graph

**LeetCode:** [133. Clone Graph](https://leetcode.com/problems/clone-graph/)

[Back to Index](#index)

### Problem Description
Given a reference of a node in a connected undirected graph, return a deep copy (clone) of the graph. Each node in the graph contains a value (`val`) and a list of its neighbors (`List<Node>`).

#### Example 1:
```text
Input: adjList = [[2, 4], [1, 3], [2, 4], [1, 3]]
Explanation: node 1 is connected to 2 and 4, node 2 to 1 and 3, node 3 to 2 and 4, node 4 to 1 and 3.
Output: [[2, 4], [1, 3], [2, 4], [1, 3]]
Explanation: the clone has the same structure, but every node is a new object.
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    static class Node {
        public int val;
        public List<Node> neighbors;
        public Node() {
            val = 0;
            neighbors = new ArrayList<>();
        }
        public Node(int _val) {
            val = _val;
            neighbors = new ArrayList<>();
        }
        public Node(int _val, ArrayList<Node> _neighbors) {
            val = _val;
            neighbors = _neighbors;
        }
    }

    private Map<Node, Node> visited = new HashMap<>();

    public Node cloneGraph(Node node) {
        if (node == null) return null;
        if (visited.containsKey(node)) {
            return visited.get(node);
        }

        Node cloneNode = new Node(node.val);
        visited.put(node, cloneNode);

        for (Node neighbor : node.neighbors) {
            cloneNode.neighbors.add(cloneGraph(neighbor));
        }

        return cloneNode;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        Node node1 = new Node(1);
        Node node2 = new Node(2);
        Node node3 = new Node(3);
        Node node4 = new Node(4);
        node1.neighbors.add(node2);
        node1.neighbors.add(node4);
        node2.neighbors.add(node1);
        node2.neighbors.add(node3);
        node3.neighbors.add(node2);
        node3.neighbors.add(node4);
        node4.neighbors.add(node1);
        node4.neighbors.add(node3);

        Node cloned = s.cloneGraph(node1);
        System.out.println(cloned.val + " with " + cloned.neighbors.size() + " neighbors"); // Expected: 1 with 2 neighbors
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A graph can contain **cycles** (for example 1–2–3–4–1), so a naive recursive copy would loop forever. Each node must also be cloned **exactly once**, even when many nodes point to it.

**Key insight:** keep a map from **original node → clone**. It works as both:
- A **visited set**: if a node is already in the map, return its existing clone instead of recursing again.
- A **lookup** that points each cloned neighbour list at the correct clones.

**Order matters:** put the clone into the map **before** recursing into the neighbours. When a cycle leads back to this node, the clone already exists, which breaks the infinite loop.

**Pattern:** DFS + hash map (graph cloning).

#### 2. Algorithm Walkthrough
1. If `node == null`, return `null`.
2. If `visited` contains `node`, return `visited.get(node)`.
3. Create `cloneNode = new Node(node.val)` and immediately `visited.put(node, cloneNode)`.
4. For each neighbour, add `cloneGraph(neighbor)` to `cloneNode.neighbors`.
5. Return `cloneNode`.

**Dry run:** `adjList = [[2, 4], [1, 3], [2, 4], [1, 3]]` (a square: 1–2–3–4–1)

| Call | Action |
|------|--------|
| clone(1) | create 1', then go to neighbour 2 |
| clone(2) | create 2', then neighbour 1 is already in the map, so return 1'. Then go to neighbour 3 |
| clone(3) | create 3', then 2 is in the map, so 2'. Then go to neighbour 4 |
| clone(4) | create 4', then 1 → 1' and 3 → 3' (both in the map) |
| back in 1 | the second neighbour is 4, which is in the map, so 4' |

Result: 1' has neighbours [2', 4'], 2' has [1', 3'], 3' has [2', 4'] and 4' has [1', 3']. This is a deep copy with the same structure.

#### 3. Complexity Analysis
- **Time Complexity:** O(V + E). Each node is cloned once, and each edge is followed once from each end.
- **Space Complexity:** O(V) for the map and for the recursion depth.

<a id="problem-82"></a>

## 82. Max Area of Island

**LeetCode:** [695. Max Area of Island](https://leetcode.com/problems/max-area-of-island/)

[Back to Index](#index)

### Problem Description
Given an `m x n` binary matrix `grid`, an island is a group of `1`'s (representing land) connected 4-directionally. Return the maximum area of an island in `grid`. If there is no island, return `0`.

#### Example 1:
```text
Input: grid = grid
Output: 6
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public int maxAreaOfIsland(int[][] grid) {
        if (grid == null || grid.length == 0) return 0;
        int m = grid.length, n = grid[0].length;
        int maxArea = 0;

        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {
                if (grid[r][c] == 1) {
                    maxArea = Math.max(maxArea, dfs(grid, r, c));
                }
            }
        }
        return maxArea;
    }

    private int dfs(int[][] grid, int r, int c) {
        if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] != 1) {
            return 0;
        }
        grid[r][c] = 0; // mark visited
        return 1 + dfs(grid, r + 1, c) + dfs(grid, r - 1, c) + dfs(grid, r, c + 1) + dfs(grid, r, c - 1);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] grid = {
            {0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0},
            {0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 0, 0, 0},
            {0, 1, 1, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0},
            {0, 1, 0, 0, 1, 1, 0, 0, 1, 0, 1, 0, 0},
            {0, 1, 0, 0, 1, 1, 0, 0, 1, 1, 1, 0, 0},
            {0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0},
            {0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 0, 0, 0},
            {0, 0, 0, 0, 0, 0, 0, 1, 1, 0, 0, 0, 0}
        };
        System.out.println(s.maxAreaOfIsland(grid)); // Expected: 6
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
This is a variation of **Number of Islands** (problem 80). Instead of counting islands, find the **size of the biggest island**.

**Key insight:** let the flood-fill DFS **return the number of cells it sinks**. Each cell adds `1 + (the sizes returned by its 4 neighbours)`. Cells that are water, out of bounds or already visited return 0. Track the largest return value across all the starting cells.

**Pattern:** Grid DFS that returns the component size.

#### 2. Algorithm Walkthrough
1. For each cell with `grid[r][c] == 1`, set `maxArea = max(maxArea, dfs(r, c))`.
2. `dfs(r, c)`:
   - Return 0 if the cell is out of bounds or not 1.
   - Set `grid[r][c] = 0` (visited).
   - Return `1 + dfs(down) + dfs(up) + dfs(right) + dfs(left)`.
3. Return `maxArea`.

**Dry run:** a small grid
```text
1 1 0
0 1 0
0 0 1
1 1 1
```
| Start | Cells sunk | Area | maxArea |
|-------|------------|------|---------|
| (0,0) | (0,0), (0,1), (1,1) | 3 | 3 |
| (2,2) | (2,2), (3,2), (3,1), (3,0) | 4 | **4** |

Result: **4**. On the 8×13 grid in the problem statement, the result is **6**.

#### 3. Complexity Analysis
- **Time Complexity:** O(M · N). Every cell is visited a constant number of times.
- **Space Complexity:** O(M · N) recursion depth in the worst case, when one island fills the grid.

<a id="problem-83"></a>

## 83. Pacific Atlantic Water Flow

**LeetCode:** [417. Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/)

[Back to Index](#index)

### Problem Description
Given an `m x n` matrix of non-negative integers `heights` representing the height of each unit cell in a continent, water can flow from any cell adjacent to the Pacific Ocean (top and left borders) into the Pacific, and adjacent to the Atlantic Ocean (bottom and right borders) into the Atlantic. Water flows to neighboring cells directly north, south, east, and west if the neighboring cell's height is less than or equal to the current cell's height. Return a list of grid coordinates `[r, c]` where water can flow to both oceans.

#### Example 1:
```text
Input: heights = heights
Output: [[0, 4], [1, 3], [1, 4], [2, 2], [3, 0], [3, 1], [4, 0]]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public List<List<Integer>> pacificAtlantic(int[][] heights) {
        List<List<Integer>> result = new ArrayList<>();
        if (heights == null || heights.length == 0 || heights[0].length == 0) return result;

        int m = heights.length, n = heights[0].length;
        boolean[][] pacific = new boolean[m][n];
        boolean[][] atlantic = new boolean[m][n];

        for (int r = 0; r < m; r++) {
            dfs(heights, pacific, r, 0, heights[r][0]);
            dfs(heights, atlantic, r, n - 1, heights[r][n - 1]);
        }
        for (int c = 0; c < n; c++) {
            dfs(heights, pacific, 0, c, heights[0][c]);
            dfs(heights, atlantic, m - 1, c, heights[m - 1][c]);
        }

        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {
                if (pacific[r][c] && atlantic[r][c]) {
                    result.add(Arrays.asList(r, c));
                }
            }
        }
        return result;
    }

    private void dfs(int[][] heights, boolean[][] ocean, int r, int c, int prevHeight) {
        if (r < 0 || r >= heights.length || c < 0 || c >= heights[0].length) return;
        if (ocean[r][c] || heights[r][c] < prevHeight) return;

        ocean[r][c] = true;
        int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        for (int[] d : dirs) {
            dfs(heights, ocean, r + d[0], c + d[1], heights[r][c]);
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] heights = {
            {1, 2, 2, 3, 5},
            {3, 2, 3, 4, 4},
            {2, 4, 5, 3, 1},
            {6, 7, 1, 4, 5},
            {5, 1, 1, 2, 4}
        };
        System.out.println(s.pacificAtlantic(heights));
        // Expected: [[0, 4], [1, 3], [1, 4], [2, 2], [3, 0], [3, 1], [4, 0]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Water flows from a cell to a neighbour whose height is **less than or equal to** its own. The task is to find every cell that can reach **both** the Pacific (top and left edges) and the Atlantic (bottom and right edges).

**Brute force:** run a DFS from every cell to check whether it reaches each ocean. That is O((M·N)²).

**Key insight (reverse the flow):** start from the oceans and go **uphill**. Every border cell next to the Pacific can drain into it. From there, move to any neighbour with **height ≥ the current height**, because water could flow from that neighbour down to here. All the cells this search reaches can drain into the Pacific. Do the same for the Atlantic, then return the cells marked in **both** grids.

Each ocean needs only one multi-source search, and each cell is visited at most once per ocean.

**Pattern:** Multi-source DFS/BFS from the borders (reverse search).

#### 2. Algorithm Walkthrough
1. Create two grids: `pacific[m][n]` and `atlantic[m][n]`.
2. For each row `r`, start `dfs` from `(r, 0)` for the Pacific and from `(r, n-1)` for the Atlantic.
3. For each column `c`, start `dfs` from `(0, c)` for the Pacific and from `(m-1, c)` for the Atlantic.
4. `dfs(ocean, r, c, prevHeight)`:
   - Return if the cell is out of bounds, already marked, or `heights[r][c] < prevHeight`. Water cannot flow uphill from here.
   - Mark the cell, then recurse into the 4 neighbours with `prevHeight = heights[r][c]`.
5. Collect the cells where `pacific && atlantic`.

**Dry run:** the standard 5×5 example
```text
1 2 2 3 5
3 2 3 4 4
2 4 5 3 1
6 7 1 4 5
5 1 1 2 4
```
- `(2,2)` (height 5) is reached from **both** oceans by climbing:
  - Pacific: left-edge `(2,0)=2`, then `(2,1)=4`, then `(2,2)=5` (2 ≤ 4 ≤ 5).
  - Atlantic: right-edge `(2,4)=1`, then `(2,3)=3`, then `(2,2)=5` (1 ≤ 3 ≤ 5).
- `(1,1)` (height 2) is **not** in the answer. Every neighbour of it is higher, so no climb from either border can step down to it.
- `(0,4)` is in the answer: it is on both the top edge (Pacific) and the right edge (Atlantic).
- `(4,0)` is in the answer: it is on both the left edge (Pacific) and the bottom edge (Atlantic).

Result: `[[0, 4], [1, 3], [1, 4], [2, 2], [3, 0], [3, 1], [4, 0]]`

#### 3. Complexity Analysis
- **Time Complexity:** O(M · N). Each cell is marked at most once per ocean, and each cell checks 4 neighbours.
- **Space Complexity:** O(M · N) for the two boolean grids and the recursion depth in the worst case.

<a id="problem-84"></a>

## 84. Surrounded Regions

**LeetCode:** [130. Surrounded Regions](https://leetcode.com/problems/surrounded-regions/)

[Back to Index](#index)

### Problem Description
Given an `m x n` matrix `board` containing `'X'` and `'O'`, capture all regions that are 4-directionally surrounded by `'X'`. A region is captured by flipping all `'O'`s into `'X'`s in that surrounded region. Any `'O'` connected to the boundary is not captured.

#### Example 1:
```text
Input: board = [["X","X","X","X"],
         ["X","O","O","X"],
         ["X","X","O","X"],
         ["X","O","X","X"]]
Output: [["X","X","X","X"],
        ["X","X","X","X"],
        ["X","X","X","X"],
        ["X","O","X","X"]]
Explanation: the "O" in the bottom row is on the border, so it is not captured.
```

#### Constraints:
- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 200`

### Solution
```java
import java.util.*;

class Solution {
    public void solve(char[][] board) {
        if (board == null || board.length == 0 || board[0].length == 0) return;
        int m = board.length, n = board[0].length;

        for (int r = 0; r < m; r++) {
            if (board[r][0] == 'O') dfs(board, r, 0);
            if (board[r][n - 1] == 'O') dfs(board, r, n - 1);
        }
        for (int c = 0; c < n; c++) {
            if (board[0][c] == 'O') dfs(board, 0, c);
            if (board[m - 1][c] == 'O') dfs(board, m - 1, c);
        }

        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {
                if (board[r][c] == 'O') {
                    board[r][c] = 'X';
                } else if (board[r][c] == 'T') {
                    board[r][c] = 'O';
                }
            }
        }
    }

    private void dfs(char[][] board, int r, int c) {
        if (r < 0 || r >= board.length || c < 0 || c >= board[0].length || board[r][c] != 'O') {
            return;
        }
        board[r][c] = 'T'; // Mark connected border region as temporary safe
        dfs(board, r + 1, c);
        dfs(board, r - 1, c);
        dfs(board, r, c + 1);
        dfs(board, r, c - 1);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        char[][] board = {
            {'X', 'X', 'X', 'X'},
            {'X', 'O', 'O', 'X'},
            {'X', 'X', 'O', 'X'},
            {'X', 'O', 'X', 'X'}
        };
        s.solve(board);
        System.out.println(Arrays.deepToString(board));
        // Expected: [[X, X, X, X], [X, X, X, X], [X, X, X, X], [X, O, X, X]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Every `'O'` region that is **fully enclosed** by `'X'` must be changed to `'X'`. An `'O'` region that **touches the border** cannot be enclosed.

**Key insight (work from the border):** instead of checking whether each region is enclosed, find the regions that are **safe**. These are exactly the `'O'`s connected to a border `'O'`.
1. From every border `'O'`, flood fill and mark the connected cells as **temporarily safe** (`'T'`).
2. Any `'O'` that is still left could not reach the border, so it is **surrounded**. Change it to `'X'`.
3. Change every `'T'` back to `'O'`.

**Pattern:** Border-first DFS flood fill (a three-state marking).

#### 2. Algorithm Walkthrough
1. For every border cell in the first and last column and the first and last row: if it is `'O'`, call `dfs`.
2. `dfs(r, c)`: return if the cell is out of bounds or not `'O'`. Otherwise set it to `'T'` and recurse into the 4 neighbours.
3. Final pass over the board: `'O'` becomes `'X'` (captured), and `'T'` becomes `'O'` (restored).

**Dry run:**
```text
Input        After border DFS     Final
X X X X      X X X X              X X X X
X O O X      X O O X              X X X X
X X O X      X X O X              X X X X
X O X X      X T X X              X O X X
```
- The only border `'O'` is `(3,1)`. Its DFS marks only that cell, because its neighbours are `'X'`.
- The inner `'O'`s at `(1,1)`, `(1,2)` and `(2,2)` were never reached, so they are captured.

Result: `[[X, X, X, X], [X, X, X, X], [X, X, X, X], [X, O, X, X]]`

#### 3. Complexity Analysis
- **Time Complexity:** O(M · N). Each cell is visited at most once by the DFS and once by the final pass.
- **Space Complexity:** O(M · N) recursion depth in the worst case, for example when the board is almost all `'O'`. The board is changed in place.

<a id="problem-85"></a>

## 85. Rotting Oranges

**LeetCode:** [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)

[Back to Index](#index)

### Problem Description
You are given an `m x n` grid where each cell can have one of three values: `0` representing an empty cell, `1` representing a fresh orange, or `2` representing a rotten orange. Every minute, any fresh orange 4-directionally adjacent to a rotten orange becomes rotten. Return the minimum number of minutes that must elapse until no cell has a fresh orange, or `-1` if impossible.

#### Example 1:
```text
Input: grid = grid
Output: 4
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public int orangesRotting(int[][] grid) {
        if (grid == null || grid.length == 0) return 0;
        int m = grid.length, n = grid[0].length;
        Queue<int[]> queue = new LinkedList<>();
        int freshCount = 0;

        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {
                if (grid[r][c] == 2) {
                    queue.offer(new int[]{r, c});
                } else if (grid[r][c] == 1) {
                    freshCount++;
                }
            }
        }

        if (freshCount == 0) return 0;
        int minutes = 0;
        int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

        while (!queue.isEmpty() && freshCount > 0) {
            int size = queue.size();
            for (int i = 0; i < size; i++) {
                int[] curr = queue.poll();
                int r = curr[0], c = curr[1];
                for (int[] d : dirs) {
                    int nr = r + d[0], nc = c + d[1];
                    if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                        grid[nr][nc] = 2;
                        freshCount--;
                        queue.offer(new int[]{nr, nc});
                    }
                }
            }
            minutes++;
        }

        return freshCount == 0 ? minutes : -1;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] grid = {
            {2, 1, 1},
            {1, 1, 0},
            {0, 1, 1}
        };
        System.out.println(s.orangesRotting(grid)); // Expected: 4
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Every minute, each rotten orange makes its fresh neighbours (up, down, left and right) rotten. The task is to find the minimum number of minutes until no fresh orange is left, or return -1 if that is impossible.

**Key insight (multi-source BFS):** the rot spreads in **waves** from **all the initially rotten oranges at the same time**. BFS processes one wave per level. Putting every rotten orange in the queue at the start gives each orange the minute when the **nearest** rotten orange reaches it. The number of BFS levels needed is the answer.

A `freshCount` counter tracks how many fresh oranges remain. If it is still positive at the end, some fresh oranges were never reachable, so the answer is -1.

**Pattern:** Multi-source BFS, level by level.

#### 2. Algorithm Walkthrough
1. Scan the grid. Add every rotten cell to the queue and count the fresh cells.
2. If `freshCount == 0`, return 0.
3. While the queue is not empty and `freshCount > 0`:
   - Process exactly `size = queue.size()` cells. That is the current wave.
   - For each neighbour that is fresh: make it rotten (`2`), do `freshCount--`, and add it to the queue.
   - Then `minutes++`.
4. Return `minutes` if `freshCount == 0`, otherwise -1.

The loop condition includes `freshCount > 0`, so no extra minute is counted for a final wave that infects nothing.

**Dry run:** `grid = [[2, 1, 1], [1, 1, 0], [0, 1, 1]]`

| Minute | Newly rotten | fresh left |
|--------|--------------|------------|
| start | - | 6 |
| 1 | (0,1), (1,0) | 4 |
| 2 | (0,2), (1,1) | 2 |
| 3 | (2,1) | 1 |
| 4 | (2,2) | 0 |

Result: **4**

#### 3. Complexity Analysis
- **Time Complexity:** O(M · N). Each cell enters the queue at most once and checks 4 neighbours.
- **Space Complexity:** O(M · N) for the queue in the worst case.

<a id="problem-86"></a>

## 86. Walls and Gates

**LeetCode:** [286. Walls and Gates](https://leetcode.com/problems/walls-and-gates/) (LeetCode Premium)

[Back to Index](#index)

### Problem Description
You are given an `m x n` grid initialized with `-1` (a wall or obstacle), `0` (a gate), and `2147483647` / `INF` (an empty room). Fill each empty room with the distance to its nearest gate. If it is impossible to reach a gate, leave it as `INF`.

#### Example 1:
```text
Input: rooms = [[INF,  -1,   0, INF],
         [INF, INF, INF,  -1],
         [INF,  -1, INF,  -1],
         [  0,  -1, INF, INF]]   (INF = 2147483647)
Output: [[3, -1, 0, 1],
        [2,  2, 1, -1],
        [1, -1, 2, -1],
        [0, -1, 3,  4]]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public void wallsAndGates(int[][] rooms) {
        if (rooms == null || rooms.length == 0) return;
        int m = rooms.length, n = rooms[0].length;
        Queue<int[]> queue = new LinkedList<>();

        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {
                if (rooms[r][c] == 0) {
                    queue.offer(new int[]{r, c});
                }
            }
        }

        int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        while (!queue.isEmpty()) {
            int[] curr = queue.poll();
            int r = curr[0], c = curr[1];

            for (int[] d : dirs) {
                int nr = r + d[0], nc = c + d[1];
                if (nr >= 0 && nr < m && nc >= 0 && nc < n && rooms[nr][nc] == 2147483647) {
                    rooms[nr][nc] = rooms[r][c] + 1;
                    queue.offer(new int[]{nr, nc});
                }
            }
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int INF = 2147483647;
        int[][] rooms = {
            {INF,  -1,  0, INF},
            {INF, INF, INF,  -1},
            {INF,  -1, INF,  -1},
            {  0,  -1, INF, INF}
        };
        s.wallsAndGates(rooms);
        System.out.println(Arrays.deepToString(rooms));
        // Expected: [[3, -1, 0, 1], [2, 2, 1, -1], [1, -1, 2, -1], [0, -1, 3, 4]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Each empty room (`INF = 2147483647`) must be filled with the distance to its **nearest gate** (`0`). Walls (`-1`) cannot be passed through.

**Brute force:** run a BFS from every room, which is O((M·N)²).

**Key insight (multi-source BFS from the gates):** put **all the gates in the queue at once**. BFS expands in layers of increasing distance, so the **first time** a room is reached, it is reached from its nearest gate. The room's value then changes from INF to a real distance. That change also marks it as visited, so it is never updated again.

**Pattern:** Multi-source BFS (shortest distance on an unweighted grid).

#### 2. Algorithm Walkthrough
1. Add every cell with `rooms[r][c] == 0` to the queue.
2. While the queue is not empty:
   - Poll `(r, c)`.
   - For each in-bounds neighbour still equal to INF: set `rooms[nr][nc] = rooms[r][c] + 1` and add it to the queue.
3. Walls (`-1`) and rooms that already have a distance fail the `== INF` check, so they are skipped.

**Dry run:**
```text
INF  -1   0  INF          3  -1   0   1
INF INF INF  -1     →     2   2   1  -1
INF  -1 INF  -1           1  -1   2  -1
  0  -1 INF INF           0  -1   3   4
```
- Wave 0: the gates (0,2) and (3,0).
- Wave 1: (0,3), (1,2) and (2,0) get 1.
- Wave 2: (1,1), (2,2) and (1,0) get 2.
- Wave 3: (0,0) and (3,2) get 3.
- Wave 4: (3,3) gets 4.

#### 3. Complexity Analysis
- **Time Complexity:** O(M · N). Each room is assigned and added to the queue at most once.
- **Space Complexity:** O(M · N) for the queue in the worst case.

<a id="problem-87"></a>

## 87. Course Schedule

**LeetCode:** [207. Course Schedule](https://leetcode.com/problems/course-schedule/)

[Back to Index](#index)

### Problem Description
There are a total of `numCourses` courses you have to take, labeled from `0` to `numCourses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [a, b]` indicates that you must take course `b` first if you want to take course `a`. Return `true` if you can finish all courses, or `false` otherwise.

#### Example 1:
```text
Input: numCourses = numCourses, prerequisites = prerequisites
Output: true
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<List<Integer>> adj = new ArrayList<>();
        int[] inDegree = new int[numCourses];
        for (int i = 0; i < numCourses; i++) {
            adj.add(new ArrayList<>());
        }

        for (int[] pre : prerequisites) {
            adj.get(pre[1]).add(pre[0]);
            inDegree[pre[0]]++;
        }

        Queue<Integer> queue = new LinkedList<>();
        for (int i = 0; i < numCourses; i++) {
            if (inDegree[i] == 0) {
                queue.offer(i);
            }
        }

        int count = 0;
        while (!queue.isEmpty()) {
            int course = queue.poll();
            count++;

            for (int next : adj.get(course)) {
                inDegree[next]--;
                if (inDegree[next] == 0) {
                    queue.offer(next);
                }
            }
        }

        return count == numCourses;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int numCourses = 2;
        int[][] prerequisites = {{1, 0}};
        System.out.println(s.canFinish(numCourses, prerequisites)); // Expected: true
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Courses and prerequisites form a **directed graph**, with an edge `pre[1] → pre[0]` meaning "take `pre[1]` before `pre[0]`". All the courses can be finished **if and only if the graph has no cycle**, that is, it is a DAG.

**Key insight (Kahn's algorithm):** a course with **in-degree 0** has no unmet prerequisites, so it can be taken now. Taking it removes its outgoing edges. That lowers the in-degree of the courses that depend on it, and some of them may reach 0. Repeat this. If a cycle exists, the courses on it **never reach in-degree 0**, so the number of processed courses stays below `numCourses`.

**Pattern:** Topological sort (BFS / Kahn's algorithm). DFS with three colours also detects cycles.

#### 2. Algorithm Walkthrough
1. Build the adjacency list `adj[pre[1]].add(pre[0])` and count `inDegree[pre[0]]++`.
2. Add every course with `inDegree == 0` to the queue.
3. While the queue is not empty:
   - Poll `course` and do `count++`.
   - For each `next` in `adj[course]`: `inDegree[next]--`, and if it becomes 0, add `next` to the queue.
4. Return `count == numCourses`.

**Dry run 1:** `numCourses = 2`, `prerequisites = [[1, 0]]`
- Edge `0 → 1`, so `inDegree = [0, 1]` and the queue is `[0]`.
- Poll 0 (count = 1), then `inDegree[1]` becomes 0, so 1 is added.
- Poll 1 (count = 2). Since 2 == 2, the result is **true**.

**Dry run 2:** `prerequisites = [[1, 0], [0, 1]]`
- `inDegree = [1, 1]`, so the queue starts empty, and `count = 0 ≠ 2`. The result is **false** (a cycle).

#### 3. Complexity Analysis
- **Time Complexity:** O(V + E), where V is `numCourses` and E is the number of prerequisites. Building the graph is O(E). Each course is added to the queue once, and each edge is relaxed once.
- **Space Complexity:** O(V + E) for the adjacency list, the in-degree array and the queue.

<a id="problem-88"></a>

## 88. Course Schedule II

**LeetCode:** [210. Course Schedule II](https://leetcode.com/problems/course-schedule-ii/)

[Back to Index](#index)

### Problem Description
There are a total of `numCourses` courses labeled from `0` to `numCourses - 1`. Given `prerequisites` where `prerequisites[i] = [a, b]`, return the ordering of courses you should take to finish all courses. If impossible, return an empty array.

#### Example 1:
```text
Input: numCourses = numCourses, prerequisites = prerequisites
Output: [0, 1, 2, 3] (or [0, 2, 1, 3])
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        List<List<Integer>> adj = new ArrayList<>();
        int[] inDegree = new int[numCourses];
        for (int i = 0; i < numCourses; i++) {
            adj.add(new ArrayList<>());
        }

        for (int[] pre : prerequisites) {
            adj.get(pre[1]).add(pre[0]);
            inDegree[pre[0]]++;
        }

        Queue<Integer> queue = new LinkedList<>();
        for (int i = 0; i < numCourses; i++) {
            if (inDegree[i] == 0) {
                queue.offer(i);
            }
        }

        int[] order = new int[numCourses];
        int idx = 0;
        while (!queue.isEmpty()) {
            int course = queue.poll();
            order[idx++] = course;

            for (int next : adj.get(course)) {
                inDegree[next]--;
                if (inDegree[next] == 0) {
                    queue.offer(next);
                }
            }
        }

        return idx == numCourses ? order : new int[0];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int numCourses = 4;
        int[][] prerequisites = {{1, 0}, {2, 0}, {3, 1}, {3, 2}};
        System.out.println(Arrays.toString(s.findOrder(numCourses, prerequisites)));
        // Expected: [0, 1, 2, 3] (or [0, 2, 1, 3])
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
This is the same graph as **Course Schedule** (problem 87), but now the task is to return an **actual valid order**.

**Key insight:** in Kahn's algorithm, the order in which courses **leave the queue** is a **topological order**. A course is added to the queue only after all its prerequisites have been processed. So writing down each polled course gives a valid schedule. If fewer than `numCourses` courses are written, there is a cycle, and the code returns an empty array.

**Pattern:** Topological sort (Kahn's algorithm) that records the order.

#### 2. Algorithm Walkthrough
1. Build `adj` and `inDegree` as in problem 87.
2. Add every course with in-degree 0 to the queue.
3. While the queue is not empty: poll `course`, set `order[idx++] = course`, then lower the in-degree of its neighbours and add any that reach 0.
4. Return `order` if `idx == numCourses`, otherwise `new int[0]`.

**Dry run:** `numCourses = 4`, `prerequisites = [[1, 0], [2, 0], [3, 1], [3, 2]]`
- The edges are `0→1`, `0→2`, `1→3` and `2→3`, so `inDegree = [0, 1, 1, 2]`.

| Poll | order | In-degree updates | Queue |
|------|-------|-------------------|-------|
| 0 | [0] | 1 → 0, 2 → 0 | [1, 2] |
| 1 | [0, 1] | 3: 2 → 1 | [2] |
| 2 | [0, 1, 2] | 3: 1 → 0 | [3] |
| 3 | [0, 1, 2, 3] | - | [] |

Result: `[0, 1, 2, 3]`. The order `[0, 2, 1, 3]` is also valid.

#### 3. Complexity Analysis
- **Time Complexity:** O(V + E).
- **Space Complexity:** O(V + E) for the graph, the in-degree array, the queue and the output.

<a id="problem-89"></a>

## 89. Redundant Connection

**LeetCode:** [684. Redundant Connection](https://leetcode.com/problems/redundant-connection/)

[Back to Index](#index)

### Problem Description
A graph is given as a tree of `n` nodes labeled from `1` to `n`, with one additional edge added. Return an edge that can be removed so that the resulting graph is a tree of `n` nodes. If there are multiple answers, return the answer that occurs last in the input.

#### Example 1:
```text
Input: edges = edges
Output: [2, 3]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public int[] findRedundantConnection(int[][] edges) {
        int n = edges.length;
        int[] parent = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            parent[i] = i;
        }

        for (int[] edge : edges) {
            int root1 = find(parent, edge[0]);
            int root2 = find(parent, edge[1]);

            if (root1 == root2) {
                return edge;
            }
            parent[root1] = root2;
        }

        return new int[0];
    }

    private int find(int[] parent, int node) {
        if (parent[node] != node) {
            parent[node] = find(parent, parent[node]); // Path compression
        }
        return parent[node];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] edges = {{1, 2}, {1, 3}, {2, 3}};
        System.out.println(Arrays.toString(s.findRedundantConnection(edges))); // Expected: [2, 3]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A tree with `n` nodes has `n - 1` edges. The input has `n` edges, so exactly **one edge creates a cycle**. The task is to return the **last** edge in the input that can be removed to leave a tree.

**Key insight (Union-Find):** process the edges in order and keep track of the connected components.
- If an edge connects nodes in **different** components, merge the components.
- If its two nodes are **already in the same component**, there is already a path between them. This edge closes a cycle, so it is the redundant edge. Edges are checked in input order, so the first edge that fails this test is also the last edge of the cycle in the input, which is the answer the problem asks for.

**Path compression** in `find` makes each later lookup almost O(1).

**Pattern:** Union-Find (Disjoint Set Union) for detecting cycles.

#### 2. Algorithm Walkthrough
1. Set `parent[i] = i` for `1..n`. The nodes are 1-indexed.
2. For each edge `(u, v)`:
   - `root1 = find(u)` and `root2 = find(v)`.
   - If `root1 == root2`, return this edge.
   - Otherwise do `parent[root1] = root2` (union).
3. `find(x)`: if `parent[x] != x`, set `parent[x] = find(parent[x])` (path compression). Then return `parent[x]`.

**Dry run:** `edges = [[1, 2], [1, 3], [2, 3]]`

| Edge | find(u) | find(v) | Action | parent |
|------|---------|---------|--------|--------|
| [1, 2] | 1 | 2 | union, so 1 → 2 | [_, 2, 2, 3] |
| [1, 3] | 2 | 3 | union, so 2 → 3 | [_, 2, 3, 3] |
| [2, 3] | 3 | 3 | **same root** | return [2, 3] |

Result: `[2, 3]`

#### 3. Complexity Analysis
- **Time Complexity:** O(n · α(n)) when combined with union by rank. α is the inverse Ackermann function, which is at most 4 for any realistic n. With path compression only, as in this code, the amortized cost is O(n log n), which is close to linear in practice.
- **Space Complexity:** O(n) for the `parent` array and the recursion depth of `find`.

<a id="problem-90"></a>

## 90. Number of Connected Components in an Undirected Graph

**LeetCode:** [323. Number of Connected Components in an Undirected Graph](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) (LeetCode Premium)

[Back to Index](#index)

### Problem Description
You have a graph of `n` nodes labeled from `0` to `n - 1`. You are given an integer `n` and an array `edges` where `edges[i] = [a, b]` indicates an edge between `a` and `b`. Return the number of connected components in the graph.

#### Example 1:
```text
Input: n = n, edges = edges
Output: 2
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public int countComponents(int n, int[][] edges) {
        int[] parent = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }

        int components = n;
        for (int[] edge : edges) {
            int root1 = find(parent, edge[0]);
            int root2 = find(parent, edge[1]);

            if (root1 != root2) {
                parent[root1] = root2;
                components--;
            }
        }

        return components;
    }

    private int find(int[] parent, int node) {
        if (parent[node] != node) {
            parent[node] = find(parent, parent[node]);
        }
        return parent[node];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int n = 5;
        int[][] edges = {{0, 1}, {1, 2}, {3, 4}};
        System.out.println(s.countComponents(n, edges)); // Expected: 2
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to count the **connected components** in an undirected graph with `n` nodes.

**Key insight (Union-Find):** start with `n` components, one for each node. Each edge that joins **two different components** merges them, so the count goes down by 1. An edge inside a component that is already connected does not change the count. The final count is the answer.

**Alternative:** run DFS or BFS from every unvisited node and count how many searches start. That is also O(V + E).

**Pattern:** Union-Find (counting merges).

#### 2. Algorithm Walkthrough
1. Set `parent[i] = i` and `components = n`.
2. For each edge `(u, v)`:
   - If `find(u) != find(v)`, do `parent[root1] = root2` and `components--`.
3. Return `components`.

**Dry run:** `n = 5`, `edges = [[0, 1], [1, 2], [3, 4]]`

| Edge | Roots | Merge? | components |
|------|-------|--------|------------|
| start | - | - | 5 |
| [0, 1] | 0, 1 | yes | 4 |
| [1, 2] | 1, 2 | yes | 3 |
| [3, 4] | 3, 4 | yes | **2** |

The components are `{0, 1, 2}` and `{3, 4}`. Result: **2**

#### 3. Complexity Analysis
- **Time Complexity:** O(V + E · α(V)). Initialization is O(V), and each edge needs two `find` calls, which are almost O(1) amortized with path compression.
- **Space Complexity:** O(V) for `parent`.

<a id="problem-91"></a>

## 91. Graph Valid Tree

**LeetCode:** [261. Graph Valid Tree](https://leetcode.com/problems/graph-valid-tree/) (LeetCode Premium)

[Back to Index](#index)

### Problem Description
Given `n` nodes labeled from `0` to `n - 1` and a list of undirected edges, determine whether these edges make up a valid tree.

#### Example 1:
```text
Input: n = n, edges = edges
Output: true
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public boolean validTree(int n, int[][] edges) {
        if (edges.length != n - 1) return false;

        int[] parent = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }

        for (int[] edge : edges) {
            int root1 = find(parent, edge[0]);
            int root2 = find(parent, edge[1]);

            if (root1 == root2) {
                return false; // Cycle detected
            }
            parent[root1] = root2;
        }

        return true;
    }

    private int find(int[] parent, int node) {
        if (parent[node] != node) {
            parent[node] = find(parent, parent[node]);
        }
        return parent[node];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int n = 5;
        int[][] edges = {{0, 1}, {0, 2}, {0, 3}, {1, 4}};
        System.out.println(s.validTree(n, edges)); // Expected: true
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
An undirected graph on `n` nodes is a **valid tree** when it is **connected** and **has no cycle**. Two facts make this easy to check:
1. A tree has **exactly `n - 1` edges**.
2. With exactly `n - 1` edges, **having no cycle ⇔ being connected**.

So the algorithm needs two checks:
- **Edge count:** if `edges.length != n - 1`, return `false` right away.
- **No cycle:** use Union-Find. If any edge joins two nodes that already share a root, it closes a cycle, so return `false`.

If both checks pass, the n-1 edges merged n components into one, so the graph is connected.

**Pattern:** Union-Find + an edge-count check.

#### 2. Algorithm Walkthrough
1. If `edges.length != n - 1`, return `false`.
2. Set `parent[i] = i`.
3. For each edge `(u, v)`: if `find(u) == find(v)`, return `false`. Otherwise union them.
4. Return `true`.

**Dry run 1:** `n = 5`, `edges = [[0, 1], [0, 2], [0, 3], [1, 4]]`
- There are 4 edges, which is n-1. ✔
- Each edge joins different roots, so all 4 merges succeed. Result: **true**

**Dry run 2:** `n = 5`, `edges = [[0, 1], [1, 2], [2, 3], [1, 3], [1, 4]]`
- There are 5 edges, not 4, so the result is **false** immediately.

**Dry run 3:** `n = 4`, `edges = [[0, 1], [1, 2], [2, 0]]`
- There are 3 edges, which is n-1. Then `[2, 0]` finds the same root for both nodes, so there is a cycle. Result: **false**. Node 3 is also disconnected.

#### 3. Complexity Analysis
- **Time Complexity:** O(V + E · α(V)), which is close to linear.
- **Space Complexity:** O(V) for `parent`.

<a id="problem-92"></a>

## 92. Word Ladder

**LeetCode:** [127. Word Ladder](https://leetcode.com/problems/word-ladder/)

[Back to Index](#index)

### Problem Description
A transformation sequence from `beginWord` to `endWord` using a dictionary `wordList` changes one letter at a time, where each intermediate word must exist in `wordList`. Return the number of words in the shortest transformation sequence from `beginWord` to `endWord`, or `0` if no such sequence exists.

#### Example 1:
```text
Input: beginWord = beginWord, endWord = endWord, wordList = wordList
Output: 5
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        Set<String> wordSet = new HashSet<>(wordList);
        if (!wordSet.contains(endWord)) return 0;

        Queue<String> queue = new LinkedList<>();
        queue.offer(beginWord);
        int level = 1;

        while (!queue.isEmpty()) {
            int size = queue.size();
            for (int i = 0; i < size; i++) {
                String word = queue.poll();
                char[] chars = word.toCharArray();

                for (int j = 0; j < chars.length; j++) {
                    char orig = chars[j];
                    for (char c = 'a'; c <= 'z'; c++) {
                        if (c == orig) continue;
                        chars[j] = c;
                        String nextWord = new String(chars);

                        if (nextWord.equals(endWord)) {
                            return level + 1;
                        }

                        if (wordSet.contains(nextWord)) {
                            queue.offer(nextWord);
                            wordSet.remove(nextWord); // Mark visited
                        }
                    }
                    chars[j] = orig;
                }
            }
            level++;
        }

        return 0;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        String beginWord = "hit";
        String endWord = "cog";
        List<String> wordList = Arrays.asList("hot", "dot", "dog", "lot", "log", "cog");
        System.out.println(s.ladderLength(beginWord, endWord, wordList)); // Expected: 5
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Think of each word as a **graph node**, with an edge between two words that differ by exactly **one letter**. The task is to find the **shortest path** from `beginWord` to `endWord` and count the words on it.

**Key insight:** all edges have the same weight, so **BFS** finds the shortest path. BFS explores level by level, so the **first time** `endWord` is reached, the path is the shortest.

**Finding neighbours quickly:** comparing a word with every word in the list costs O(N · L). Instead, try **all 25 other letters at each position** and check the results in a `HashSet`. That costs O(26 · L) checks per word.

**Marking visited:** remove a word from `wordSet` when it is added to the queue. It can never be added again, and the set does not need a separate visited structure.

**Pattern:** BFS on an implicit graph.

#### 2. Algorithm Walkthrough
1. Put `wordList` in a `wordSet`. If `endWord` is not in it, return 0.
2. Start the queue with `[beginWord]` and `level = 1`.
3. For each BFS level, process `size` words:
   - For each position `j` and each letter `c` other than the original:
     - Build `nextWord`.
     - If it equals `endWord`, return `level + 1`.
     - If it is in `wordSet`, add it to the queue and remove it from the set.
   - Restore `chars[j]`.
4. After each level, do `level++`.
5. If the queue empties, return 0.

**Dry run:** `beginWord = "hit"`, `endWord = "cog"`, `wordList = [hot, dot, dog, lot, log, cog]`

| level | Queue (words at this level) | New neighbours |
|-------|-----------------------------|----------------|
| 1 | hit | hot |
| 2 | hot | dot, lot |
| 3 | dot, lot | dog (from dot), log (from lot) |
| 4 | dog, log | dog → **cog** = endWord, so return 4 + 1 |

Result: **5** (`hit → hot → dot → dog → cog`)

#### 3. Complexity Analysis
- **Time Complexity:** O(N · L² · 26), where N is the number of words and L is the word length. Each word is added to the queue once. For each of its L positions, 26 letters are tried, and each try builds a string and hashes it in O(L).
- **Space Complexity:** O(N · L) for `wordSet` and the queue.

<a id="cat-advanced-graphs"></a>

# Advanced Graphs

<a id="problem-93"></a>

## 93. Reconstruct Itinerary

**LeetCode:** [332. Reconstruct Itinerary](https://leetcode.com/problems/reconstruct-itinerary/)

[Back to Index](#index)

### Problem Description
Given a list of airline tickets represented by pairs of departure and arrival airports `[from, to]`, reconstruct the itinerary in order starting from `"JFK"`. If there are multiple valid itineraries, return the itinerary with the smallest lexical order.

#### Example 1:
```text
Input: tickets = tickets
Output: [JFK, MUC, LHR, SFO, SJC]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    private Map<String, PriorityQueue<String>> graph = new HashMap<>();
    private LinkedList<String> itinerary = new LinkedList<>();

    public List<String> findItinerary(List<List<String>> tickets) {
        for (List<String> ticket : tickets) {
            graph.computeIfAbsent(ticket.get(0), k -> new PriorityQueue<>()).offer(ticket.get(1));
        }

        dfs("JFK");
        return itinerary;
    }

    private void dfs(String airport) {
        PriorityQueue<String> destinations = graph.get(airport);
        while (destinations != null && !destinations.isEmpty()) {
            dfs(destinations.poll());
        }
        itinerary.addFirst(airport); // Post-order insertion for Eulerian path
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        List<List<String>> tickets = Arrays.asList(
            Arrays.asList("MUC", "LHR"),
            Arrays.asList("JFK", "MUC"),
            Arrays.asList("SFO", "SJC"),
            Arrays.asList("LHR", "SFO")
        );
        System.out.println(s.findItinerary(tickets));
        // Expected: [JFK, MUC, LHR, SFO, SJC]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Every ticket must be used **exactly once**, starting from `"JFK"`. When several valid itineraries exist, the one with the **smallest lexical order** must be returned.

Think of airports as nodes and tickets as **directed edges**. Using every edge exactly once is an **Eulerian path** problem.

**Why simple greedy fails:** always flying to the alphabetically smallest destination can reach a **dead end** before all the tickets are used. For example, from JFK with tickets to KUL and NRT, where only NRT leads back, choosing KUL first gets stuck.

**Key insight (Hierholzer's algorithm):**
- Keep each airport's destinations in a **min-heap**, so the smallest destination is always tried first.
- Run DFS and use up each ticket (`poll`) as it is followed.
- **Add an airport to the itinerary only when it has no outgoing tickets left** (post-order), and insert it at the **front**.

A dead-end airport finishes first, so it ends up at the **end** of the route, which is where it belongs. Building the list in reverse post-order joins any side loops into the main route in the right place.

**Pattern:** Eulerian path (Hierholzer's algorithm) with DFS and post-order.

#### 2. Algorithm Walkthrough
1. Build `graph: from → PriorityQueue<to>`.
2. Call `dfs("JFK")`:
   - While the airport still has destinations, do `dfs(destinations.poll())`.
   - Then `itinerary.addFirst(airport)`.
3. Return `itinerary`.

**Dry run 1:** `tickets = [[MUC, LHR], [JFK, MUC], [SFO, SJC], [LHR, SFO]]`
- JFK → MUC → LHR → SFO → SJC. SJC has no outgoing tickets, so the calls return in the order SJC, SFO, LHR, MUC, JFK. Each one is added to the front.

Result: `[JFK, MUC, LHR, SFO, SJC]`

**Dry run 2 (dead end):** `tickets = [[JFK, KUL], [JFK, NRT], [NRT, JFK]]`

| Step | Action | itinerary |
|------|--------|-----------|
| dfs(JFK) | poll KUL (smaller) → dfs(KUL) | |
| dfs(KUL) | no tickets, so addFirst KUL | [KUL] |
| back in JFK | poll NRT → dfs(NRT) | |
| dfs(NRT) | poll JFK → dfs(JFK) | |
| dfs(JFK) | no tickets left, so addFirst JFK | [JFK, KUL] |
| back in NRT | addFirst NRT | [NRT, JFK, KUL] |
| back in the first JFK | addFirst JFK | [JFK, NRT, JFK, KUL] |

Result: `[JFK, NRT, JFK, KUL]`. Every ticket is used, even though KUL was tried first.

#### 3. Complexity Analysis
- **Time Complexity:** O(E log E), where E is the number of tickets. Each ticket is pushed and polled from a heap once, at O(log E) each.
- **Space Complexity:** O(E) for the graph, the itinerary and the recursion depth.

<a id="problem-94"></a>

## 94. Min Cost to Connect All Points

**LeetCode:** [1584. Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/)

[Back to Index](#index)

### Problem Description
You are given an array `points` representing 2D integer coordinates `[xi, yi]`. The cost of connecting two points is the Manhattan distance: `|xi - xj| + |yi - yj|`. Return the minimum cost to make all points connected.

#### Example 1:
```text
Input: points = points
Output: 20
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public int minCostConnectPoints(int[][] points) {
        int n = points.length;
        int minCost = 0;
        boolean[] inMST = new boolean[n];
        int[] minDist = new int[n];
        Arrays.fill(minDist, Integer.MAX_VALUE);
        minDist[0] = 0;

        for (int i = 0; i < n; i++) {
            int curr = -1;
            for (int j = 0; j < n; j++) {
                if (!inMST[j] && (curr == -1 || minDist[j] < minDist[curr])) {
                    curr = j;
                }
            }

            inMST[curr] = true;
            minCost += minDist[curr];

            for (int next = 0; next < n; next++) {
                if (!inMST[next]) {
                    int dist = Math.abs(points[curr][0] - points[next][0]) +
                               Math.abs(points[curr][1] - points[next][1]);
                    if (dist < minDist[next]) {
                        minDist[next] = dist;
                    }
                }
            }
        }

        return minCost;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] points = {{0, 0}, {2, 2}, {3, 10}, {5, 2}, {7, 0}};
        System.out.println(s.minCostConnectPoints(points)); // Expected: 20
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Connecting all the points with the lowest total cost, where the cost between two points is their **Manhattan distance**, is a **Minimum Spanning Tree (MST)** problem on a complete graph.

**Why Prim's algorithm with an array:** the graph is **dense**, with n(n-1)/2 edges. Kruskal's algorithm would sort all of them, which is O(n² log n). Prim's algorithm with a plain `minDist[]` array runs in **O(n²)** and never builds the edge list.

**Key insight (Prim's algorithm):** grow the tree one point at a time. `minDist[j]` stores the **cheapest edge from point j to any point already in the tree**. At each step:
1. Pick the point outside the tree with the smallest `minDist`. That is the cheapest edge leaving the tree, and the cut property says it is safe to add.
2. Add its cost to the total.
3. Update `minDist` for the remaining points using distances from the new point.

**Pattern:** Minimum spanning tree (Prim's algorithm, O(n²) array version).

#### 2. Algorithm Walkthrough
1. Set `minDist = [0, ∞, ∞, …]` and `inMST = all false`.
2. Repeat n times:
   - Find `curr`, the point not in the tree with the smallest `minDist`.
   - Set `inMST[curr] = true` and add `minDist[curr]` to `minCost`.
   - For each point `next` not in the tree: `minDist[next] = min(minDist[next], manhattan(curr, next))`.
3. Return `minCost`.

**Dry run:** `points = [[0, 0], [2, 2], [3, 10], [5, 2], [7, 0]]` (P0..P4)

| Step | Pick (cost) | minDist after update [P1, P2, P3, P4] | Total |
|------|-------------|---------------------------------------|-------|
| 1 | P0 (0) | [4, 13, 7, 7] | 0 |
| 2 | P1 (4) | [-, 9, 3, 7] | 4 |
| 3 | P3 (3) | [-, 9, -, 4] | 7 |
| 4 | P4 (4) | [-, 9, -, -] | 11 |
| 5 | P2 (9) | - | **20** |

Result: **20**

#### 3. Complexity Analysis
- **Time Complexity:** O(n²). There are n rounds, and each one does an O(n) scan for the minimum and an O(n) update pass.
- **Space Complexity:** O(n) for `minDist` and `inMST`. The edges are never stored.

<a id="problem-95"></a>

## 95. Network Delay Time

**LeetCode:** [743. Network Delay Time](https://leetcode.com/problems/network-delay-time/)

[Back to Index](#index)

### Problem Description
You are given a network of `n` nodes labeled from `1` to `n` and a list of travel times `times[i] = (ui, vi, wi)`. From a starting node `k`, return the minimum time needed for all `n` nodes to receive the signal, or `-1` if impossible.

#### Example 1:
```text
Input: times = times, n = n, k = k
Output: 2
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public int networkDelayTime(int[][] times, int n, int k) {
        Map<Integer, List<int[]>> graph = new HashMap<>();
        for (int[] time : times) {
            graph.computeIfAbsent(time[0], key -> new ArrayList<>()).add(new int[]{time[1], time[2]});
        }

        PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));
        pq.offer(new int[]{0, k}); // {dist, node}

        int[] dist = new int[n + 1];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[k] = 0;

        while (!pq.isEmpty()) {
            int[] curr = pq.poll();
            int d = curr[0], u = curr[1];

            if (d > dist[u]) continue;

            if (graph.containsKey(u)) {
                for (int[] edge : graph.get(u)) {
                    int v = edge[0], weight = edge[1];
                    if (dist[u] + weight < dist[v]) {
                        dist[v] = dist[u] + weight;
                        pq.offer(new int[]{dist[v], v});
                    }
                }
            }
        }

        int maxTime = 0;
        for (int i = 1; i <= n; i++) {
            if (dist[i] == Integer.MAX_VALUE) return -1;
            maxTime = Math.max(maxTime, dist[i]);
        }

        return maxTime;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] times = {{2, 1, 1}, {2, 3, 1}, {3, 4, 1}};
        int n = 4, k = 2;
        System.out.println(s.networkDelayTime(times, n, k)); // Expected: 2
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A signal starts at node `k`. The time for **every** node to receive it equals the **largest shortest-path distance** from `k`. If some node is unreachable, the answer is -1.

**Key insight (Dijkstra's algorithm):** all the edge weights are non-negative, so a min-heap that always processes the **closest unprocessed node** finalizes each node's shortest distance when it is polled.

**Lazy deletion:** the heap can hold old, larger entries for a node. `if (d > dist[u]) continue;` skips them instead of removing them from the heap.

**Pattern:** Single-source shortest path (Dijkstra's algorithm with a min-heap).

#### 2. Algorithm Walkthrough
1. Build the adjacency list `u → [(v, w)]`.
2. Set `dist[] = ∞` and `dist[k] = 0`, then push `(0, k)`.
3. While the heap is not empty:
   - Poll `(d, u)`. If `d > dist[u]`, skip it (an old entry).
   - For each edge `(v, w)`: if `dist[u] + w < dist[v]`, update `dist[v]` and push `(dist[v], v)`.
4. Scan `dist[1..n]`. If any value is ∞, return -1. Otherwise return the maximum.

**Dry run:** `times = [[2, 1, 1], [2, 3, 1], [3, 4, 1]]`, `n = 4`, `k = 2`

| Poll | Relaxed edges | dist [1, 2, 3, 4] |
|------|---------------|-------------------|
| (0, 2) | 1 → 1, 3 → 1 | [1, 0, 1, ∞] |
| (1, 1) | - | [1, 0, 1, ∞] |
| (1, 3) | 4 → 2 | [1, 0, 1, 2] |
| (2, 4) | - | [1, 0, 1, 2] |

Result: `max = 2`

#### 3. Complexity Analysis
- **Time Complexity:** O(E log V). Each edge relaxation can push one heap entry, so there are at most E entries, each costing O(log E) = O(log V).
- **Space Complexity:** O(V + E) for the graph, `dist` and the heap.

<a id="problem-96"></a>

## 96. Swim in Rising Water

**LeetCode:** [778. Swim in Rising Water](https://leetcode.com/problems/swim-in-rising-water/)

[Back to Index](#index)

### Problem Description
You are given an `n x n` integer grid where `grid[i][j]` represents elevation. At time `t`, water depth everywhere is `t`, allowing swimming between adjacent cells if both elevations are at most `t`. Return the least time required to swim from `(0, 0)` to `(n - 1, n - 1)`.

#### Example 1:
```text
Input: grid = grid
Output: 3
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public int swimInWater(int[][] grid) {
        int n = grid.length;
        boolean[][] visited = new boolean[n][n];
        PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));

        pq.offer(new int[]{grid[0][0], 0, 0});
        visited[0][0] = true;

        int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

        while (!pq.isEmpty()) {
            int[] curr = pq.poll();
            int time = curr[0], r = curr[1], c = curr[2];

            if (r == n - 1 && c == n - 1) {
                return time;
            }

            for (int[] d : dirs) {
                int nr = r + d[0], nc = c + d[1];
                if (nr >= 0 && nr < n && nc >= 0 && nc < n && !visited[nr][nc]) {
                    visited[nr][nc] = true;
                    pq.offer(new int[]{Math.max(time, grid[nr][nc]), nr, nc});
                }
            }
        }

        return 0;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] grid = {
            {0, 2},
            {1, 3}
        };
        System.out.println(s.swimInWater(grid)); // Expected: 3
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
At time `t`, a cell can be entered only if its elevation is ≤ `t`. Swimming between cells takes no time. The **time needed for a path** is therefore the **highest elevation on it**. The task is to find the path from `(0,0)` to `(n-1, n-1)` whose highest elevation is as **low as possible** (a minimax path).

**Key insight (a modified Dijkstra's algorithm):** use a min-heap keyed by **the highest elevation seen so far on the path** to each cell. Always expand the cell that can be reached at the **earliest time**. When `(n-1, n-1)` is polled, its key is the smallest possible maximum.

A neighbour's key is `max(currentTime, grid[nr][nc])`. Polled keys never decrease, so the first push of a cell already has its best key. Marking cells visited when they are **pushed** is therefore safe.

**Alternative:** binary search on `t`, checking reachability with BFS or DFS each time (O(n² log n)). Another option is to add cells to Union-Find in order of elevation until the two corners are connected.

**Pattern:** Dijkstra's algorithm on a minimax path cost.

#### 2. Algorithm Walkthrough
1. Push `(grid[0][0], 0, 0)` and mark it visited.
2. While the heap is not empty:
   - Poll `(time, r, c)`. If it is the target, return `time`.
   - For each unvisited in-bounds neighbour: mark it and push `(max(time, grid[nr][nc]), nr, nc)`.

**Dry run:** `grid = [[0, 2], [1, 3]]`

| Poll | Push |
|------|------|
| (0, 0, 0) | (1, 1, 0), (2, 0, 1) |
| (1, 1, 0) | (3, 1, 1) |
| (2, 0, 1) | (1,1) is already visited |
| (3, 1, 1) | target, so return **3** |

#### 3. Complexity Analysis
- **Time Complexity:** O(n² log n). There are n² cells, each pushed and polled once, at O(log n²) = O(log n) per heap operation.
- **Space Complexity:** O(n²) for `visited` and the heap.

<a id="problem-97"></a>

## 97. Path With Minimum Effort

**LeetCode:** [1631. Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/)

[Back to Index](#index)

### Problem Description
Given a 2D array `heights` of size `rows x columns`, a route's effort from `(0, 0)` to `(rows - 1, columns - 1)` is the maximum absolute difference in heights between two consecutive cells of the route. Return the minimum effort required.

#### Example 1:
```text
Input: heights = heights
Output: 2
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public int minimumEffortPath(int[][] heights) {
        int m = heights.length, n = heights[0].length;
        int[][] dist = new int[m][n];
        for (int[] row : dist) {
            Arrays.fill(row, Integer.MAX_VALUE);
        }

        PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));
        pq.offer(new int[]{0, 0, 0}); // {effort, r, c}
        dist[0][0] = 0;

        int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

        while (!pq.isEmpty()) {
            int[] curr = pq.poll();
            int effort = curr[0], r = curr[1], c = curr[2];

            if (r == m - 1 && c == n - 1) {
                return effort;
            }

            if (effort > dist[r][c]) continue;

            for (int[] d : dirs) {
                int nr = r + d[0], nc = c + d[1];
                if (nr >= 0 && nr < m && nc >= 0 && nc < n) {
                    int nextEffort = Math.max(effort, Math.abs(heights[nr][nc] - heights[r][c]));
                    if (nextEffort < dist[nr][nc]) {
                        dist[nr][nc] = nextEffort;
                        pq.offer(new int[]{nextEffort, nr, nc});
                    }
                }
            }
        }

        return 0;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] heights = {
            {1, 2, 2},
            {3, 8, 2},
            {5, 3, 5}
        };
        System.out.println(s.minimumEffortPath(heights)); // Expected: 2
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The **effort** of a path is its **largest absolute height difference between consecutive cells**. The task is to minimize this value over all paths from the top-left to the bottom-right. Like problem 96, this is a **minimax path** problem.

**Key insight (Dijkstra's algorithm with `max` instead of `+`):** `dist[r][c]` is the smallest effort found so far to reach `(r, c)`. Moving to a neighbour costs `max(effort, |h[next] - h[cur]|)`. That combination never decreases along a path, which is the property Dijkstra's algorithm needs. The first time the target is **polled**, its effort is optimal.

**Lazy deletion:** `if (effort > dist[r][c]) continue;` skips old heap entries.

**Pattern:** Dijkstra's algorithm on a grid with a minimax cost.

#### 2. Algorithm Walkthrough
1. Set `dist[][] = ∞` and `dist[0][0] = 0`, then push `(0, 0, 0)`.
2. While the heap is not empty:
   - Poll `(effort, r, c)`. If it is the target, return `effort`.
   - If `effort > dist[r][c]`, skip it.
   - For each neighbour: `next = max(effort, |Δh|)`. If `next < dist[nr][nc]`, update the distance and push the neighbour.

**Dry run:** `heights = [[1, 2, 2], [3, 8, 2], [5, 3, 5]]`
- Path `1 → 3 → 5 → 3 → 5` (down, down, right, right): the differences are 2, 2, 2, 2, so the effort is **2**.
- Path `1 → 2 → 2 → 2 → 5` (right, right, down, down): the differences are 1, 0, 0, 3, so the effort is 3.
- Dijkstra polls the efforts 0, 1, 1, 2, … and reaches the target with effort 2 before trying any path with effort 3.

Result: **2**

#### 3. Complexity Analysis
- **Time Complexity:** O(M · N · log(M · N)). Each cell can be pushed a few times (at most once per improvement), and each heap operation costs O(log(MN)).
- **Space Complexity:** O(M · N) for `dist` and the heap.

<a id="problem-98"></a>

## 98. Cheapest Flights Within K Stops

**LeetCode:** [787. Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/)

[Back to Index](#index)

### Problem Description
There are `n` cities connected by flights `flights[i] = [fromi, toi, pricei]`. Return the cheapest price from `src` to `dst` with at most `k` stops, or `-1` if no such route exists.

#### Example 1:
```text
Input: n = n, flights = flights, src = src, dst = dst, k = k
Output: 700
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.*;

class Solution {
    public int findCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
        int[] prices = new int[n];
        Arrays.fill(prices, Integer.MAX_VALUE);
        prices[src] = 0;

        for (int i = 0; i <= k; i++) {
            int[] temp = Arrays.copyOf(prices, n);
            for (int[] flight : flights) {
                int u = flight[0], v = flight[1], price = flight[2];
                if (prices[u] != Integer.MAX_VALUE && prices[u] + price < temp[v]) {
                    temp[v] = prices[u] + price;
                }
            }
            prices = temp;
        }

        return prices[dst] == Integer.MAX_VALUE ? -1 : prices[dst];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int n = 4;
        int[][] flights = {
            {0, 1, 100},
            {1, 2, 100},
            {2, 0, 100},
            {1, 3, 600},
            {2, 3, 200}
        };
        int src = 0, dst = 3, k = 1;
        System.out.println(s.findCheapestPrice(n, flights, src, dst, k)); // Expected: 700
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to find the cheapest price from `src` to `dst` using **at most `k` stops**, which means at most **k + 1 flights**.

**Why plain Dijkstra fails:** Dijkstra keeps only the cheapest route to each node. A cheaper route that uses **too many stops** can replace a more expensive route that uses fewer stops and is still allowed.

**Key insight (Bellman-Ford with a limited number of rounds):** after round `i` of relaxing every edge, `prices[v]` is the cheapest cost to reach `v` using **at most `i + 1` flights**. Running exactly **k + 1 rounds** enforces the stop limit.

**The copy is essential:** each round reads from the previous round's `prices` and writes into a copy, `temp`. Without the copy, one round could follow **several edges in a row** (A → B, then B → C using B's new price), and the flight limit would no longer hold.

**Pattern:** Bellman-Ford with a limit on the number of edges.

#### 2. Algorithm Walkthrough
1. Set `prices[] = ∞` and `prices[src] = 0`.
2. Repeat `k + 1` times:
   - `temp = copy(prices)`.
   - For each flight `(u, v, p)`: if `prices[u] != ∞` and `prices[u] + p < temp[v]`, set `temp[v] = prices[u] + p`.
   - `prices = temp`.
3. Return `prices[dst]`, or -1 if it is ∞.

**Dry run:** `n = 4`, `flights = [[0, 1, 100], [1, 2, 100], [2, 0, 100], [1, 3, 600], [2, 3, 200]]`, `src = 0`, `dst = 3`, `k = 1`

| Round | prices [0, 1, 2, 3] | Notes |
|-------|---------------------|-------|
| start | [0, ∞, ∞, ∞] | |
| 1 (≤ 1 flight) | [0, 100, ∞, ∞] | only flights from node 0 count |
| 2 (≤ 2 flights) | [0, 100, 200, **700**] | 0 → 1 → 3 |

Result: **700**. The route `0 → 1 → 2 → 3` costs 400, but it takes 3 flights (2 stops), which exceeds k = 1.

#### 3. Complexity Analysis
- **Time Complexity:** O(k · (E + n)). There are k + 1 rounds, and each one relaxes E edges and copies an array of size n.
- **Space Complexity:** O(n) for `prices` and `temp`.

<a id="cat-1-d-dynamic-programming"></a>

# 1-D Dynamic Programming

<a id="problem-99"></a>

## 99. Climbing Stairs

**LeetCode:** [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/)

[Back to Index](#index)

### Problem Description
You are climbing a staircase that takes `n` steps to reach the top. Each time you can climb either 1 or 2 steps. Return the number of distinct ways to climb to the top.

#### Example 1:
```text
Input: n = 2
Output: 2
```

#### Example 2:
```text
Input: n = 3
Output: 3
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) return n;
        int prev2 = 1, prev1 = 2;
        for (int i = 3; i <= n; i++) {
            int curr = prev1 + prev2;
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.climbStairs(2)); // Expected: 2
        System.out.println(s.climbStairs(3)); // Expected: 3
        System.out.println(s.climbStairs(5)); // Expected: 8
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Each move climbs 1 or 2 steps. To be on step `i`, the last move started from step `i-1` (a 1-step move) or from step `i-2` (a 2-step move). Those two cases do not overlap, so:

```text
ways(i) = ways(i-1) + ways(i-2)
```

This is the **Fibonacci recurrence**, starting from `ways(1) = 1` and `ways(2) = 2`.

**Brute force:** plain recursion recomputes the same subproblems again and again, which is O(2ⁿ). Memoization makes it O(n) time with O(n) space. **The answer for `i` depends only on the two previous answers**, so two variables are enough: O(1) space.

**Pattern:** 1D DP (Fibonacci) with two rolling variables.

#### 2. Algorithm Walkthrough
1. If `n ≤ 2`, return `n`.
2. Set `prev2 = 1` (ways(1)) and `prev1 = 2` (ways(2)).
3. For `i = 3..n`: `curr = prev1 + prev2`, then shift `prev2 = prev1` and `prev1 = curr`.
4. Return `prev1`.

**Dry run:** `n = 5`

| i | prev2 | prev1 | curr |
|---|-------|-------|------|
| init | 1 | 2 | - |
| 3 | 2 | 3 | 3 |
| 4 | 3 | 5 | 5 |
| 5 | 5 | 8 | 8 |

Result: **8**. For `n = 2`, the result is 2 (`1+1` and `2`).

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There is one pass with O(1) work per step.
- **Space Complexity:** O(1). Only two variables are kept.

<a id="problem-100"></a>

## 100. Min Cost Climbing Stairs

**LeetCode:** [746. Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/)

[Back to Index](#index)

### Problem Description
Given an integer array `cost` where `cost[i]` is the cost of the `i`-th step on a staircase, you can start from step 0 or step 1. Once you pay the cost, you can take one or two steps. Return the minimum cost to reach the top floor.

#### Example 1:
```text
Input: cost = [10, 15, 20]
Output: 15
```

#### Example 2:
```text
Input: cost = [1, 100, 1, 1, 1, 100, 1, 1, 100, 1]
Output: 6
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int minCostClimbingStairs(int[] cost) {
        int prev2 = 0, prev1 = 0;
        for (int c : cost) {
            int curr = c + Math.min(prev1, prev2);
            prev2 = prev1;
            prev1 = curr;
        }
        return Math.min(prev1, prev2);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.minCostClimbingStairs(new int[]{10, 15, 20})); // Expected: 15
        System.out.println(s.minCostClimbingStairs(new int[]{1, 100, 1, 1, 1, 100, 1, 1, 100, 1})); // Expected: 6
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Stepping on stair `i` costs `cost[i]`, after which you climb 1 or 2 stairs. You may start at stair 0 or 1. The goal is the **top**, which is one past the last stair.

**Recurrence:** let `dp[i]` be the minimum total cost to **stand on stair i**, including `cost[i]`:

```text
dp[i] = cost[i] + min(dp[i-1], dp[i-2])
```

The top can be reached from either of the last two stairs, so the answer is `min(dp[n-1], dp[n-2])`.

Because you may start at stair 0 or 1 for free, imagine two free "virtual" stairs before the start, with `prev2 = prev1 = 0`. That way, `dp[0] = cost[0]` and `dp[1] = cost[1]` without any special cases.

**Pattern:** 1D DP with rolling variables.

#### 2. Algorithm Walkthrough
1. Set `prev2 = 0` and `prev1 = 0`.
2. For each `c` in `cost`: `curr = c + min(prev1, prev2)`, then shift `prev2 = prev1` and `prev1 = curr`.
3. Return `min(prev1, prev2)`, that is, the cheaper of the last two stairs.

**Dry run:** `cost = [10, 15, 20]`

| c | curr = c + min(prev1, prev2) | prev2 | prev1 |
|---|------------------------------|-------|-------|
| 10 | 10 + 0 = 10 | 0 | 10 |
| 15 | 15 + 0 = 15 | 10 | 15 |
| 20 | 20 + 10 = 30 | 15 | 30 |

Result: `min(30, 15)` = **15**. Start at stair 1 (cost 15), then climb 2 steps to the top.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There is one pass.
- **Space Complexity:** O(1).

<a id="problem-101"></a>

## 101. House Robber

**LeetCode:** [198. House Robber](https://leetcode.com/problems/house-robber/)

[Back to Index](#index)

### Problem Description
Given an integer array `nums` representing the amount of money in each house along a street, return the maximum amount of money you can rob tonight without alerting the police (adjacent houses cannot be robbed together).

#### Example 1:
```text
Input: nums = [1, 2, 3, 1]
Output: 4
```

#### Example 2:
```text
Input: nums = [2, 7, 9, 3, 1]
Output: 12
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
class Solution {
    public int rob(int[] nums) {
        int rob1 = 0, rob2 = 0;
        for (int num : nums) {
            int curr = Math.max(rob2, rob1 + num);
            rob1 = rob2;
            rob2 = curr;
        }
        return rob2;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.rob(new int[]{1, 2, 3, 1})); // Expected: 4
        System.out.println(s.rob(new int[]{2, 7, 9, 3, 1})); // Expected: 12
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to rob houses for the largest total without robbing **two adjacent houses**.

**Recurrence:** at house `i`, there are two choices:
- **Skip it:** the best total stays `dp[i-1]`.
- **Rob it:** take `nums[i]` plus the best total up to `i-2`, because house `i-1` must then be skipped.

```text
dp[i] = max(dp[i-1], dp[i-2] + nums[i])
```

Only the last two values are needed. `rob1` is `dp[i-2]` and `rob2` is `dp[i-1]`.

**Why greedy fails:** taking every other house, or always the biggest, misses cases like `[2, 1, 1, 2]`, where the best answer is 4 (houses 0 and 3).

**Pattern:** 1D DP (take or skip) with rolling variables.

#### 2. Algorithm Walkthrough
1. Set `rob1 = 0` and `rob2 = 0`.
2. For each `num`: `curr = max(rob2, rob1 + num)`, then `rob1 = rob2` and `rob2 = curr`.
3. Return `rob2`.

**Dry run:** `nums = [2, 7, 9, 3, 1]`

| num | max(skip = rob2, rob = rob1 + num) | rob1 | rob2 |
|-----|------------------------------------|------|------|
| 2 | max(0, 2) = 2 | 0 | 2 |
| 7 | max(2, 7) = 7 | 2 | 7 |
| 9 | max(7, 11) = 11 | 7 | 11 |
| 3 | max(11, 10) = 11 | 11 | 11 |
| 1 | max(11, 12) = 12 | 11 | 12 |

Result: **12** (2 + 9 + 1). For the example `[1, 2, 3, 1]`, the result is 4 (1 + 3).

#### 3. Complexity Analysis
- **Time Complexity:** O(n).
- **Space Complexity:** O(1).

<a id="problem-102"></a>

## 102. House Robber II

**LeetCode:** [213. House Robber II](https://leetcode.com/problems/house-robber-ii/)

[Back to Index](#index)

### Problem Description
Given an integer array `nums` representing the amount of money in houses arranged in a circle (the first and last houses are adjacent), return the maximum amount of money you can rob without robbing two adjacent houses.

#### Example 1:
```text
Input: nums = [2, 3, 2]
Output: 3
```

#### Example 2:
```text
Input: nums = [1, 2, 3, 1]
Output: 4
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
class Solution {
    public int rob(int[] nums) {
        if (nums.length == 1) return nums[0];
        return Math.max(robRange(nums, 0, nums.length - 2),
                        robRange(nums, 1, nums.length - 1));
    }

    private int robRange(int[] nums, int start, int end) {
        int rob1 = 0, rob2 = 0;
        for (int i = start; i <= end; i++) {
            int curr = Math.max(rob2, rob1 + nums[i]);
            rob1 = rob2;
            rob2 = curr;
        }
        return rob2;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.rob(new int[]{2, 3, 2})); // Expected: 3
        System.out.println(s.rob(new int[]{1, 2, 3, 1})); // Expected: 4
        System.out.println(s.rob(new int[]{1, 2, 3})); // Expected: 3
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
This is House Robber (problem 101), but the houses are in a **circle**, so the **first and last houses are adjacent**.

**Key insight:** the first and last houses can never both be robbed. So split the problem into two straight-line cases:
1. Rob from houses `0 .. n-2`, leaving out the **last** house.
2. Rob from houses `1 .. n-1`, leaving out the **first** house.

Every valid plan fits at least one of these cases, so the answer is the larger of the two. Each case is solved with the linear House Robber DP.

**Edge case:** with `n == 1`, both ranges would be empty, so return `nums[0]` directly.

**Pattern:** Breaking the circle into two linear DPs.

#### 2. Algorithm Walkthrough
1. If `n == 1`, return `nums[0]`.
2. Return `max(robRange(0, n-2), robRange(1, n-1))`.
3. `robRange(start, end)` is the rolling `rob1/rob2` DP from problem 101, limited to `[start, end]`.

**Dry run 1:** `nums = [2, 3, 2]`
- Range `[0..1]` = `[2, 3]` gives 3. Range `[1..2]` = `[3, 2]` gives 3.
- Result: **3**. Robbing 2 + 2 is not allowed, because those two houses are adjacent in the circle.

**Dry run 2:** `nums = [1, 2, 3, 1]`
- `[1, 2, 3]` gives 4 (1 + 3). `[2, 3, 1]` gives 3.
- Result: **4**

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There are two linear passes.
- **Space Complexity:** O(1).

<a id="problem-103"></a>

## 103. Longest Palindromic Substring

**LeetCode:** [5. Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/)

[Back to Index](#index)

### Problem Description
Given a string `s`, return the longest palindromic substring in `s`.

#### Example 1:
```text
Input: s = "babad"
Output: "bab" or "aba"
```

#### Example 2:
```text
Input: s = "cbbd"
Output: "bb"
```

#### Constraints:
- `1 <= s.length <= 10^5`
- `s` consists of printable ASCII characters.

### Solution
```java
class Solution {
    public String longestPalindrome(String s) {
        if (s == null || s.length() < 1) return "";
        int start = 0, end = 0;
        for (int i = 0; i < s.length(); i++) {
            int len1 = expandAroundCenter(s, i, i);
            int len2 = expandAroundCenter(s, i, i + 1);
            int len = Math.max(len1, len2);
            if (len > end - start + 1) {
                start = i - (len - 1) / 2;
                end = i + len / 2;
            }
        }
        return s.substring(start, end + 1);
    }

    private int expandAroundCenter(String s, int left, int right) {
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            left--;
            right++;
        }
        return right - left - 1;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.longestPalindrome("babad")); // Expected: "bab" or "aba"
        System.out.println(s.longestPalindrome("cbbd"));  // Expected: "bb"
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
**Brute force:** check every substring, which is O(n²) substrings with an O(n) check each, so O(n³).

**Key insight (expand around the centre):** every palindrome is **symmetric around its centre**. A string of length n has **2n - 1 centres**:
- n single characters, for odd-length palindromes such as `"aba"`.
- n - 1 gaps between characters, for even-length palindromes such as `"abba"`.

From each centre, expand outwards while `s[left] == s[right]`. That finds the longest palindrome with that centre. The longest palindrome over all centres is the answer.

**Recovering the indices:** `expandAroundCenter` returns the length `len`. For centre `i`, the palindrome starts at `i - (len-1)/2` and ends at `i + len/2`. Integer division makes this formula correct for both odd and even lengths.

**Alternatives:** a DP table `isPal[i][j]` takes O(n²) time and O(n²) space. Manacher's algorithm runs in O(n) but is harder to write.

**Pattern:** Expand around the centre (two pointers moving outwards).

#### 2. Algorithm Walkthrough
1. Keep `start` and `end` for the best palindrome found so far.
2. For each `i`:
   - `len1 = expand(i, i)` (odd) and `len2 = expand(i, i+1)` (even).
   - `len = max(len1, len2)`. If it is longer than the current best, set `start = i - (len-1)/2` and `end = i + len/2`.
3. `expand(l, r)`: while the characters match and stay in bounds, do `l--` and `r++`. Return `r - l - 1`. The loop stops one step past the palindrome on each side.
4. Return `s.substring(start, end + 1)`.

**Dry run:** `s = "babad"`

| i | len1 (odd) | len2 (even) | Best |
|---|------------|-------------|------|
| 0 | 1 ("b") | 0 | "b" |
| 1 | 3 ("bab") | 0 | **"bab"** (start = 0, end = 2) |
| 2 | 3 ("aba") | 0 | not longer, so it stays "bab" |
| 3 | 1 | 0 | |
| 4 | 1 | - | |

Result: **"bab"** ("aba" is also valid). For `"cbbd"`, at i = 1 the even expansion gives "bb" (len = 2), so start = 1 and end = 2.

#### 3. Complexity Analysis
- **Time Complexity:** O(n²). There are 2n-1 centres, and each expansion can take up to O(n). Strings like `"aaaa"` reach this bound.
- **Space Complexity:** O(1), apart from the output substring.

<a id="problem-104"></a>

## 104. Palindromic Substrings

**LeetCode:** [647. Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/)

[Back to Index](#index)

### Problem Description
Given a string `s`, return the number of palindromic substrings in it.

#### Example 1:
```text
Input: s = "abc"
Output: 3
```

#### Example 2:
```text
Input: s = "aaa"
Output: 6
```

#### Constraints:
- `1 <= s.length <= 10^5`
- `s` consists of printable ASCII characters.

### Solution
```java
class Solution {
    public int countSubstrings(String s) {
        int count = 0;
        for (int i = 0; i < s.length(); i++) {
            count += countPalindromes(s, i, i);     // Odd-length centers
            count += countPalindromes(s, i, i + 1); // Even-length centers
        }
        return count;
    }

    private int countPalindromes(String s, int left, int right) {
        int count = 0;
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            count++;
            left--;
            right++;
        }
        return count;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.countSubstrings("abc")); // Expected: 3
        System.out.println(s.countSubstrings("aaa")); // Expected: 6
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to count **all** palindromic substrings. The same position can start several different palindromes, and each one counts.

**Key insight:** this uses the same **expand-around-centre** idea as problem 103, but it **counts** instead of tracking the longest. Every successful expansion step from a centre finds **one new palindrome**. For example, from the centre of `"aaa"` the expansion finds `"a"` and then `"aaa"`. So each centre adds the number of steps it can expand.

**Alternative:** a DP table `dp[i][j] = s[i]==s[j] && (j-i<2 || dp[i+1][j-1])`, counting the `true` cells. It is also O(n²) but uses O(n²) space.

**Pattern:** Expand around the centre (counting).

#### 2. Algorithm Walkthrough
1. Set `count = 0`.
2. For each `i`: `count += countPalindromes(i, i)` (odd) and `count += countPalindromes(i, i+1)` (even).
3. `countPalindromes(l, r)`: while the characters are in bounds and `s[l] == s[r]`, do `count++`, `l--` and `r++`. Return the count.

**Dry run:** `s = "aaa"`

| Centre | Palindromes found | Added |
|--------|-------------------|-------|
| (0, 0) | "a" | 1 |
| (0, 1) | "aa" | 1 |
| (1, 1) | "a", "aaa" | 2 |
| (1, 2) | "aa" | 1 |
| (2, 2) | "a" | 1 |
| (2, 3) | out of bounds | 0 |

Result: **6**. For `"abc"`, only the three single letters count, so the result is 3.

#### 3. Complexity Analysis
- **Time Complexity:** O(n²). There are 2n-1 centres, each with up to O(n) expansion.
- **Space Complexity:** O(1).

<a id="problem-105"></a>

## 105. Decode Ways

**LeetCode:** [91. Decode Ways](https://leetcode.com/problems/decode-ways/)

[Back to Index](#index)

### Problem Description
A message containing letters from A-Z can be encoded into numbers using the mapping 'A' -> "1", 'B' -> "2", ..., 'Z' -> "26". Given a string `s` of digits, return the number of ways to decode it.

#### Example 1:
```text
Input: s = "12"
Output: 2
```

#### Example 2:
```text
Input: s = "226"
Output: 3
```

#### Constraints:
- `1 <= s.length <= 10^5`
- `s` consists of printable ASCII characters.

### Solution
```java
class Solution {
    public int numDecodings(String s) {
        if (s == null || s.length() == 0 || s.charAt(0) == '0') return 0;
        int n = s.length();
        int prev2 = 1, prev1 = 1;
        for (int i = 1; i < n; i++) {
            int curr = 0;
            int singleDigit = s.charAt(i) - '0';
            int twoDigits = Integer.parseInt(s.substring(i - 1, i + 1));
            if (singleDigit >= 1) {
                curr += prev1;
            }
            if (twoDigits >= 10 && twoDigits <= 26) {
                curr += prev2;
            }
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.numDecodings("12"));  // Expected: 2
        System.out.println(s.numDecodings("226")); // Expected: 3
        System.out.println(s.numDecodings("06"));  // Expected: 0
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Each letter is encoded as a number from `1` to `26`. The task is to count how many ways the digit string can be decoded.

**Recurrence:** let `dp[i]` be the number of ways to decode the first `i` characters. The last piece of a decoding is either:
- **One digit** `s[i-1]`, which is valid only if it is not `'0'`. This adds `dp[i-1]` ways.
- **Two digits** `s[i-2..i-1]`, which is valid only if the value is between **10 and 26**. This adds `dp[i-2]` ways. Values like `"05"` are rejected because of the leading zero.

**The zeros are the tricky part:** `'0'` cannot stand alone. It must be part of `"10"` or `"20"`. A string that starts with `'0'` has **0** decodings.

Only `dp[i-1]` and `dp[i-2]` are needed, so two variables are enough. This works like Climbing Stairs (problem 99), but each step is only allowed when it is valid.

**Pattern:** 1D DP with conditional transitions.

#### 2. Algorithm Walkthrough
1. If `s` is empty or `s[0] == '0'`, return 0.
2. Set `prev2 = 1` (the empty prefix) and `prev1 = 1` (the first character).
3. For `i = 1 .. n-1`:
   - `curr = 0`.
   - If `s[i] != '0'`, `curr += prev1`.
   - If `10 ≤ int(s[i-1..i]) ≤ 26`, `curr += prev2`.
   - Shift `prev2 = prev1` and `prev1 = curr`.
4. Return `prev1`.

**Dry run:** `s = "226"`

| i | Single digit | Two digits | curr | prev2, prev1 |
|---|--------------|------------|------|--------------|
| init | | | | 1, 1 |
| 1 | '2' ✔ → +1 | "22" ✔ → +1 | 2 | 1, 2 |
| 2 | '6' ✔ → +2 | "26" ✔ → +1 | 3 | 2, 3 |

Result: **3** (`2 2 6`, `22 6` and `2 26`). Some other cases:
- `"12"` gives 2.
- `"10"` gives 1, because only "10" works.
- `"06"` gives 0.
- `"100"` gives 0. The last `'0'` cannot stand alone, and `"00"` is not between 10 and 26.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There is one pass, and each two-character `substring` and parse costs O(1).
- **Space Complexity:** O(1). Two rolling variables are used, plus a tiny temporary substring.

<a id="problem-106"></a>

## 106. Coin Change

**LeetCode:** [322. Coin Change](https://leetcode.com/problems/coin-change/)

[Back to Index](#index)

### Problem Description
Given an integer array `coins` representing coin denominations and an integer `amount`, return the fewest number of coins needed to make up that amount, or -1 if it cannot be made up.

#### Example 1:
```text
Input: coins = [1, 2, 5], amount = 11
Output: 3
```

#### Example 2:
```text
Input: coins = [2], amount = 3
Output: -1
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Arrays;

class Solution {
    public int coinChange(int[] coins, int amount) {
        int max = amount + 1;
        int[] dp = new int[amount + 1];
        Arrays.fill(dp, max);
        dp[0] = 0;

        for (int i = 1; i <= amount; i++) {
            for (int coin : coins) {
                if (coin <= i) {
                    dp[i] = Math.min(dp[i], dp[i - coin] + 1);
                }
            }
        }
        return dp[amount] > amount ? -1 : dp[amount];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.coinChange(new int[]{1, 2, 5}, 11)); // Expected: 3
        System.out.println(s.coinChange(new int[]{2}, 3));         // Expected: -1
        System.out.println(s.coinChange(new int[]{1}, 0));         // Expected: 0
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to find the **fewest coins** that add up to `amount`, with an unlimited supply of each coin.

**Why greedy fails:** always taking the largest coin first does not always work. With coins `[1, 3, 4]` and amount 6, greedy picks 4 + 1 + 1, which is 3 coins, but 3 + 3 uses only 2.

**Key insight (unbounded-knapsack DP):** let `dp[i]` be the fewest coins that make the amount `i`. The last coin used is some `coin ≤ i`, so:

```text
dp[i] = min over every coin <= i of (dp[i - coin] + 1)
```

The base case is `dp[0] = 0`. Amounts that cannot be made keep the value `amount + 1`, which works as "infinity". It can never be a real answer, because even using only 1-coins needs just `amount` coins. Using `amount + 1` instead of `Integer.MAX_VALUE` also avoids overflow when adding 1.

**Pattern:** 1D DP (unbounded knapsack, minimizing a count).

#### 2. Algorithm Walkthrough
1. Fill `dp[0..amount]` with `amount + 1`, then set `dp[0] = 0`.
2. For `i = 1..amount`, for each coin `≤ i`: `dp[i] = min(dp[i], dp[i - coin] + 1)`.
3. Return -1 if `dp[amount] > amount`, otherwise `dp[amount]`.

**Dry run:** `coins = [1, 2, 5]`, `amount = 11`

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|----|----|
| dp | 0 | 1 | 1 | 2 | 2 | 1 | 2 | 2 | 3 | 3 | 2 | **3** |

For example, `dp[11] = min(dp[10] + 1, dp[9] + 1, dp[6] + 1) = min(3, 4, 3) = 3`, which is 5 + 5 + 1.

Other cases: `coins = [2]`, `amount = 3` gives -1. `amount = 0` gives 0.

#### 3. Complexity Analysis
- **Time Complexity:** O(amount × C), where C is the number of coins. There are `amount` states, each checking every coin.
- **Space Complexity:** O(amount) for the `dp` array.

<a id="problem-107"></a>

## 107. Maximum Product Subarray

**LeetCode:** [152. Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/)

[Back to Index](#index)

### Problem Description
Given an integer array `nums`, find a contiguous non-empty subarray that has the largest product and return that product.

#### Example 1:
```text
Input: nums = [2, 3, -2, 4]
Output: 6
```

#### Example 2:
```text
Input: nums = [-2, 0, -1]
Output: 0
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
class Solution {
    public int maxProduct(int[] nums) {
        int maxProd = nums[0];
        int minProd = nums[0];
        int result = nums[0];

        for (int i = 1; i < nums.length; i++) {
            int num = nums[i];
            if (num < 0) {
                int temp = maxProd;
                maxProd = minProd;
                minProd = temp;
            }
            maxProd = Math.max(num, maxProd * num);
            minProd = Math.min(num, minProd * num);
            result = Math.max(result, maxProd);
        }
        return result;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.maxProduct(new int[]{2, 3, -2, 4}));  // Expected: 6
        System.out.println(s.maxProduct(new int[]{-2, 0, -1}));    // Expected: 0
        System.out.println(s.maxProduct(new int[]{-2, 3, -4}));    // Expected: 24
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to find the contiguous subarray with the **largest product**.

**Why a plain Kadane's algorithm fails:** with sums, a negative running total is never worth keeping. With products, a **negative number can turn the smallest product into the largest**. For example, a running product of -12 multiplied by -2 gives 24.

**Key insight:** at each index, track **both**:
- `maxProd`: the largest product of a subarray ending here.
- `minProd`: the smallest (most negative) product of a subarray ending here.

When `num < 0`, multiplying by it **swaps their roles**, so swap the two values first. Then each one either **extends** the previous subarray (`prev * num`) or **starts fresh** at `num`. Starting fresh also handles zeros, which reset both values.

**Pattern:** Kadane-style DP that tracks both the maximum and the minimum.

#### 2. Algorithm Walkthrough
1. Set `maxProd = minProd = result = nums[0]`.
2. For each `num` from index 1:
   - If `num < 0`, swap `maxProd` and `minProd`.
   - `maxProd = max(num, maxProd * num)`.
   - `minProd = min(num, minProd * num)`.
   - `result = max(result, maxProd)`.
3. Return `result`.

**Dry run 1:** `nums = [2, 3, -2, 4]`

| num | Swap? | maxProd | minProd | result |
|-----|-------|---------|---------|--------|
| 2 | - | 2 | 2 | 2 |
| 3 | no | 6 | 3 | 6 |
| -2 | yes | max(-2, 3×-2) = -2 | min(-2, 6×-2) = -12 | 6 |
| 4 | no | 4 | -48 | **6** |

**Dry run 2:** `nums = [-2, 3, -4]`
- At 3: max = 3 and min = -6.
- At -4: swap, then `max(-4, -6 × -4) = 24`.
- Result: **24**. The whole array is the best subarray, which only works because `minProd` was tracked.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There is one pass.
- **Space Complexity:** O(1).

<a id="problem-108"></a>

## 108. Word Break

**LeetCode:** [139. Word Break](https://leetcode.com/problems/word-break/)

[Back to Index](#index)

### Problem Description
Given a string `s` and a dictionary of strings `wordDict`, return true if `s` can be segmented into a space-separated sequence of one or more dictionary words.

#### Example 1:
```text
Input: s = "leetcode", wordDict = Arrays.asList("leet", "code"
Output: true
```

#### Example 2:
```text
Input: s = "applepenapple", wordDict = Arrays.asList("apple", "pen"
Output: true
```

#### Constraints:
- `1 <= s.length <= 10^5`
- `s` consists of printable ASCII characters.

### Solution
```java
import java.util.Arrays;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        Set<String> dict = new HashSet<>(wordDict);
        int n = s.length();
        boolean[] dp = new boolean[n + 1];
        dp[0] = true;

        for (int i = 1; i <= n; i++) {
            for (int j = 0; j < i; j++) {
                if (dp[j] && dict.contains(s.substring(j, i))) {
                    dp[i] = true;
                    break;
                }
            }
        }
        return dp[n];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.wordBreak("leetcode", Arrays.asList("leet", "code")));                         // Expected: true
        System.out.println(s.wordBreak("applepenapple", Arrays.asList("apple", "pen")));                   // Expected: true
        System.out.println(s.wordBreak("catsandog", Arrays.asList("cats", "dog", "sand", "and", "cat"))); // Expected: false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The question is whether `s` can be split into a sequence of dictionary words. Words can be reused.

**Brute force:** try every split recursively, which takes exponential time on inputs like `"aaaa…b"`.

**Key insight (prefix DP):** let `dp[i]` mean "the prefix `s[0..i)` can be split into words". Then `dp[i]` is true if there is some `j < i` such that:
- `dp[j]` is true (the first `j` characters can be split), **and**
- `s[j..i)` is a dictionary word.

The base case is `dp[0] = true`, because the empty prefix needs no words. The dictionary goes into a `HashSet` for O(1) lookups. As soon as one valid `j` is found for `i`, there is no need to try more, so the loop can `break`.

**Pattern:** 1D DP over prefixes, also called a segmentation DP.

#### 2. Algorithm Walkthrough
1. Put `wordDict` in a `dict` set. Create `dp[0..n]` with `dp[0] = true`.
2. For `i = 1..n`, for `j = 0..i-1`:
   - If `dp[j] && dict.contains(s.substring(j, i))`, set `dp[i] = true` and `break`.
3. Return `dp[n]`.

**Dry run:** `s = "leetcode"`, `wordDict = ["leet", "code"]`

| i | Prefix | Split found | dp[i] |
|---|--------|-------------|-------|
| 0 | "" | base case | T |
| 1–3 | "l", "le", "lee" | none | F |
| 4 | "leet" | j = 0: dp[0] ✔ and "leet" ✔ | **T** |
| 5–7 | | none | F |
| 8 | "leetcode" | j = 4: dp[4] ✔ and "code" ✔ | **T** |

Result: **true**. `"catsandog"` with `["cats", "dog", "sand", "and", "cat"]` gives false, because "og" is never a word.

**Optimization:** let `j` go back only up to the length of the longest dictionary word.

#### 3. Complexity Analysis
- **Time Complexity:** O(n³) in the worst case. There are O(n²) `(i, j)` pairs, and each `substring` and hash costs O(n). Limiting `j` by the longest word length L gives O(n · L²).
- **Space Complexity:** O(n + D) for `dp` and the dictionary set, where D is the total length of the dictionary words.

<a id="problem-109"></a>

## 109. Longest Increasing Subsequence

**LeetCode:** [300. Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/)

[Back to Index](#index)

### Problem Description
Given an integer array `nums`, return the length of the longest strictly increasing subsequence.

#### Example 1:
```text
Input: nums = [10, 9, 2, 5, 3, 7, 101, 18]
Output: 4
```

#### Example 2:
```text
Input: nums = [0, 1, 0, 3, 2, 3]
Output: 4
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
class Solution {
    public int lengthOfLIS(int[] nums) {
        int[] tails = new int[nums.length];
        int size = 0;
        for (int num : nums) {
            int i = 0, j = size;
            while (i < j) {
                int mid = (i + j) / 2;
                if (tails[mid] < num) {
                    i = mid + 1;
                } else {
                    j = mid;
                }
            }
            tails[i] = num;
            if (i == size) size++;
        }
        return size;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.lengthOfLIS(new int[]{10, 9, 2, 5, 3, 7, 101, 18})); // Expected: 4
        System.out.println(s.lengthOfLIS(new int[]{0, 1, 0, 3, 2, 3}));           // Expected: 4
        System.out.println(s.lengthOfLIS(new int[]{7, 7, 7, 7, 7, 7, 7}));        // Expected: 1
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to find the length of the longest **strictly increasing subsequence**. The elements do not need to be next to each other.

**O(n²) DP:** `dp[i] = 1 + max(dp[j])` over the `j < i` with `nums[j] < nums[i]`. This is easy to write but quadratic.

**Key insight (patience sorting, O(n log n)):** keep an array `tails`, where `tails[k]` is the **smallest possible last value** of an increasing subsequence of length `k+1` found so far.
- `tails` is always **sorted**. A longer subsequence always ends with a larger value.
- For each `num`, binary-search for the **first `tails[k] ≥ num`**:
  - If there is none, `num` extends the longest subsequence, so append it and grow `size`.
  - Otherwise, **replace** `tails[k]` with `num`. A smaller ending value gives future numbers more room to extend that length.

Note that `tails` is **not** necessarily a real subsequence. Only its **length** is guaranteed to be correct.

**Pattern:** Greedy + binary search (lower bound).

#### 2. Algorithm Walkthrough
1. Set `size = 0`.
2. For each `num`:
   - Binary search on `[0, size)` for the first index `i` with `tails[i] ≥ num`. If `tails[mid] < num`, move right with `i = mid + 1`. Otherwise use `j = mid`.
   - Set `tails[i] = num`. If `i == size`, do `size++`.
3. Return `size`.

**Dry run:** `nums = [10, 9, 2, 5, 3, 7, 101, 18]`

| num | Position | tails | size |
|-----|----------|-------|------|
| 10 | 0 (append) | [10] | 1 |
| 9 | 0 (replace) | [9] | 1 |
| 2 | 0 (replace) | [2] | 1 |
| 5 | 1 (append) | [2, 5] | 2 |
| 3 | 1 (replace) | [2, 3] | 2 |
| 7 | 2 (append) | [2, 3, 7] | 3 |
| 101 | 3 (append) | [2, 3, 7, 101] | 4 |
| 18 | 3 (replace) | [2, 3, 7, 18] | 4 |

Result: **4** (for example `2, 3, 7, 101`).

Using `<` in the binary search (a lower bound) keeps the subsequence **strictly** increasing, because equal values replace each other instead of being appended.

#### 3. Complexity Analysis
- **Time Complexity:** O(n log n). There are n binary searches over at most n entries.
- **Space Complexity:** O(n) for `tails`.

<a id="problem-110"></a>

## 110. Partition Equal Subset Sum

**LeetCode:** [416. Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/)

[Back to Index](#index)

### Problem Description
Given an integer array `nums`, return true if the array can be partitioned into two subsets such that the sum of elements in both subsets is equal.

#### Example 1:
```text
Input: nums = [1, 5, 11, 5]
Output: true
```

#### Example 2:
```text
Input: nums = [1, 2, 3, 5]
Output: false
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `-10^9 <= target <= 10^9`

### Solution
```java
class Solution {
    public boolean canPartition(int[] nums) {
        int totalSum = 0;
        for (int num : nums) totalSum += num;
        if (totalSum % 2 != 0) return false;

        int target = totalSum / 2;
        boolean[] dp = new boolean[target + 1];
        dp[0] = true;

        for (int num : nums) {
            for (int j = target; j >= num; j--) {
                dp[j] = dp[j] || dp[j - num];
            }
        }
        return dp[target];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.canPartition(new int[]{1, 5, 11, 5})); // Expected: true
        System.out.println(s.canPartition(new int[]{1, 2, 3, 5}));  // Expected: false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The question is whether the array can be split into two subsets with equal sums.

**Simplification:** both halves must add up to `total / 2`. So:
- If `total` is **odd**, the answer is impossible, so return `false`.
- Otherwise, the question becomes: **is there a subset that adds up to `target = total / 2`?** The rest of the elements automatically make up the other half.

**Key insight (0/1 knapsack):** let `dp[j]` mean "some subset of the numbers processed so far adds up to `j`". For each number, a sum `j` becomes reachable if `j - num` was reachable before.

**The loop must go backwards:** looping `j` from `target` down to `num` makes sure `dp[j - num]` still has the value from **before** this number was considered. That way, each number is used **at most once**. Looping forwards would let the same number be used again, which is the unbounded version.

**Pattern:** 0/1 knapsack (subset sum) with a 1D array.

#### 2. Algorithm Walkthrough
1. Compute `total`. If it is odd, return `false`.
2. Set `target = total / 2` and `dp[0] = true`.
3. For each `num`, for `j = target` down to `num`: `dp[j] |= dp[j - num]`.
4. Return `dp[target]`.

**Dry run:** `nums = [1, 5, 11, 5]`, `total = 22`, `target = 11`

| After num | Reachable sums (≤ 11) |
|-----------|-----------------------|
| start | {0} |
| 1 | {0, 1} |
| 5 | {0, 1, 5, 6} |
| 11 | {0, 1, 5, 6, **11**} |
| 5 | {0, 1, 5, 6, 10, 11} |

Result: **true** (`[11]` and `[1, 5, 5]`). `[1, 2, 3, 5]` has total 11, which is odd, so the result is false.

#### 3. Complexity Analysis
- **Time Complexity:** O(n × target), which is O(n × sum/2).
- **Space Complexity:** O(target) for the 1D `dp` array, compared with O(n × target) for a 2D table.

<a id="cat-2-d-dynamic-programming"></a>

# 2-D Dynamic Programming

<a id="problem-111"></a>

## 111. Unique Paths

**LeetCode:** [62. Unique Paths](https://leetcode.com/problems/unique-paths/)

[Back to Index](#index)

### Problem Description
Given the integers `m` and `n` representing the dimensions of an `m x n` grid, return the number of possible unique paths from the top-left corner `(0, 0)` to the bottom-right corner `(m - 1, n - 1)`. The robot can only move either down or right at any point in time.

#### Example 1:
```text
Input: m = 3, n = 7
Output: 28
```

#### Example 2:
```text
Input: m = 3, n = 2
Output: 3
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Arrays;

class Solution {
    public int uniquePaths(int m, int n) {
        int[] dp = new int[n];
        Arrays.fill(dp, 1);
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[j] += dp[j - 1];
            }
        }
        return dp[n - 1];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.uniquePaths(3, 7)); // Expected: 28
        System.out.println(s.uniquePaths(3, 2)); // Expected: 3
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
A robot moves only **right** or **down** from the top-left to the bottom-right corner of an `m × n` grid. The task is to count the distinct paths.

**Recurrence:** a cell can be entered only from **above** or from the **left**:

```text
paths[i][j] = paths[i-1][j] + paths[i][j-1]
```

Every cell in the first row or first column has exactly 1 path, a straight line.

**Space optimization:** row `i` depends only on row `i-1` and on the cells to its left in the same row. So one 1D array is enough. Before the update, `dp[j]` still holds the value from the row above, and `dp[j-1]` already holds the new value for the left neighbour. That gives `dp[j] += dp[j-1]`.

**Math alternative:** a path is any arrangement of `m-1` down moves and `n-1` right moves, so the answer is the binomial coefficient `C(m+n-2, m-1)`.

**Pattern:** 2D grid DP, compressed to 1D.

#### 2. Algorithm Walkthrough
1. Fill `dp[0..n-1]` with 1. This is the first row.
2. For each row `i = 1..m-1`, for `j = 1..n-1`: `dp[j] += dp[j-1]`. `dp[0]` stays 1, because it is the first column.
3. Return `dp[n-1]`.

**Dry run:** `m = 3`, `n = 7`

| Row | dp |
|-----|----|
| 0 | [1, 1, 1, 1, 1, 1, 1] |
| 1 | [1, 2, 3, 4, 5, 6, 7] |
| 2 | [1, 3, 6, 10, 15, 21, **28**] |

Result: **28**. This matches `C(8, 2) = 28`.

#### 3. Complexity Analysis
- **Time Complexity:** O(m × n). Every cell is computed once.
- **Space Complexity:** O(n) for one row. Using `min(m, n)` as the row length gives O(min(m, n)).

<a id="problem-112"></a>

## 112. Longest Common Subsequence

**LeetCode:** [1143. Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/)

[Back to Index](#index)

### Problem Description
Given two strings `text1` and `text2`, return the length of their longest common subsequence. If there is no common subsequence, return `0`.

#### Example 1:
```text
Input: text1 = "abcde", text2 = "ace"
Output: 3
```

#### Example 2:
```text
Input: text1 = "abc", text2 = "def"
Output: 0
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        int m = text1.length();
        int n = text2.length();
        int[][] dp = new int[m + 1][n + 1];

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                    dp[i][j] = 1 + dp[i - 1][j - 1];
                } else {
                    dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
                }
            }
        }

        return dp[m][n];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.longestCommonSubsequence("abcde", "ace")); // Expected: 3
        System.out.println(s.longestCommonSubsequence("abc", "def"));   // Expected: 0
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to find the length of the longest sequence that appears in **both** strings in the same order. The characters do not need to be next to each other.

**Key insight (2D DP over prefixes):** let `dp[i][j]` be the LCS length of `text1[0..i)` and `text2[0..j)`. Compare the last characters of the two prefixes:
- **They match:** the character can be part of the LCS, so `dp[i][j] = 1 + dp[i-1][j-1]`.
- **They differ:** at least one of them is not in the LCS, so drop one and keep the better result: `max(dp[i-1][j], dp[i][j-1])`.

Row 0 and column 0 stay 0, because a common subsequence with an empty string has length 0. The table is one size larger than the strings so that these base cases need no special handling.

**Pattern:** 2D DP on two sequences (also used for edit distance, problem 119).

#### 2. Algorithm Walkthrough
1. Create `dp[m+1][n+1]`, filled with 0.
2. For `i = 1..m`, for `j = 1..n`:
   - If `text1[i-1] == text2[j-1]`, set `dp[i][j] = 1 + dp[i-1][j-1]`.
   - Otherwise, set `dp[i][j] = max(dp[i-1][j], dp[i][j-1])`.
3. Return `dp[m][n]`.

**Dry run:** `text1 = "abcde"`, `text2 = "ace"`

|   | "" | a | c | e |
|---|----|---|---|---|
| "" | 0 | 0 | 0 | 0 |
| a | 0 | **1** | 1 | 1 |
| b | 0 | 1 | 1 | 1 |
| c | 0 | 1 | **2** | 2 |
| d | 0 | 1 | 2 | 2 |
| e | 0 | 1 | 2 | **3** |

Result: **3** (`"ace"`). The bold cells are the diagonal matches. Following them back from `dp[5][3]` rebuilds the subsequence.

#### 3. Complexity Analysis
- **Time Complexity:** O(m × n). Each cell is filled once.
- **Space Complexity:** O(m × n) for the table. Each row depends only on the row above, so two rows are enough for O(min(m, n)).

<a id="problem-113"></a>

## 113. Best Time to Buy and Sell Stock with Cooldown

**LeetCode:** [309. Best Time to Buy and Sell Stock with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/)

[Back to Index](#index)

### Problem Description
You are given an array `prices` where `prices[i]` is the price of a given stock on the `i`-th day. Find the maximum profit you can achieve with unlimited transactions, with the condition that after selling your stock, you cannot buy stock on the next day (cooldown of 1 day).

#### Example 1:
```text
Input: prices = prices
Output: 3
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int maxProfit(int[] prices) {
        if (prices == null || prices.length == 0) return 0;

        int held = -prices[0];
        int sold = 0;
        int rest = 0;

        for (int i = 1; i < prices.length; i++) {
            int prevSold = sold;
            sold = held + prices[i];
            held = Math.max(held, rest - prices[i]);
            rest = Math.max(rest, prevSold);
        }

        return Math.max(sold, rest);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] prices = {1, 2, 3, 0, 2};
        System.out.println(s.maxProfit(prices)); // Expected: 3
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Stocks can be traded any number of times, but **after selling, you must wait one day** (a cooldown) before buying again.

**Key insight (a state machine):** at the end of each day, you are in exactly one of three states:

| State | Meaning | Reached from |
|-------|---------|--------------|
| `held` | holding a stock | kept holding, or **bought today from `rest`** |
| `sold` | sold today, so tomorrow is a cooldown | was `held` yesterday, sold today |
| `rest` | not holding, free to buy | rested again, or yesterday's `sold` cooldown ended |

Transitions for day `i`:
- `sold = held + price`
- `held = max(held, rest - price)`. Buying is allowed **only from `rest`**, never straight after a sale. That is how the cooldown is enforced.
- `rest = max(rest, prevSold)`

`prevSold` saves yesterday's `sold` before it is overwritten. `held` is updated after `sold`, so `sold` still uses yesterday's `held`, and `held` uses yesterday's `rest`, which has not been updated yet.

**Pattern:** DP with a state machine.

#### 2. Algorithm Walkthrough
1. Set `held = -prices[0]` (bought on day 0), `sold = 0` and `rest = 0`.
2. For each later day, apply the three transitions in order.
3. Return `max(sold, rest)`. Ending while still holding a stock is never optimal.

**Dry run:** `prices = [1, 2, 3, 0, 2]`

| Day | Price | sold | held | rest |
|-----|-------|------|------|------|
| 0 | 1 | 0 | -1 | 0 |
| 1 | 2 | 1 | -1 | 0 |
| 2 | 3 | 2 | -1 | 1 |
| 3 | 0 | -1 | **1** (buy from rest = 1) | 2 |
| 4 | 2 | **3** | 1 | 2 |

Result: `max(3, 2)` = **3**. The trades are: buy at 1, sell at 3, cool down, buy at 0, sell at 2.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There is one pass with constant work per day.
- **Space Complexity:** O(1). Only three state variables are kept.

<a id="problem-114"></a>

## 114. Coin Change II

**LeetCode:** [518. Coin Change II](https://leetcode.com/problems/coin-change-ii/)

[Back to Index](#index)

### Problem Description
You are given an integer array `coins` representing coins of different denominations and an integer `amount` representing a total amount of money. Return the number of combinations that make up that amount. You may assume you have an infinite number of each kind of coin.

#### Example 1:
```text
Input: amount = 5, coins = coins
Output: 4
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int change(int amount, int[] coins) {
        int[] dp = new int[amount + 1];
        dp[0] = 1;

        for (int coin : coins) {
            for (int i = coin; i <= amount; i++) {
                dp[i] += dp[i - coin];
            }
        }

        return dp[amount];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] coins = {1, 2, 5};
        System.out.println(s.change(5, coins)); // Expected: 4
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to count the **combinations** of coins that add up to `amount`, with an unlimited supply of each coin. **Order does not matter**: `1+2` and `2+1` are the same combination.

**Key insight (the loop order decides what is counted):**
- **Coins in the outer loop, amounts in the inner loop:** each combination is counted once, with its coins in the order they appear in `coins`. After the loop for coin `c` finishes, `dp[i]` counts the combinations that use only the coins up to and including `c`.
- If the loops were swapped (amounts outside), `dp` would count **ordered sequences**, so `1+2` and `2+1` would both be counted. That is a different problem (Combination Sum IV).

**Recurrence:** `dp[i] += dp[i - coin]`, which means "the ways to make `i - coin`, plus one more of this coin". The inner loop goes **forwards** (from `coin` up to `amount`), so the same coin can be used again, which is the unbounded knapsack. `dp[0] = 1`, because there is one way to make 0: use no coins.

**Pattern:** Unbounded knapsack (counting combinations).

#### 2. Algorithm Walkthrough
1. Create `dp[0..amount]` with `dp[0] = 1`.
2. For each `coin`, for `i = coin..amount`: `dp[i] += dp[i - coin]`.
3. Return `dp[amount]`.

**Dry run:** `amount = 5`, `coins = [1, 2, 5]`

| After coin | dp[0..5] |
|------------|----------|
| start | [1, 0, 0, 0, 0, 0] |
| 1 | [1, 1, 1, 1, 1, 1] |
| 2 | [1, 1, 2, 2, 3, 3] |
| 5 | [1, 1, 2, 2, 3, **4**] |

Result: **4** (`5`, `2+2+1`, `2+1+1+1` and `1+1+1+1+1`).

#### 3. Complexity Analysis
- **Time Complexity:** O(C × amount), where C is the number of coins.
- **Space Complexity:** O(amount).

<a id="problem-115"></a>

## 115. Target Sum

**LeetCode:** [494. Target Sum](https://leetcode.com/problems/target-sum/)

[Back to Index](#index)

### Problem Description
You are given an integer array `nums` and an integer `target`. Build an expression using `+` and `-` before each integer in `nums` and evaluate it. Return the number of different expressions that evaluate to `target`.

#### Example 1:
```text
Input: nums = [1, 1, 1, 1, 1], target = 3
Output: 5
Explanation: choose which one of the five 1s gets a "-" sign: 5 ways.
```

#### Example 2:
```text
Input: nums = [1], target = 1
Output: 1
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `-10^9 <= target <= 10^9`

### Solution
```java
class Solution {
    public int findTargetSumWays(int[] nums, int target) {
        int totalSum = 0;
        for (int num : nums) {
            totalSum += num;
        }

        if (totalSum < Math.abs(target) || (totalSum + target) % 2 != 0) {
            return 0;
        }

        int subsetSum = (totalSum + target) / 2;
        int[] dp = new int[subsetSum + 1];
        dp[0] = 1;

        for (int num : nums) {
            for (int j = subsetSum; j >= num; j--) {
                dp[j] += dp[j - num];
            }
        }

        return dp[subsetSum];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] nums = {1, 1, 1, 1, 1};
        System.out.println(s.findTargetSumWays(nums, 3)); // Expected: 5
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Each number gets a `+` or `-` sign in front of it. The task is to count the sign choices whose total equals `target`.

**Brute force:** try all 2ⁿ sign choices.

**Key insight (turn it into subset sum):** split the numbers into `P` (the positive ones) and `N` (the negative ones):
- `P - N = target`
- `P + N = total`
- Adding the two equations gives **`P = (total + target) / 2`**.

So the question becomes: **how many subsets add up to `(total + target) / 2`?** That is the 0/1-knapsack counting problem.

**Feasibility checks:**
- If `|target| > total`, even giving every number the same sign cannot reach the target.
- If `(total + target)` is odd, `P` would not be a whole number.

In both cases, the answer is 0.

**Pattern:** An algebraic rewrite, followed by a 0/1 knapsack count.

#### 2. Algorithm Walkthrough
1. Compute `totalSum`. If `totalSum < |target|` or `(totalSum + target)` is odd, return 0.
2. Set `subsetSum = (totalSum + target) / 2` and `dp[0] = 1`.
3. For each `num`, for `j = subsetSum` down to `num`: `dp[j] += dp[j - num]`. Going **backwards** means each number is used at most once.
4. Return `dp[subsetSum]`.

**Dry run:** `nums = [1, 1, 1, 1, 1]`, `target = 3`
- `total = 5` and `subsetSum = (5 + 3) / 2 = 4`.

| After num # | dp[0..4] |
|-------------|----------|
| start | [1, 0, 0, 0, 0] |
| 1 | [1, 1, 0, 0, 0] |
| 2 | [1, 2, 1, 0, 0] |
| 3 | [1, 3, 3, 1, 0] |
| 4 | [1, 4, 6, 4, 1] |
| 5 | [1, 5, 10, 10, **5**] |

Result: **5**. Choose which four 1s are positive, and there are `C(5, 4) = 5` ways. Zeros in `nums` are handled correctly, because `dp[j] += dp[j]` doubles the count, once for each sign of the zero.

#### 3. Complexity Analysis
- **Time Complexity:** O(n × subsetSum).
- **Space Complexity:** O(subsetSum).

<a id="problem-116"></a>

## 116. Interleaving String

**LeetCode:** [97. Interleaving String](https://leetcode.com/problems/interleaving-string/)

[Back to Index](#index)

### Problem Description
Given strings `s1`, `s2`, and `s3`, determine whether `s3` is formed by an interleaving of `s1` and `s2`.

#### Example 1:
```text
Input: s1 = "aabcc", s2 = "dbbca", s3 = "aadbbcbcac"
Output: true
```

#### Example 2:
```text
Input: s1 = "aabcc", s2 = "dbbca", s3 = "aadbbbaccc"
Output: false
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public boolean isInterleave(String s1, String s2, String s3) {
        int m = s1.length();
        int n = s2.length();
        if (m + n != s3.length()) {
            return false;
        }

        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;

        for (int i = 1; i <= m; i++) {
            dp[i][0] = dp[i - 1][0] && s1.charAt(i - 1) == s3.charAt(i - 1);
        }

        for (int j = 1; j <= n; j++) {
            dp[0][j] = dp[0][j - 1] && s2.charAt(j - 1) == s3.charAt(j - 1);
        }

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                char c = s3.charAt(i + j - 1);
                dp[i][j] = (dp[i - 1][j] && s1.charAt(i - 1) == c) ||
                           (dp[i][j - 1] && s2.charAt(j - 1) == c);
            }
        }

        return dp[m][n];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.isInterleave("aabcc", "dbbca", "aadbbcbcac")); // Expected: true
        System.out.println(s.isInterleave("aabcc", "dbbca", "aadbbbaccc")); // Expected: false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The question is whether `s3` can be formed by **interleaving** `s1` and `s2`, keeping the order of the characters within each string.

**Why greedy or two pointers fail:** when `s1[i]` and `s2[j]` both match the next character of `s3`, either choice could be the right one. Trying both choices recursively takes exponential time.

**Key insight (2D DP):** let `dp[i][j]` mean "the first `i` characters of `s1` and the first `j` characters of `s2` can interleave to form the first `i + j` characters of `s3`". The last character, `c = s3[i+j-1]`, came from one of the two strings:
- From `s1`: `dp[i-1][j] && s1[i-1] == c`.
- From `s2`: `dp[i][j-1] && s2[j-1] == c`.

`dp[i][j]` is true if either case holds.

**Base cases:**
- `dp[0][0] = true`.
- Row 0 and column 0 mean using only `s2` or only `s1`. Each is true as long as that string's prefix matches the start of `s3`.

**Pruning:** if `m + n != len(s3)`, return `false` immediately.

**Pattern:** 2D DP over two string prefixes.

#### 2. Algorithm Walkthrough
1. If the lengths do not add up, return `false`.
2. Set `dp[0][0] = true`, then fill column 0 using `s1` and row 0 using `s2`.
3. For `i = 1..m`, for `j = 1..n`: apply the recurrence with `c = s3[i+j-1]`.
4. Return `dp[m][n]`.

**Dry run:** a small example, `s1 = "ab"`, `s2 = "c"`, `s3 = "acb"`

|   | "" | c |
|---|----|---|
| "" | T | F ('c' ≠ 'a') |
| a | T ('a' = 'a') | T (from the left: s2 'c' = s3[1]) |
| b | F ('b' ≠ 'c') | **T** (from above: s1 'b' = s3[2]) |

Result: **true**. For the problem's example (`"aabcc"`, `"dbbca"`, `"aadbbcbcac"`), the result is true. With `s3 = "aadbbbaccc"`, the result is false.

#### 3. Complexity Analysis
- **Time Complexity:** O(m × n). Each cell is filled once.
- **Space Complexity:** O(m × n). Each row depends only on itself and the row above, so a 1D array of size n+1 gives O(n).

<a id="problem-117"></a>

## 117. Longest Increasing Path in a Matrix

**LeetCode:** [329. Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/)

[Back to Index](#index)

### Problem Description
Given an `m x n` integers matrix, return the length of the longest increasing path in matrix. From each cell, you can move in four directions (up, down, left, right), but not diagonally or outside the boundary.

#### Example 1:
```text
Input: matrix = matrix
Output: 4
```

#### Constraints:
- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 200`

### Solution
```java
class Solution {
    private int[][] memo;
    private int[][] dirs = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};

    public int longestIncreasingPath(int[][] matrix) {
        if (matrix == null || matrix.length == 0 || matrix[0].length == 0) return 0;
        int m = matrix.length;
        int n = matrix[0].length;
        memo = new int[m][n];

        int maxPath = 0;
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                maxPath = Math.max(maxPath, dfs(matrix, i, j));
            }
        }
        return maxPath;
    }

    private int dfs(int[][] matrix, int r, int c) {
        if (memo[r][c] != 0) return memo[r][c];

        int max = 1;
        for (int[] dir : dirs) {
            int nr = r + dir[0];
            int nc = c + dir[1];
            if (nr >= 0 && nr < matrix.length && nc >= 0 && nc < matrix[0].length && matrix[nr][nc] > matrix[r][c]) {
                max = Math.max(max, 1 + dfs(matrix, nr, nc));
            }
        }

        memo[r][c] = max;
        return max;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] matrix = {
            {9, 9, 4},
            {6, 6, 8},
            {2, 1, 1}
        };
        System.out.println(s.longestIncreasingPath(matrix)); // Expected: 4
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to find the longest path in the matrix where each step moves up, down, left or right to a **strictly larger** value.

**Key insight:** because every step must go to a larger value, a path can never return to a cell. The "move to a larger neighbour" graph is therefore a **DAG**, and no visited set is needed. In a DAG, the longest path **starting at a cell** depends only on that cell, so it can be **memoized**:

```text
lip(r, c) = 1 + max(lip(neighbour)) over every neighbour whose value > matrix[r][c]
```

Each cell's answer is computed **once** and then reused by every path that reaches it. That turns an exponential search into a linear one.

**Pattern:** DFS + memoization on a DAG. Another option is a topological sort, peeling cells layer by layer starting from local maxima.

#### 2. Algorithm Walkthrough
1. Create `memo[m][n]` filled with 0, meaning "not computed". Every real answer is at least 1.
2. For every cell, set `maxPath = max(maxPath, dfs(i, j))`.
3. `dfs(r, c)`:
   - If `memo[r][c] != 0`, return it.
   - Set `max = 1` (the cell by itself).
   - For each neighbour with a larger value: `max = max(max, 1 + dfs(neighbour))`.
   - Store the result in `memo[r][c]` and return it.

**Dry run:** `matrix = [[9, 9, 4], [6, 6, 8], [2, 1, 1]]`

| Cell (value) | Larger neighbours | lip |
|--------------|-------------------|-----|
| (0,0) 9 | none | 1 |
| (1,0) 6 | 9 (0,0) | 2 |
| (2,0) 2 | 6 (1,0) | 3 |
| (2,1) 1 | 2 (2,0), 6 (1,1) | 1 + max(3, 2) = **4** |
| (1,1) 6 | 9 (0,1), 8 (1,2) | 1 + max(1, 1) = 2 |

Result: **4** (`1 → 2 → 6 → 9`)

#### 3. Complexity Analysis
- **Time Complexity:** O(M × N). Each cell is computed once, with 4 neighbour checks. Every later call to it is an O(1) memo lookup.
- **Space Complexity:** O(M × N) for the memo table and for the recursion depth in the worst case, for example a snake-shaped increasing path.

<a id="problem-118"></a>

## 118. Distinct Subsequences

**LeetCode:** [115. Distinct Subsequences](https://leetcode.com/problems/distinct-subsequences/)

[Back to Index](#index)

### Problem Description
Given two strings `s` and `t`, return the number of distinct subsequences of `s` which equals `t`.

#### Example 1:
```text
Input: s = "rabbbit", t = "rabbit"
Output: 3
```

#### Example 2:
```text
Input: s = "babgbag", t = "bag"
Output: 5
```

#### Constraints:
- `1 <= s.length, t.length <= 10^5`
- `s` and `t` consist of lowercase English letters.

### Solution
```java
class Solution {
    public int numDistinct(String s, String t) {
        int m = s.length();
        int n = t.length();
        int[][] dp = new int[m + 1][n + 1];

        for (int i = 0; i <= m; i++) {
            dp[i][0] = 1;
        }

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (s.charAt(i - 1) == t.charAt(j - 1)) {
                    dp[i][j] = dp[i - 1][j - 1] + dp[i - 1][j];
                } else {
                    dp[i][j] = dp[i - 1][j];
                }
            }
        }

        return dp[m][n];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.numDistinct("rabbbit", "rabbit")); // Expected: 3
        System.out.println(s.numDistinct("babgbag", "bag"));    // Expected: 5
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to count how many **distinct ways** `t` can be formed as a subsequence of `s`. Two ways are different if they use different index positions in `s`.

**Key insight (2D DP):** let `dp[i][j]` be the number of ways to form `t[0..j)` from `s[0..i)`. Look at the last character of `s`, which is `s[i-1]`:
- **It is always possible to skip it:** that gives `dp[i-1][j]` ways.
- **If `s[i-1] == t[j-1]`, it can also be used** to match the last character of `t`: that gives `dp[i-1][j-1]` more ways.

So when the characters match, `dp[i][j] = dp[i-1][j-1] + dp[i-1][j]`. Otherwise, `dp[i][j] = dp[i-1][j]`.

**Base cases:**
- `dp[i][0] = 1`. There is one way to form the empty string: choose nothing.
- `dp[0][j > 0] = 0`. A non-empty `t` cannot be formed from an empty `s`.

Unlike LCS (problem 112), this is a **counting** problem, so the two cases are **added**, not compared with `max`.

**Pattern:** 2D DP on two sequences (counting).

#### 2. Algorithm Walkthrough
1. Create `dp[m+1][n+1]` with `dp[i][0] = 1` for every `i`.
2. For `i = 1..m`, for `j = 1..n`: apply the recurrence.
3. Return `dp[m][n]`.

**Dry run:** a small example, `s = "abb"`, `t = "ab"`

|   | "" | a | b |
|---|----|---|---|
| "" | 1 | 0 | 0 |
| a | 1 | 1 (match: 1 + 0) | 0 |
| b | 1 | 1 | 1 (match: 1 + 0) |
| b | 1 | 1 | **2** (match: 1 + 1) |

Result: **2** (`a b_` and `a _b`). For `s = "rabbbit"` and `t = "rabbit"`, the result is **3**, one for each of the three `b`s that can be left out.

#### 3. Complexity Analysis
- **Time Complexity:** O(m × n).
- **Space Complexity:** O(m × n). Each row depends only on the row above, so it can be reduced to O(n) with a 1D array updated with `j` going backwards.

<a id="problem-119"></a>

## 119. Edit Distance

**LeetCode:** [72. Edit Distance](https://leetcode.com/problems/edit-distance/)

[Back to Index](#index)

### Problem Description
Given two strings `word1` and `word2`, return the minimum number of operations required to convert `word1` to `word2`. Permitted operations are inserting, deleting, or replacing a character.

#### Example 1:
```text
Input: word1 = "horse", word2 = "ros"
Output: 3
```

#### Example 2:
```text
Input: word1 = "intention", word2 = "execution"
Output: 5
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int minDistance(String word1, String word2) {
        int m = word1.length();
        int n = word2.length();
        int[][] dp = new int[m + 1][n + 1];

        for (int i = 0; i <= m; i++) {
            dp[i][0] = i;
        }
        for (int j = 0; j <= n; j++) {
            dp[0][j] = j;
        }

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (word1.charAt(i - 1) == word2.charAt(j - 1)) {
                    dp[i][j] = dp[i - 1][j - 1];
                } else {
                    dp[i][j] = 1 + Math.min(dp[i - 1][j - 1],
                                   Math.min(dp[i - 1][j],
                                            dp[i][j - 1]));
                }
            }
        }

        return dp[m][n];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.minDistance("horse", "ros"));            // Expected: 3
        System.out.println(s.minDistance("intention", "execution")); // Expected: 5
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to find the minimum number of **insertions, deletions or replacements** that turn `word1` into `word2` (the Levenshtein distance).

**Key insight (2D DP over prefixes):** let `dp[i][j]` be the edit distance between `word1[0..i)` and `word2[0..j)`. Compare the last characters:
- **They match:** no operation is needed, so `dp[i][j] = dp[i-1][j-1]`.
- **They differ:** do one operation and solve the smaller problem that is left:
  - **Replace** `word1[i-1]` with `word2[j-1]`: `dp[i-1][j-1] + 1`.
  - **Delete** `word1[i-1]`: `dp[i-1][j] + 1`.
  - **Insert** `word2[j-1]`: `dp[i][j-1] + 1`.

  Take the smallest of the three.

**Base cases:**
- `dp[i][0] = i`: delete all `i` characters.
- `dp[0][j] = j`: insert all `j` characters.

**Pattern:** 2D DP on two sequences (edit distance).

#### 2. Algorithm Walkthrough
1. Fill row 0 with `0..n` and column 0 with `0..m`.
2. For each `(i, j)`: if the characters match, copy the diagonal value. Otherwise, set `1 + min(diagonal, up, left)`.
3. Return `dp[m][n]`.

**Dry run:** `word1 = "horse"`, `word2 = "ros"`

|   | "" | r | o | s |
|---|----|---|---|---|
| "" | 0 | 1 | 2 | 3 |
| h | 1 | 1 | 2 | 3 |
| o | 2 | 2 | **1** | 2 |
| r | 3 | **2** | 2 | 2 |
| s | 4 | 3 | 3 | **2** |
| e | 5 | 4 | 4 | **3** |

Result: **3**. The steps are: replace h → r (`rorse`), delete r (`rose`), delete e (`ros`).

#### 3. Complexity Analysis
- **Time Complexity:** O(m × n).
- **Space Complexity:** O(m × n). Keeping only two rows, or one row plus a saved diagonal value, reduces it to O(n).

<a id="problem-120"></a>

## 120. Burst Balloons

**LeetCode:** [312. Burst Balloons](https://leetcode.com/problems/burst-balloons/)

[Back to Index](#index)

### Problem Description
You are given `n` balloons, indexed from `0` to `n - 1`, where each balloon is painted with a number on it represented by an array `nums`. If you burst the `i`-th balloon, you get `nums[i - 1] * nums[i] * nums[i + 1]` coins. If `i - 1` or `i + 1` goes out of bounds, treat it as a balloon with value `1`. Return the maximum coins you can collect by bursting the balloons wisely.

#### Example 1:
```text
Input: nums = [3, 1, 5, 8]
Output: 167
Explanation: burst 1, 5, 3, 8 in that order: 3*1*5 + 3*5*8 + 1*3*8 + 1*8*1 = 167.
```

#### Example 2:
```text
Input: nums = [1, 5]
Output: 10
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `1 <= k <= nums.length`

### Solution
```java
class Solution {
    public int maxCoins(int[] nums) {
        int n = nums.length;
        int[] vals = new int[n + 2];
        vals[0] = 1;
        vals[n + 1] = 1;
        for (int i = 0; i < n; i++) {
            vals[i + 1] = nums[i];
        }

        int[][] dp = new int[n + 2][n + 2];

        for (int len = 1; len <= n; len++) {
            for (int left = 1; left <= n - len + 1; left++) {
                int right = left + len - 1;
                for (int k = left; k <= right; k++) {
                    int coins = vals[left - 1] * vals[k] * vals[right + 1]
                              + dp[left][k - 1]
                              + dp[k + 1][right];
                    dp[left][right] = Math.max(dp[left][right], coins);
                }
            }
        }

        return dp[1][n];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] nums = {3, 1, 5, 8};
        System.out.println(s.maxCoins(nums)); // Expected: 167
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Bursting balloon `i` earns `nums[i-1] × nums[i] × nums[i+1]` coins, using its **current** neighbours. The task is to maximize the total.

**Why "which balloon goes first" fails:** after a balloon bursts, its neighbours become adjacent. The left and right parts then **depend on each other**, so they cannot be solved separately.

**Key insight (choose the LAST balloon):** in a range `(left..right)`, suppose balloon `k` is burst **last**. When it bursts, every other balloon in the range is already gone, so its neighbours are the fixed **boundary values** `vals[left-1]` and `vals[right+1]`. Before that, the ranges `[left..k-1]` and `[k+1..right]` were burst **independently**, because `k` separated them the whole time.

```text
dp[l][r] = max over k in [l, r] of
           vals[l-1] * vals[k] * vals[r+1] + dp[l][k-1] + dp[k+1][r]
```

**Padding:** add a `1` at each end of the array, so the boundaries always exist and the edge balloons need no special handling.

**Pattern:** Interval DP (choose the last split point). Matrix-chain multiplication uses the same idea.

#### 2. Algorithm Walkthrough
1. Build `vals = [1, nums..., 1]`.
2. For `len = 1..n` (from shorter intervals to longer ones), for each `left` with `right = left + len - 1`:
   - For each `k` in `[left, right]`, compute the coins with the formula and keep the maximum in `dp[left][right]`.
3. Return `dp[1][n]`.

The intervals are processed **by length** so that every smaller subinterval is already computed when it is needed.

**Dry run:** `nums = [3, 1, 5, 8]`, so `vals = [1, 3, 1, 5, 8, 1]`
- The best plan for the whole range `[1..4]` bursts 8 (k = 4) **last**: `1 × 8 × 1 = 8`, plus `dp[1][3]`.
- In `dp[1][3]` (`[3, 1, 5]`, with neighbours 1 and 8), 3 is burst last: `1 × 3 × 8 = 24`, plus `dp[2][3]`.
- In `dp[2][3]` (`[1, 5]`, with neighbours 3 and 8), 5 is burst last: `3 × 5 × 8 = 120`, plus `dp[2][2]`, which is `3 × 1 × 5 = 15`.
- Total: 15 + 120 + 24 + 8 = **167**. The actual burst order is 1, 5, 3, 8.

#### 3. Complexity Analysis
- **Time Complexity:** O(n³). There are O(n²) intervals, and each one tries O(n) choices for `k`.
- **Space Complexity:** O(n²) for the `dp` table.

<a id="problem-121"></a>

## 121. Regular Expression Matching

**LeetCode:** [10. Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/)

[Back to Index](#index)

### Problem Description
Given an input string `s` and a pattern `p`, implement regular expression matching with support for `'.'` (which matches any single character) and `'*'` (which matches zero or more of the preceding element). The matching must cover the entire input string.

#### Example 1:
```text
Input: s = "aa", p = "a"
Output: false
```

#### Example 2:
```text
Input: s = "aa", p = "a*"
Output: true
```

#### Constraints:
- `1 <= s.length <= 10^5`
- `s` consists of printable ASCII characters.

### Solution
```java
class Solution {
    public boolean isMatch(String s, String p) {
        int m = s.length();
        int n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;

        for (int j = 1; j <= n; j++) {
            if (p.charAt(j - 1) == '*' && j >= 2) {
                dp[0][j] = dp[0][j - 2];
            }
        }

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                char pc = p.charAt(j - 1);
                if (pc == '*') {
                    dp[i][j] = dp[i][j - 2];
                    char prevChar = p.charAt(j - 2);
                    if (prevChar == '.' || prevChar == s.charAt(i - 1)) {
                        dp[i][j] = dp[i][j] || dp[i - 1][j];
                    }
                } else if (pc == '.' || pc == s.charAt(i - 1)) {
                    dp[i][j] = dp[i - 1][j - 1];
                }
            }
        }

        return dp[m][n];
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.isMatch("aa", "a"));    // Expected: false
        System.out.println(s.isMatch("aa", "a*"));   // Expected: true
        System.out.println(s.isMatch("ab", ".*"));   // Expected: true
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The pattern `p` must match the **whole** string `s`. In the pattern, `.` matches any single character, and `x*` matches **zero or more** copies of `x`.

**Key insight (2D DP):** let `dp[i][j]` mean "`s[0..i)` matches `p[0..j)`".
- **`p[j-1]` is a normal character or `.`:** it must match `s[i-1]`, and the rest must also match, so `dp[i][j] = dp[i-1][j-1]`.
- **`p[j-1] == '*'`** (together with the character before it, `x = p[j-2]`), there are two options:
  - **Zero copies of `x`:** ignore `x*` completely, so use `dp[i][j-2]`.
  - **One or more copies:** if `x` matches `s[i-1]`, then `x*` uses up that character and **stays available** for more, so use `dp[i-1][j]`.

**Base row (empty `s`):** an empty string matches patterns like `a*`, `a*b*` and so on, where every `x*` is used zero times. So `dp[0][j] = dp[0][j-2]` when `p[j-1] == '*'`.

**Pattern:** 2D DP for string matching.

#### 2. Algorithm Walkthrough
1. `dp[0][0] = true`. Fill row 0 using the `*` rule.
2. For each `(i, j)`:
   - If `pc == '*'`: `dp[i][j] = dp[i][j-2]`. Also, if `p[j-2]` is `.` or equals `s[i-1]`, `dp[i][j] |= dp[i-1][j]`.
   - Otherwise, if `pc == '.'` or `pc == s[i-1]`: `dp[i][j] = dp[i-1][j-1]`.
   - Otherwise, it stays `false`.
3. Return `dp[m][n]`.

**Dry run:** `s = "aa"`, `p = "a*"`

|   | "" | a | * |
|---|----|---|---|
| "" | T | F | T (zero copies of `a`) |
| a | F | T | T (`dp[0][2]`: one copy) |
| a | F | F | **T** (`dp[1][2]`: another copy) |

Result: **true**. Other examples:
- `s = "aa"`, `p = "a"` gives **false**, because one `a` is left unmatched.
- `s = "ab"`, `p = ".*"` gives true.
- `s = "aab"`, `p = "c*a*b"` gives true (zero `c`s, two `a`s, then `b`).

#### 3. Complexity Analysis
- **Time Complexity:** O(m × n). Each cell takes O(1) work.
- **Space Complexity:** O(m × n). It can be reduced to O(n) with rolling rows.

<a id="cat-greedy"></a>

# Greedy

<a id="problem-122"></a>

## 122. Maximum Subarray

**LeetCode:** [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)

[Back to Index](#index)

### Problem Description
Given an integer array `nums`, find the subarray with the largest sum, and return *its sum*.

#### Example 1:
```text
Input: nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
Output: 6
Explanation: the subarray [4, -1, 2, 1] has the largest sum.
```

#### Example 2:
```text
Input: nums = [5, 4, -1, 7, 8]
Output: 23
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
class Solution {
    public int maxSubArray(int[] nums) {
        int maxSum = nums[0];
        int curSum = 0;

        for (int n : nums) {
            curSum = Math.max(curSum, 0) + n;
            maxSum = Math.max(maxSum, curSum);
        }

        return maxSum;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] nums = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
        System.out.println(s.maxSubArray(nums)); // Expected: 6
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to find the contiguous subarray with the largest sum.

**Brute force:** try every `(i, j)` pair, which is O(n²).

**Key insight (Kadane's algorithm):** look at the best subarray **ending at index i**. It either extends the best subarray ending at `i-1`, or starts fresh at `i`. **A negative running sum only makes every later total smaller**, so it should be dropped:

```text
cur[i] = max(cur[i-1], 0) + nums[i]
```

The answer is the largest `cur` value seen.

`maxSum` starts at `nums[0]`, not 0. That way, an array of all negative numbers correctly returns its largest element instead of 0.

**Pattern:** Kadane's algorithm (1D DP / greedy).

#### 2. Algorithm Walkthrough
1. Set `maxSum = nums[0]` and `curSum = 0`.
2. For each `n`: `curSum = max(curSum, 0) + n`, then `maxSum = max(maxSum, curSum)`.
3. Return `maxSum`.

**Dry run:** `nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`

| n | curSum | maxSum |
|---|--------|--------|
| -2 | -2 | -2 |
| 1 | 0 + 1 = 1 | 1 |
| -3 | -2 | 1 |
| 4 | 0 + 4 = 4 (start fresh) | 4 |
| -1 | 3 | 4 |
| 2 | 5 | 5 |
| 1 | 6 | **6** |
| -5 | 1 | 6 |
| 4 | 5 | 6 |

Result: **6** (`[4, -1, 2, 1]`)

**Alternative:** divide and conquer, which is O(n log n).

#### 3. Complexity Analysis
- **Time Complexity:** O(n).
- **Space Complexity:** O(1).

<a id="problem-123"></a>

## 123. Jump Game

**LeetCode:** [55. Jump Game](https://leetcode.com/problems/jump-game/)

[Back to Index](#index)

### Problem Description
Given an integer array `nums` where each element represents your maximum jumping length from that position, return `true` if you can reach the last index starting from index `0`, or `false` otherwise.

#### Example 1:
```text
Input: nums = [2, 3, 1, 1, 4]
Output: true
```

#### Example 2:
```text
Input: nums = [3, 2, 1, 0, 4]
Output: false
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
class Solution {
    public boolean canJump(int[] nums) {
        int goal = nums.length - 1;

        for (int i = nums.length - 2; i >= 0; i--) {
            if (i + nums[i] >= goal) {
                goal = i;
            }
        }

        return goal == 0;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.canJump(new int[]{2, 3, 1, 1, 4})); // Expected: true
        System.out.println(s.canJump(new int[]{3, 2, 1, 0, 4})); // Expected: false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
`nums[i]` is the **maximum** jump length from index `i`. The question is whether the last index can be reached.

**Key insight (greedy, moving the goal backwards):** keep a `goal`, the leftmost index **known to reach the end**. It starts at the last index. Scan from right to left. If index `i` can jump to or past the goal (`i + nums[i] ≥ goal`), then reaching `i` is enough to finish, so move `goal` to `i`. If the goal reaches index 0, the start can reach the end.

**Why this is correct:** reaching `goal` is enough to finish. Any index that can reach the goal is therefore also good enough. Moving the goal to the **closest** such index is safe, because a jump can land on any index within its range.

**Alternative (forward greedy):** track `maxReach`. If `i > maxReach` at any point, return `false`.

**Pattern:** Greedy.

#### 2. Algorithm Walkthrough
1. Set `goal = n - 1`.
2. For `i = n-2` down to 0: if `i + nums[i] ≥ goal`, set `goal = i`.
3. Return `goal == 0`.

**Dry run 1:** `nums = [2, 3, 1, 1, 4]`

| i | i + nums[i] | ≥ goal? | goal |
|---|-------------|---------|------|
| start | | | 4 |
| 3 | 4 | ✔ | 3 |
| 2 | 3 | ✔ | 2 |
| 1 | 4 | ✔ | 1 |
| 0 | 2 | ✔ | 0 |

Result: **true**

**Dry run 2:** `nums = [3, 2, 1, 0, 4]`
- `goal = 4`. The values of `i + nums[i]` for i = 3, 2, 1, 0 are 3, 3, 3, 3. None of them reaches 4, so the goal stays at 4. Every path gets stuck at the 0.
- Result: **false**

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There is one backward pass.
- **Space Complexity:** O(1).

<a id="problem-124"></a>

## 124. Jump Game II

**LeetCode:** [45. Jump Game II](https://leetcode.com/problems/jump-game-ii/)

[Back to Index](#index)

### Problem Description
Given a 0-indexed array of integers `nums` of length `n`, return the minimum number of jumps to reach index `n - 1`. You can assume that you can always reach the last index.

#### Example 1:
```text
Input: nums = [2, 3, 1, 1, 4]
Output: 2
```

#### Example 2:
```text
Input: nums = [2, 3, 0, 1, 4]
Output: 2
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
class Solution {
    public int jump(int[] nums) {
        int jumps = 0;
        int curEnd = 0;
        int farthest = 0;

        for (int i = 0; i < nums.length - 1; i++) {
            farthest = Math.max(farthest, i + nums[i]);
            if (i == curEnd) {
                jumps++;
                curEnd = farthest;
            }
        }

        return jumps;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.jump(new int[]{2, 3, 1, 1, 4})); // Expected: 2
        System.out.println(s.jump(new int[]{2, 3, 0, 1, 4})); // Expected: 2
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Reaching the last index is guaranteed. The task is to find the **fewest jumps** needed.

**Key insight (implicit BFS by levels):** group the indices into **levels**. Level `k` holds every index reachable with exactly `k` jumps but not fewer. These levels are **contiguous ranges**:
- `curEnd` is the right end of the current level.
- `farthest` is the furthest index reachable from **any** index in the current level. It becomes the right end of the next level.

When the scan reaches `curEnd`, the current level is finished, so one more jump is needed. The next level then ends at `farthest`.

The loop stops at `n - 2`. Once the last index is inside the current level, no more jumps are needed, and stopping early avoids counting an extra jump.

**Pattern:** Greedy / BFS over index ranges.

#### 2. Algorithm Walkthrough
1. Set `jumps = 0`, `curEnd = 0` and `farthest = 0`.
2. For `i = 0..n-2`:
   - `farthest = max(farthest, i + nums[i])`.
   - If `i == curEnd`, do `jumps++` and `curEnd = farthest`.
3. Return `jumps`.

**Dry run:** `nums = [2, 3, 1, 1, 4]`

| i | farthest | i == curEnd? | jumps | curEnd |
|---|----------|--------------|-------|--------|
| 0 | 2 | ✔ | 1 | 2 |
| 1 | 4 | | 1 | 2 |
| 2 | 4 | ✔ | 2 | 4 |
| 3 | 4 | | 2 | 4 |

Result: **2** (index 0 → index 1 → index 4)

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There is one pass.
- **Space Complexity:** O(1).

<a id="problem-125"></a>

## 125. Gas Station

**LeetCode:** [134. Gas Station](https://leetcode.com/problems/gas-station/)

[Back to Index](#index)

### Problem Description
There are `n` gas stations along a circular route where station `i` has `gas[i]` fuel and costs `cost[i]` to travel to station `i + 1`. Return the starting station index to complete the full circuit clockwise once, or `-1` if impossible.

#### Example 1:
```text
Input: gas = gas, cost = cost
Output: 3
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int canCompleteCircuit(int[] gas, int[] cost) {
        int totalGas = 0;
        int totalCost = 0;
        for (int i = 0; i < gas.length; i++) {
            totalGas += gas[i];
            totalCost += cost[i];
        }

        if (totalGas < totalCost) {
            return -1;
        }

        int startIndex = 0;
        int currentTank = 0;
        for (int i = 0; i < gas.length; i++) {
            currentTank += gas[i] - cost[i];
            if (currentTank < 0) {
                startIndex = i + 1;
                currentTank = 0;
            }
        }

        return startIndex;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] gas = {1, 2, 3, 4, 5};
        int[] cost = {3, 4, 5, 1, 2};
        System.out.println(s.canCompleteCircuit(gas, cost)); // Expected: 3
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Stations are in a circle. At each station, you collect `gas[i]` and then spend `cost[i]` to drive to the next one. The task is to find the starting station that lets you complete the whole circle, or return -1. The answer is guaranteed to be unique if it exists.

**Two key facts:**
1. **Feasibility:** if `sum(gas) < sum(cost)`, no starting point can work. If `sum(gas) ≥ sum(cost)`, some starting point does work.
2. **Skipping ahead:** suppose you start at `s` and the tank first goes negative at station `i`. Then **no station between `s` and `i` can be the start either**. Each of those stations was reached with a tank of **≥ 0**, so starting there with an empty tank would only be worse. The next possible start is `i + 1`.

So one pass is enough. Whenever the running tank goes negative, reset it and move the start to the next station.

**Pattern:** Greedy (a single pass with resets).

#### 2. Algorithm Walkthrough
1. If `totalGas < totalCost`, return -1.
2. Set `startIndex = 0` and `currentTank = 0`.
3. For each `i`: `currentTank += gas[i] - cost[i]`. If it drops below 0, set `startIndex = i + 1` and `currentTank = 0`.
4. Return `startIndex`.

**Dry run:** `gas = [1, 2, 3, 4, 5]`, `cost = [3, 4, 5, 1, 2]`
- The totals are 15 and 15, so a solution exists.

| i | gas - cost | tank | startIndex |
|---|------------|------|------------|
| 0 | -2 | < 0, so reset to 0 | 1 |
| 1 | -2 | reset | 2 |
| 2 | -2 | reset | 3 |
| 3 | +3 | 3 | 3 |
| 4 | +3 | 6 | 3 |

Result: **3**. The trip from station 3 visits 3, 4, 0, 1, 2 with the tank at 3, 6, 4, 2 and 0. It never goes negative.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There are two linear passes, which could be combined into one.
- **Space Complexity:** O(1).

<a id="problem-126"></a>

## 126. Hand of Straights

**LeetCode:** [846. Hand of Straights](https://leetcode.com/problems/hand-of-straights/)

[Back to Index](#index)

### Problem Description
Given an integer array `hand` and an integer `groupSize`, return `true` if the hand can be rearranged into groups of `groupSize` consecutive cards, or `false` otherwise.

#### Example 1:
```text
Input: hand = hand, groupSize = 3
Output: true
```

#### Example 2:
```text
Input: hand = [1, 2, 3, 4, 5], groupSize = 4
Output: false
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.TreeMap;

class Solution {
    public boolean isNStraightHand(int[] hand, int groupSize) {
        if (hand.length % groupSize != 0) {
            return false;
        }

        TreeMap<Integer, Integer> count = new TreeMap<>();
        for (int card : hand) {
            count.put(card, count.getOrDefault(card, 0) + 1);
        }

        for (int card : count.keySet()) {
            int freq = count.get(card);
            if (freq > 0) {
                for (int i = 0; i < groupSize; i++) {
                    int nextCard = card + i;
                    if (count.getOrDefault(nextCard, 0) < freq) {
                        return false;
                    }
                    count.put(nextCard, count.get(nextCard) - freq);
                }
            }
        }

        return true;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[] hand = {1, 2, 3, 6, 2, 3, 4, 7, 8};
        System.out.println(s.isNStraightHand(hand, 3)); // Expected: true
        System.out.println(s.isNStraightHand(new int[]{1, 2, 3, 4, 5}, 4)); // Expected: false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The question is whether the cards can be split into groups of `groupSize` **consecutive** values.

**Key insight (greedy from the smallest card):** the **smallest** remaining card value **must start a group**, because no smaller card exists to come before it. If that value appears `freq` times, then exactly `freq` groups start there. Each of the next values `card+1 … card+groupSize-1` must therefore appear **at least `freq` times**. Take them all at once, then move on to the next smallest value that still has cards left.

A `TreeMap` keeps the values **sorted**, with their counts.

**Quick check:** if `hand.length % groupSize != 0`, return `false` right away.

**Pattern:** Greedy + an ordered map of counts.

#### 2. Algorithm Walkthrough
1. Check divisibility.
2. Count each card value in the `TreeMap`.
3. For each `card` in increasing order with `freq = count[card] > 0`:
   - For `i = 0..groupSize-1`: if `count[card + i] < freq`, return `false`. Otherwise subtract `freq` from it.
4. Return `true`.

Changing values with `put` on keys that already exist does not change the map's structure, so it is safe while iterating over `keySet()`.

**Dry run:** `hand = [1, 2, 3, 6, 2, 3, 4, 7, 8]`, `groupSize = 3`
- The counts are `{1:1, 2:2, 3:2, 4:1, 6:1, 7:1, 8:1}`.

| card | freq | Group(s) taken | Counts after |
|------|------|----------------|--------------|
| 1 | 1 | [1, 2, 3] | {2:1, 3:1, 4:1, 6:1, 7:1, 8:1} |
| 2 | 1 | [2, 3, 4] | {6:1, 7:1, 8:1} |
| 3, 4 | 0 | skip | |
| 6 | 1 | [6, 7, 8] | all 0 |

Result: **true**. `[1, 2, 3, 4, 5]` with `groupSize = 4` gives false, because 5 % 4 ≠ 0.

#### 3. Complexity Analysis
- **Time Complexity:** O(n log n). Building the TreeMap is O(n log n). Each distinct value starts at most one batch of groups, and that batch does `groupSize` lookups at O(log n) each. Since each lookup removes at least one card, the total is O(n log n).
- **Space Complexity:** O(n) for the map.

<a id="problem-127"></a>

## 127. Merge Triplets to Form Target Triplet

**LeetCode:** [1899. Merge Triplets to Form Target Triplet](https://leetcode.com/problems/merge-triplets-to-form-target-triplet/)

[Back to Index](#index)

### Problem Description
Given a 2D integer array `triplets` and an integer array `target = [x, y, z]`, return `true` if you can obtain `target` by repeatedly taking component-wise maximums of selected triplets, or `false` otherwise.

#### Example 1:
```text
Input: triplets = triplets, target = target
Output: true
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public boolean mergeTriplets(int[][] triplets, int[] target) {
        boolean match0 = false;
        boolean match1 = false;
        boolean match2 = false;

        for (int[] t : triplets) {
            if (t[0] <= target[0] && t[1] <= target[1] && t[2] <= target[2]) {
                if (t[0] == target[0]) match0 = true;
                if (t[1] == target[1]) match1 = true;
                if (t[2] == target[2]) match2 = true;
            }
        }

        return match0 && match1 && match2;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] triplets = {{2, 5, 3}, {1, 8, 4}, {1, 7, 5}};
        int[] target = {2, 7, 5};
        System.out.println(s.mergeTriplets(triplets, target)); // Expected: true
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Merging two triplets takes the **maximum in each position**. The question is whether some sequence of merges produces exactly `target`.

**Key insight:** a maximum can never go down. So any triplet with **some value greater than the target** in that position would ruin the result. Such a triplet can **never be used**, so ignore it.

All the remaining "safe" triplets can be merged together without any value going past the target. Merging them all gives the largest result possible. That result equals `target` exactly when, for **each position**, at least one safe triplet has **exactly** the target value there.

**Pattern:** Greedy filtering (a feasibility check).

#### 2. Algorithm Walkthrough
1. Set `match0 = match1 = match2 = false`.
2. For each triplet `t`:
   - Skip it if any `t[k] > target[k]`.
   - Otherwise, for each position `k` with `t[k] == target[k]`, set `match_k = true`.
3. Return `match0 && match1 && match2`.

**Dry run:** `triplets = [[2, 5, 3], [1, 8, 4], [1, 7, 5]]`, `target = [2, 7, 5]`

| Triplet | Safe? | Matches |
|---------|-------|---------|
| [2, 5, 3] | ✔ | position 0 (2) |
| [1, 8, 4] | ✘ (8 > 7) | skipped |
| [1, 7, 5] | ✔ | positions 1 (7) and 2 (5) |

Result: all three positions match, so the result is **true**. Merging `[2, 5, 3]` and `[1, 7, 5]` gives `[2, 7, 5]`.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There is one pass with constant work per triplet.
- **Space Complexity:** O(1). Only three flags are used.

<a id="problem-128"></a>

## 128. Partition Labels

**LeetCode:** [763. Partition Labels](https://leetcode.com/problems/partition-labels/)

[Back to Index](#index)

### Problem Description
Given a string `s`, partition it into as many parts as possible so that each letter appears in at most one part, and return a list of integers representing the size of these parts.

#### Example 1:
```text
Input: s = str
Output: [9, 7, 8]
```

#### Constraints:
- `1 <= s.length <= 10^5`
- `s` consists of printable ASCII characters.

### Solution
```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<Integer> partitionLabels(String s) {
        int[] lastIndex = new int[26];
        for (int i = 0; i < s.length(); i++) {
            lastIndex[s.charAt(i) - 'a'] = i;
        }

        List<Integer> result = new ArrayList<>();
        int start = 0;
        int end = 0;

        for (int i = 0; i < s.length(); i++) {
            end = Math.max(end, lastIndex[s.charAt(i) - 'a']);
            if (i == end) {
                result.add(end - start + 1);
                start = i + 1;
            }
        }

        return result;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        String str = "ababcbacadefegdehijhklij";
        System.out.println(s.partitionLabels(str)); // Expected: [9, 7, 8]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The string must be cut into as **many pieces as possible** so that **each letter appears in only one piece**. The answer is the list of piece sizes.

**Key insight:** if a piece contains letter `c`, it must extend at least to the **last occurrence of `c`**. So:
1. First, record `lastIndex[c]` for every letter.
2. Then scan from left to right, keeping `end` = the furthest last occurrence of any letter in the current piece.
3. When `i == end`, every letter seen so far has finished inside this piece, so cut here. Cutting at the **earliest** possible point gives the most pieces.

**Pattern:** Greedy interval merging (each letter defines an interval from its first to its last occurrence).

#### 2. Algorithm Walkthrough
1. Fill `lastIndex[26]` in one pass.
2. Set `start = 0` and `end = 0`.
3. For each `i`:
   - `end = max(end, lastIndex[s[i]])`.
   - If `i == end`, add `end - start + 1` to the result and set `start = i + 1`.
4. Return the list.

**Dry run:** `s = "ababcbacadefegdehijhklij"`

| Range | Letters | Why the cut is here |
|-------|---------|---------------------|
| 0–8 | a, b, c | the last `a` is at index 8. b (5) and c (7) end before it |
| 9–15 | d, e, f, g | the last `e` is at 15 and the last `d` is at 14 |
| 16–23 | h, i, j, k, l | the last `j` is at 23 |

Result: `[9, 7, 8]`

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There are two linear passes.
- **Space Complexity:** O(1). `lastIndex` has a fixed size of 26, apart from the output list.

<a id="problem-129"></a>

## 129. Valid Parenthesis String

**LeetCode:** [678. Valid Parenthesis String](https://leetcode.com/problems/valid-parenthesis-string/)

[Back to Index](#index)

### Problem Description
Given a string `s` containing only `'('`, `')'`, and `'*'`, return `true` if `s` is valid. `'*'` can be treated as a single `'('`, a single `')'`, or an empty string `""`.

#### Example 1:
```text
Input: s = "()"
Output: true
```

#### Example 2:
```text
Input: s = "(*)"
Output: true
```

#### Constraints:
- `1 <= s.length <= 10^5`
- `s` consists of printable ASCII characters.

### Solution
```java
class Solution {
    public boolean checkValidString(String s) {
        int cmin = 0;
        int cmax = 0;

        for (char c : s.toCharArray()) {
            if (c == '(') {
                cmin++;
                cmax++;
            } else if (c == ')') {
                cmin--;
                cmax--;
            } else { // '*' can be '(', ')', or ''
                cmin--;
                cmax++;
            }

            if (cmax < 0) {
                return false;
            }
            cmin = Math.max(cmin, 0);
        }

        return cmin == 0;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.checkValidString("()"));   // Expected: true
        System.out.println(s.checkValidString("(*)"));  // Expected: true
        System.out.println(s.checkValidString("(*))")); // Expected: true
        System.out.println(s.checkValidString(")("));   // Expected: false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The string contains `'('`, `')'` and `'*'`, where each `'*'` can act as `'('`, `')'` or an empty string. The question is whether some choice for the `*`s makes the string balanced.

**Brute force:** try all 3^k choices for the `*`s, or use DP over `(index, open count)` in O(n²).

**Key insight (track a range of open counts):** instead of a single number of unmatched `'('`, keep the **range** of numbers that are still possible:
- `cmax`: the most unmatched `'('`, as if every `*` were `'('`.
- `cmin`: the fewest unmatched `'('`, as if every `*` were `')'`, but never below 0.

Update the range for each character:
- `'('` raises both ends.
- `')'` lowers both ends.
- `'*'` lowers `cmin` and raises `cmax`. The range widens.

Two rules apply:
- If `cmax < 0`, there are too many `')'` even with every `*` used as `'('`, so the string is **invalid**.
- Keep `cmin ≥ 0`. A negative open count is impossible, so the lowest possible value is 0.

At the end, the string is valid if 0 is inside the range, which means `cmin == 0`.

**Pattern:** Greedy range tracking.

#### 2. Algorithm Walkthrough
1. Set `cmin = cmax = 0`.
2. For each character, update both bounds. If `cmax < 0`, return `false`. Then set `cmin = max(cmin, 0)`.
3. Return `cmin == 0`.

**Dry run:** `s = "(*))"`

| Character | cmin | cmax |
|-----------|------|------|
| ( | 1 | 1 |
| * | 0 | 2 |
| ) | 0 (from -1) | 1 |
| ) | 0 (from -1) | 0 |

Result: `cmin == 0`, so the string is **true**. The `*` acts as `'('`.

Other cases:
- `")("`: `cmax` becomes -1 at the first character, so the result is **false**.
- `"((*"`: it ends with `cmin = 1`, so the result is **false**, because at least one `'('` stays unmatched.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). There is one pass.
- **Space Complexity:** O(1).

<a id="cat-intervals"></a>

# Intervals

<a id="problem-130"></a>

## 130. Insert Interval

**LeetCode:** [57. Insert Interval](https://leetcode.com/problems/insert-interval/)

[Back to Index](#index)

### Problem Description
Given an array of non-overlapping intervals `intervals` sorted by start time, insert `newInterval` into `intervals` such that the result remains sorted and non-overlapping (merging overlapping intervals as needed).

#### Example 1:
```text
Input: intervals = [[1, 3], [6, 9]], newInterval = [2, 5]
Output: [[1, 5], [6, 9]]
```

#### Example 2:
```text
Input: intervals = [[1, 2], [3, 5], [6, 7], [8, 10], [12, 16]], newInterval = [4, 8]
Output: [[1, 2], [3, 10], [12, 16]]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    public int[][] insert(int[][] intervals, int[] newInterval) {
        List<int[]> result = new ArrayList<>();
        int i = 0;
        int n = intervals.length;

        // Add all intervals that come before newInterval
        while (i < n && intervals[i][1] < newInterval[0]) {
            result.add(intervals[i]);
            i++;
        }

        // Merge all overlapping intervals with newInterval
        while (i < n && intervals[i][0] <= newInterval[1]) {
            newInterval[0] = Math.min(newInterval[0], intervals[i][0]);
            newInterval[1] = Math.max(newInterval[1], intervals[i][1]);
            i++;
        }
        result.add(newInterval);

        // Add all intervals that come after newInterval
        while (i < n) {
            result.add(intervals[i]);
            i++;
        }

        return result.toArray(new int[result.size()][]);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] intervals = {{1, 3}, {6, 9}};
        int[] newInterval = {2, 5};
        System.out.println(Arrays.deepToString(s.insert(intervals, newInterval))); // Expected: [[1, 5], [6, 9]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
`intervals` is already **sorted and non-overlapping**. The task is to insert `newInterval` and merge where needed, so the result stays sorted and non-overlapping.

**Key insight:** compared with `newInterval`, every existing interval falls into one of **three consecutive groups**:
1. **Entirely before it:** `end < newStart`. Copy these unchanged.
2. **Overlapping it:** `start ≤ newEnd`. Merge each one into `newInterval` by taking the min of the starts and the max of the ends.
3. **Entirely after it:** copy these unchanged.

The input is sorted, so these groups appear in that order, and one pass with one pointer is enough.

**Pattern:** Interval merging in a linear scan.

#### 2. Algorithm Walkthrough
1. While `intervals[i][1] < newInterval[0]`: add `intervals[i]` to the result and do `i++`.
2. While `intervals[i][0] ≤ newInterval[1]`: widen `newInterval` to include `intervals[i]`, then `i++`.
3. Add the merged `newInterval`.
4. Add every remaining interval.

**Dry run:** `intervals = [[1, 2], [3, 5], [6, 7], [8, 10], [12, 16]]`, `newInterval = [4, 8]`

| Phase | Interval | Action | newInterval |
|-------|----------|--------|-------------|
| before | [1, 2] | 2 < 4, so copy it | [4, 8] |
| overlap | [3, 5] | merge | [3, 8] |
| overlap | [6, 7] | merge | [3, 8] |
| overlap | [8, 10] | 8 ≤ 8, so merge | [3, 10] |
| stop | [12, 16] | 12 > 10 | add [3, 10] |
| after | [12, 16] | copy it | |

Result: `[[1, 2], [3, 10], [12, 16]]`. The simpler example `[[1, 3], [6, 9]]` with `[2, 5]` gives `[[1, 5], [6, 9]]`.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each interval is visited once.
- **Space Complexity:** O(n) for the result list. The extra working space is O(1).

<a id="problem-131"></a>

## 131. Merge Intervals

**LeetCode:** [56. Merge Intervals](https://leetcode.com/problems/merge-intervals/)

[Back to Index](#index)

### Problem Description
Given an array of `intervals` where `intervals[i] = [start_i, end_i]`, merge all overlapping intervals, and return an array of non-overlapping intervals that cover all intervals in the input.

#### Example 1:
```text
Input: intervals = [[1, 3], [2, 6], [8, 10], [15, 18]]
Output: [[1, 6], [8, 10], [15, 18]]
```

#### Example 2:
```text
Input: intervals = [[1, 4], [4, 5]]
Output: [[1, 5]]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    public int[][] merge(int[][] intervals) {
        if (intervals.length <= 1) {
            return intervals;
        }

        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

        List<int[]> merged = new ArrayList<>();
        int[] current = intervals[0];
        merged.add(current);

        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] <= current[1]) {
                current[1] = Math.max(current[1], intervals[i][1]);
            } else {
                current = intervals[i];
                merged.add(current);
            }
        }

        return merged.toArray(new int[merged.size()][]);
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] intervals = {{1, 3}, {2, 6}, {8, 10}, {15, 18}};
        System.out.println(Arrays.deepToString(s.merge(intervals))); // Expected: [[1, 6], [8, 10], [15, 18]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to merge all the overlapping intervals.

**Key insight:** after **sorting by start time**, any intervals that overlap sit **next to each other** in the order. Scan from left to right, keeping the interval currently being merged:
- If the next interval starts **at or before** the current end, it overlaps. Extend the current end to `max(currentEnd, nextEnd)`. Using `max` matters, because the next interval might lie entirely inside the current one.
- Otherwise, there is a gap. The current interval is final, and the next one becomes the new current interval.

**Implementation detail:** `current` is a reference to the array that is already stored in `merged`. Changing `current[1]` therefore updates the result directly.

**Pattern:** Sort + a linear merge.

#### 2. Algorithm Walkthrough
1. If there are 0 or 1 intervals, return them unchanged.
2. Sort by `start`.
3. Set `current = intervals[0]` and add it to `merged`.
4. For each later interval: if `start ≤ current[1]`, extend `current[1]`. Otherwise, set `current` to this interval and add it.
5. Convert `merged` to an array and return it.

**Dry run:** `[[1, 3], [2, 6], [8, 10], [15, 18]]` (already sorted)

| Interval | Overlaps current? | merged |
|----------|-------------------|--------|
| [1, 3] | start | [[1, 3]] |
| [2, 6] | 2 ≤ 3 ✔ | [[1, 6]] |
| [8, 10] | 8 > 6 | [[1, 6], [8, 10]] |
| [15, 18] | 15 > 10 | [[1, 6], [8, 10], [15, 18]] |

Result: `[[1, 6], [8, 10], [15, 18]]`. Touching intervals such as `[1, 4]` and `[4, 5]` merge into `[1, 5]`, because the check uses `≤`.

#### 3. Complexity Analysis
- **Time Complexity:** O(n log n) because of the sort. The merge pass is O(n).
- **Space Complexity:** O(n) for the output, plus O(log n) for the sort.

<a id="problem-132"></a>

## 132. Non-overlapping Intervals

**LeetCode:** [435. Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/)

[Back to Index](#index)

### Problem Description
Given an array of intervals `intervals` where `intervals[i] = [start_i, end_i]`, return the minimum number of intervals to remove to make the remainder non-overlapping.

#### Example 1:
```text
Input: intervals = intervals
Output: 1
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Arrays;

class Solution {
    public int eraseOverlapIntervals(int[][] intervals) {
        if (intervals.length == 0) {
            return 0;
        }

        Arrays.sort(intervals, (a, b) -> Integer.compare(a[1], b[1]));

        int removed = 0;
        int prevEnd = intervals[0][1];

        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] < prevEnd) {
                removed++;
            } else {
                prevEnd = intervals[i][1];
            }
        }

        return removed;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] intervals = {{1, 2}, {2, 3}, {3, 4}, {1, 3}};
        System.out.println(s.eraseOverlapIntervals(intervals)); // Expected: 1
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to find the **fewest intervals to remove** so that the rest do not overlap. This is the same as **keeping as many** non-overlapping intervals as possible.

**Key insight (activity selection):** sort by **end time**, then greedily keep each interval that **starts at or after the end of the last kept interval**. Keeping the interval that **ends earliest** leaves the most room for the intervals after it. An exchange argument shows that this greedy choice is never worse than any other choice.

Whenever an interval overlaps the last kept one, remove it and count the removal. It ends at the same time or later, because of the sort order, so removing it is the better choice.

**Pattern:** Greedy interval scheduling (sorted by end time).

#### 2. Algorithm Walkthrough
1. Sort by `end`.
2. Set `prevEnd = intervals[0][1]` and `removed = 0`.
3. For each later interval: if `start < prevEnd`, it overlaps, so do `removed++`. Otherwise, keep it and set `prevEnd = end`.
4. Return `removed`.

**Dry run:** `[[1, 2], [2, 3], [3, 4], [1, 3]]` sorted by end becomes `[[1, 2], [2, 3], [1, 3], [3, 4]]`

| Interval | start < prevEnd? | Action | prevEnd | removed |
|----------|------------------|--------|---------|---------|
| [1, 2] | - | keep | 2 | 0 |
| [2, 3] | 2 < 2 ✘ | keep | 3 | 0 |
| [1, 3] | 1 < 3 ✔ | remove | 3 | 1 |
| [3, 4] | 3 < 3 ✘ | keep | 4 | 1 |

Result: **1**. Intervals that only touch, such as `[1, 2]` and `[2, 3]`, do **not** overlap.

#### 3. Complexity Analysis
- **Time Complexity:** O(n log n) for the sort, plus an O(n) scan.
- **Space Complexity:** O(log n) for the sort.

<a id="problem-133"></a>

## 133. Meeting Rooms

**LeetCode:** [252. Meeting Rooms](https://leetcode.com/problems/meeting-rooms/) (LeetCode Premium)

[Back to Index](#index)

### Problem Description
Given an array of meeting time intervals `intervals` where `intervals[i] = [start_i, end_i]`, determine if a person could attend all meetings without overlap.

#### Example 1:
```text
Input: intervals = intervals
Output: false
```

#### Example 2:
```text
Input: intervals = intervals2
Output: true
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Arrays;

class Solution {
    public boolean canAttendMeetings(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] < intervals[i - 1][1]) {
                return false;
            }
        }

        return true;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] intervals = {{0, 30}, {5, 10}, {15, 20}};
        System.out.println(s.canAttendMeetings(intervals)); // Expected: false

        int[][] intervals2 = {{7, 10}, {2, 4}};
        System.out.println(s.canAttendMeetings(intervals2)); // Expected: true
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The question is whether one person can attend every meeting, which means that **no two meetings overlap**.

**Brute force:** compare every pair of meetings, which is O(n²).

**Key insight:** after **sorting by start time**, any overlap must happen between **two meetings next to each other** in the sorted order. If meeting `i` starts before meeting `i-1` ends, they conflict. If every neighbouring pair is fine, no pair overlaps at all. Every later meeting starts even later, so it cannot overlap an earlier one either.

**Pattern:** Sort + checking neighbours.

#### 2. Algorithm Walkthrough
1. Sort by start time.
2. For `i = 1..n-1`: if `intervals[i][0] < intervals[i-1][1]`, return `false`.
3. Return `true`.

**Dry run:** `[[0, 30], [5, 10], [15, 20]]` (already sorted)
- Compare `[5, 10]` with `[0, 30]`: 5 < 30, so there is a conflict. Result: **false**

The second example, `[[7, 10], [2, 4]]`, sorts to `[[2, 4], [7, 10]]`. Since 7 ≥ 4, there is no conflict, so the result is **true**. A meeting that ends exactly when the next starts, like `[1, 5]` and `[5, 8]`, is allowed.

#### 3. Complexity Analysis
- **Time Complexity:** O(n log n) for the sort.
- **Space Complexity:** O(log n) for the sort.

<a id="problem-134"></a>

## 134. Meeting Rooms II

**LeetCode:** [253. Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/) (LeetCode Premium)

[Back to Index](#index)

### Problem Description
Given an array of meeting time intervals `intervals` where `intervals[i] = [start_i, end_i]`, return the minimum number of conference rooms required.

#### Example 1:
```text
Input: intervals = intervals
Output: 2
```

#### Example 2:
```text
Input: intervals = intervals2
Output: 1
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Arrays;
import java.util.PriorityQueue;

class Solution {
    public int minMeetingRooms(int[][] intervals) {
        if (intervals.length == 0) {
            return 0;
        }

        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();

        minHeap.add(intervals[0][1]);

        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] >= minHeap.peek()) {
                minHeap.poll();
            }
            minHeap.add(intervals[i][1]);
        }

        return minHeap.size();
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] intervals = {{0, 30}, {5, 10}, {15, 20}};
        System.out.println(s.minMeetingRooms(intervals)); // Expected: 2

        int[][] intervals2 = {{7, 10}, {2, 4}};
        System.out.println(s.minMeetingRooms(intervals2)); // Expected: 1
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to find the **minimum number of rooms** needed so that every meeting can take place. This equals the **largest number of meetings happening at the same time**.

**Key insight (a min-heap of end times):** handle meetings in order of **start time**. The heap holds the **end times of the rooms in use**, and its top is the room that **frees up first**.
- If the next meeting starts **at or after** the earliest end time, that room is free. Reuse it by polling the old end time and pushing the new one.
- Otherwise, every room is still busy, so open a new room by pushing the end time.

The heap only ever grows when all the rooms are busy, so its final size is the answer.

**Alternative (two sorted arrays):** sort the start times and end times separately, then sweep through both with two pointers, adding 1 at each start and subtracting 1 at each end. The largest count is the answer.

**Pattern:** Sort + a min-heap (or a sweep line).

#### 2. Algorithm Walkthrough
1. Sort by start time, then push `intervals[0][1]`.
2. For each later meeting: if `start ≥ heap.peek()`, `poll()`. Then always `add(end)`.
3. Return `heap.size()`.

**Dry run:** `[[0, 30], [5, 10], [15, 20]]`

| Meeting | heap.peek() | Reuse? | Heap after |
|---------|-------------|--------|------------|
| [0, 30] | - | - | {30} |
| [5, 10] | 30 | 5 < 30 ✘ (new room) | {10, 30} |
| [15, 20] | 10 | 15 ≥ 10 ✔ (reuse) | {20, 30} |

Result: **2**

#### 3. Complexity Analysis
- **Time Complexity:** O(n log n). Sorting costs O(n log n), plus n heap operations at O(log n) each.
- **Space Complexity:** O(n) for the heap.

<a id="problem-135"></a>

## 135. Minimum Interval to Include Each Query

**LeetCode:** [1851. Minimum Interval to Include Each Query](https://leetcode.com/problems/minimum-interval-to-include-each-query/)

[Back to Index](#index)

### Problem Description
Given a 2D integer array `intervals` where `intervals[i] = [left_i, right_i]` and an integer array `queries`, find the minimum size of an interval containing `queries[j]` for each query, or `-1` if none exists. The size of an interval is `right_i - left_i + 1`.

#### Example 1:
```text
Input: intervals = intervals, queries = queries
Output: [3, 3, 1, 4]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Arrays;
import java.util.PriorityQueue;

class Solution {
    public int[] minInterval(int[][] intervals, int[] queries) {
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

        int m = queries.length;
        int[][] sortedQueries = new int[m][2];
        for (int i = 0; i < m; i++) {
            sortedQueries[i][0] = queries[i];
            sortedQueries[i][1] = i;
        }
        Arrays.sort(sortedQueries, (a, b) -> Integer.compare(a[0], b[0]));

        // Min-heap storing int[]{intervalLength, intervalEnd} ordered by length
        PriorityQueue<int[]> minHeap = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));

        int[] result = new int[m];
        int i = 0;
        int n = intervals.length;

        for (int[] q : sortedQueries) {
            int qVal = q[0];
            int qIdx = q[1];

            while (i < n && intervals[i][0] <= qVal) {
                int len = intervals[i][1] - intervals[i][0] + 1;
                minHeap.offer(new int[]{len, intervals[i][1]});
                i++;
            }

            while (!minHeap.isEmpty() && minHeap.peek()[1] < qVal) {
                minHeap.poll();
            }

            result[qIdx] = minHeap.isEmpty() ? -1 : minHeap.peek()[0];
        }

        return result;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] intervals = {{1, 4}, {2, 4}, {3, 6}, {4, 4}};
        int[] queries = {2, 3, 4, 5};
        System.out.println(Arrays.toString(s.minInterval(intervals, queries))); // Expected: [3, 3, 1, 4]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
For each query `q`, the task is to find the **size of the smallest interval** `[l, r]` with `l ≤ q ≤ r`, where the size is `r - l + 1`. If no interval contains `q`, the answer is -1.

**Brute force:** check every interval for every query, which is O(n × q).

**Key insight (process the queries offline in sorted order):** sort the **intervals by start** and the **queries by value**, keeping each query's original index. Then sweep from left to right:
- **Add** every interval whose `start ≤ q` to a min-heap ordered by **size**. This happens once per interval. Later queries are larger, so they need these intervals too.
- **Remove expired intervals lazily:** pop from the top while `end < q`. Those intervals can never contain this query or any later one.
- The heap's top is then the **smallest interval that contains `q`**.

**Pattern:** Offline query processing + sweep line + a min-heap with lazy removal.

#### 2. Algorithm Walkthrough
1. Sort the intervals by start. Turn the queries into `(value, originalIndex)` pairs and sort them by value.
2. For each query, in sorted order:
   - While `intervals[i][0] ≤ q`: push `(length, end)` and do `i++`.
   - While the heap's top has `end < q`, pop it.
   - Set `result[origIdx]` to the top's length, or -1 if the heap is empty.
3. Return `result`.

**Dry run:** `intervals = [[1, 4], [2, 4], [3, 6], [4, 4]]`, `queries = [2, 3, 4, 5]`

| q | Pushed (len, end) | Popped (expired) | Top | Answer |
|---|-------------------|------------------|-----|--------|
| 2 | (4, 4), (3, 4) | - | (3, 4) | 3 |
| 3 | (4, 6) | - | (3, 4) | 3 |
| 4 | (1, 4) | - | (1, 4) | 1 |
| 5 | - | (1, 4), (3, 4), (4, 4) | (4, 6) | 4 |

Result: `[3, 3, 1, 4]`

#### 3. Complexity Analysis
- **Time Complexity:** O(n log n + q log q). Sorting both lists costs that much. Each interval is pushed and popped at most once, at O(log n) each.
- **Space Complexity:** O(n + q) for the heap, the sorted queries and the result.

<a id="cat-math-geometry"></a>

# Math & Geometry

<a id="problem-136"></a>

## 136. Rotate Image

**LeetCode:** [48. Rotate Image](https://leetcode.com/problems/rotate-image/)

[Back to Index](#index)

### Problem Description
Given an `n x n` 2D matrix representing an image, rotate the image by 90 degrees clockwise in-place.

#### Example 1:
```text
Input: matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
Output: [[7, 4, 1], [8, 5, 2], [9, 6, 3]]
```

#### Example 2:
```text
Input: matrix = [[5, 1, 9, 11], [2, 4, 8, 10], [13, 3, 6, 7], [15, 14, 12, 16]]
Output: [[15, 13, 2, 5], [14, 3, 4, 1], [12, 6, 8, 9], [16, 7, 10, 11]]
```

#### Constraints:
- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 200`

### Solution
```java
import java.util.Arrays;

class Solution {
    public void rotate(int[][] matrix) {
        int n = matrix.length;
        // Transpose matrix
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                int temp = matrix[i][j];
                matrix[i][j] = matrix[j][i];
                matrix[j][i] = temp;
            }
        }
        // Reverse each row
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n / 2; j++) {
                int temp = matrix[i][j];
                matrix[i][j] = matrix[i][n - 1 - j];
                matrix[i][n - 1 - j] = temp;
            }
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };
        s.rotate(matrix);
        System.out.println(Arrays.deepToString(matrix)); // [[7, 4, 1], [8, 5, 2], [9, 6, 3]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to rotate an `n × n` matrix **90° clockwise in place**.

**Key insight:** a clockwise rotation is the same as two simpler reflections done one after the other:
1. **Transpose** (reflect over the main diagonal): `(i, j) ↔ (j, i)`.
2. **Reverse each row** (reflect left to right): `(i, j) ↔ (i, n-1-j)`.

Together, they move `(i, j)` to `(j, n-1-i)`, which is exactly a 90° clockwise rotation. Both steps only swap pairs of cells, so no extra matrix is needed.

**Note:** the transpose loop starts at `j = i + 1`, so it covers only the upper triangle. Starting at `j = 0` would swap each pair **twice** and leave the matrix unchanged.

**Alternatives:**
- Rotate four cells at a time, working layer by layer.
- For a counter-clockwise rotation, transpose and then reverse each **column**.

**Pattern:** Matrix transformations in place.

#### 2. Algorithm Walkthrough
1. **Transpose:** for `i < j`, swap `matrix[i][j]` and `matrix[j][i]`.
2. **Reverse each row:** for `j < n/2`, swap `matrix[i][j]` and `matrix[i][n-1-j]`.

**Dry run:** `matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]`
```text
Original       Transpose      Reverse rows
1 2 3          1 4 7          7 4 1
4 5 6    →     2 5 8    →     8 5 2
7 8 9          3 6 9          9 6 3
```
Result: `[[7, 4, 1], [8, 5, 2], [9, 6, 3]]`

#### 3. Complexity Analysis
- **Time Complexity:** O(n²). Every cell is touched a constant number of times.
- **Space Complexity:** O(1). Everything is done in place.

<a id="problem-137"></a>

## 137. Spiral Matrix

**LeetCode:** [54. Spiral Matrix](https://leetcode.com/problems/spiral-matrix/)

[Back to Index](#index)

### Problem Description
Given an `m x n` matrix, return all elements of the matrix in spiral order.

#### Example 1:
```text
Input: matrix = matrix
Output: [1, 2, 3, 6, 9, 8, 7, 4, 5]
```

#### Constraints:
- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 200`

### Solution
```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<Integer> spiralOrder(int[][] matrix) {
        List<Integer> res = new ArrayList<>();
        if (matrix == null || matrix.length == 0) return res;

        int top = 0, bottom = matrix.length - 1;
        int left = 0, right = matrix[0].length - 1;

        while (top <= bottom && left <= right) {
            // Traverse from left to right along top row
            for (int col = left; col <= right; col++) {
                res.add(matrix[top][col]);
            }
            top++;

            // Traverse downwards along right column
            for (int row = top; row <= bottom; row++) {
                res.add(matrix[row][right]);
            }
            right--;

            // Traverse from right to left along bottom row
            if (top <= bottom) {
                for (int col = right; col >= left; col--) {
                    res.add(matrix[bottom][col]);
                }
                bottom--;
            }

            // Traverse upwards along left column
            if (left <= right) {
                for (int row = bottom; row >= top; row--) {
                    res.add(matrix[row][left]);
                }
                left++;
            }
        }

        return res;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };
        System.out.println(s.spiralOrder(matrix)); // [1, 2, 3, 6, 9, 8, 7, 4, 5]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to return the matrix's elements in **spiral order**: clockwise from the outside in.

**Key insight (shrinking boundaries):** keep four boundaries, `top`, `bottom`, `left` and `right`. Each loop goes once around the current outer ring:
1. Go **right** along `top`, then do `top++`.
2. Go **down** along `right`, then do `right--`.
3. Go **left** along `bottom`, **only if `top ≤ bottom`**, then do `bottom--`.
4. Go **up** along `left`, **only if `left ≤ right`**, then do `left++`.

The checks in steps 3 and 4 matter for **matrices with one row or one column left in the middle**. Without them, the code would go back over cells that were already added, after steps 1 and 2 used them up.

**Pattern:** Simulation with boundaries.

#### 2. Algorithm Walkthrough
1. Set `top = 0`, `bottom = m-1`, `left = 0` and `right = n-1`.
2. While `top ≤ bottom && left ≤ right`, do the four guarded passes above.
3. Return `res`.

**Dry run:** `[[1, 2, 3], [4, 5, 6], [7, 8, 9]]`

| Pass | Cells | Boundaries after |
|------|-------|------------------|
| → top row | 1, 2, 3 | top = 1 |
| ↓ right column | 6, 9 | right = 1 |
| ← bottom row | 8, 7 | bottom = 1 |
| ↑ left column | 4 | left = 1 |
| → (second loop) | 5 | top = 2 |
| ↓ | none (top > bottom) | right = 0 |
| ←, ↑ | skipped by the checks | |

Result: `[1, 2, 3, 6, 9, 8, 7, 4, 5]`

#### 3. Complexity Analysis
- **Time Complexity:** O(m × n). Each element is added once.
- **Space Complexity:** O(1) extra, apart from the output list.

<a id="problem-138"></a>

## 138. Set Matrix Zeroes

**LeetCode:** [73. Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/)

[Back to Index](#index)

### Problem Description
Given an `m x n` integer matrix, if an element is 0, set its entire row and column to 0's in-place.

#### Example 1:
```text
Input: matrix = [[1, 1, 1], [1, 0, 1], [1, 1, 1]]
Output: [[1, 0, 1], [0, 0, 0], [1, 0, 1]]
```

#### Example 2:
```text
Input: matrix = [[0, 1, 2, 0], [3, 4, 5, 2], [1, 3, 1, 5]]
Output: [[0, 0, 0, 0], [0, 4, 5, 0], [0, 3, 1, 0]]
```

#### Constraints:
- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 200`

### Solution
```java
import java.util.Arrays;

class Solution {
    public void setZeroes(int[][] matrix) {
        int m = matrix.length, n = matrix[0].length;
        boolean firstRowZero = false, firstColZero = false;

        // Check if first column has any zero
        for (int i = 0; i < m; i++) {
            if (matrix[i][0] == 0) {
                firstColZero = true;
                break;
            }
        }

        // Check if first row has any zero
        for (int j = 0; j < n; j++) {
            if (matrix[0][j] == 0) {
                firstRowZero = true;
                break;
            }
        }

        // Use first row and column as markers
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                if (matrix[i][j] == 0) {
                    matrix[i][0] = 0;
                    matrix[0][j] = 0;
                }
            }
        }

        // Zero out cells based on markers
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                if (matrix[i][0] == 0 || matrix[0][j] == 0) {
                    matrix[i][j] = 0;
                }
            }
        }

        // Zero out first row if needed
        if (firstRowZero) {
            for (int j = 0; j < n; j++) {
                matrix[0][j] = 0;
            }
        }

        // Zero out first col if needed
        if (firstColZero) {
            for (int i = 0; i < m; i++) {
                matrix[i][0] = 0;
            }
        }
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        int[][] matrix = {
            {1, 1, 1},
            {1, 0, 1},
            {1, 1, 1}
        };
        s.setZeroes(matrix);
        System.out.println(Arrays.deepToString(matrix)); // [[1, 0, 1], [0, 0, 0], [1, 0, 1]]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
If a cell is 0, its **whole row and column** must become 0. This has to be done in place.

**Simple approach:** store the zero rows and columns in two sets, which uses O(m + n) space.

**Key insight (O(1) space):** use the matrix's **first row and first column as the markers**:
- `matrix[i][0] = 0` means "row i must be zeroed".
- `matrix[0][j] = 0` means "column j must be zeroed".

**The problem:** the first row and first column are now used as markers, so their original contents are lost. Before using them, save **two flags**: `firstRowZero` and `firstColZero`.

**The order matters:**
1. Record the two flags.
2. Mark using the inner cells.
3. Zero the inner cells using the markers.
4. Zero the first row and the first column last, using the flags.

If the first row and column were zeroed earlier, every marker would read as zero and wipe out the whole matrix.

**Pattern:** Using the input as its own marker storage.

#### 2. Algorithm Walkthrough
1. `firstColZero` = any `matrix[i][0] == 0`. `firstRowZero` = any `matrix[0][j] == 0`.
2. For `i, j ≥ 1`: if `matrix[i][j] == 0`, set `matrix[i][0] = 0` and `matrix[0][j] = 0`.
3. For `i, j ≥ 1`: if `matrix[i][0] == 0 || matrix[0][j] == 0`, set `matrix[i][j] = 0`.
4. Use the flags to zero the first row and the first column.

**Dry run 1:** `[[1, 1, 1], [1, 0, 1], [1, 1, 1]]`
- Both flags are `false`.
- The cell `(1,1)` is 0, so set `matrix[1][0] = 0` and `matrix[0][1] = 0`.
- Zero pass: row 1 and column 1 become 0.
- Result: `[[1, 0, 1], [0, 0, 0], [1, 0, 1]]`

**Dry run 2:** `[[0, 1, 2, 0], [3, 4, 5, 2], [1, 3, 1, 5]]`
- `firstRowZero` and `firstColZero` are both true, because `matrix[0][0] = 0`.
- The marker `matrix[0][3] = 0` zeroes column 3 in rows 1 and 2.
- Then the flags zero the first row and the first column.
- Result: `[[0, 0, 0, 0], [0, 4, 5, 0], [0, 3, 1, 0]]`

#### 3. Complexity Analysis
- **Time Complexity:** O(m × n). There are a constant number of passes over the matrix.
- **Space Complexity:** O(1). Only two boolean flags are used.

<a id="problem-139"></a>

## 139. Happy Number

**LeetCode:** [202. Happy Number](https://leetcode.com/problems/happy-number/)

[Back to Index](#index)

### Problem Description
Determine if a number `n` is happy, where a happy number eventually reaches 1 when repeatedly replaced by the sum of the squares of its digits.

#### Example 1:
```text
Input: n = 19
Output: true
```

#### Example 2:
```text
Input: n = 2
Output: false
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public boolean isHappy(int n) {
        int slow = n;
        int fast = getNext(n);

        while (fast != 1 && slow != fast) {
            slow = getNext(slow);
            fast = getNext(getNext(fast));
        }

        return fast == 1;
    }

    private int getNext(int n) {
        int sum = 0;
        while (n > 0) {
            int digit = n % 10;
            sum += digit * digit;
            n /= 10;
        }
        return sum;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.isHappy(19)); // true
        System.out.println(s.isHappy(2));  // false
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Repeatedly replace `n` with the **sum of the squares of its digits**. `n` is happy if this process reaches **1**. Otherwise, it loops forever.

**Key insight:** the sequence `n → next(n) → …` **must end up in a cycle**. Any number with 4 or more digits maps to a much smaller number, so all the values eventually stay below a small bound. Either the cycle is `1 → 1`, or it is some other loop, such as the one through `4 → 16 → 37 → 58 → 89 → 145 → 42 → 20 → 4`.

Detecting a cycle in a sequence of numbers is the same problem as in a **linked list** (problem 41). **Floyd's tortoise and hare** finds it with O(1) memory:
- `slow` moves one step at a time, and `fast` moves two.
- If `fast` reaches 1, `n` is happy.
- If `slow == fast` at a value other than 1, there is a cycle, so `n` is not happy.

**Alternative:** store the numbers seen in a `HashSet`. This is simpler but uses more memory.

**Pattern:** Floyd's cycle detection on an implicit sequence.

#### 2. Algorithm Walkthrough
1. Set `slow = n` and `fast = next(n)`.
2. While `fast != 1 && slow != fast`: `slow = next(slow)` and `fast = next(next(fast))`.
3. Return `fast == 1`.
4. `next(n)` adds up `digit²` while removing the last digit with `% 10` and `/ 10`.

**Dry run 1:** `n = 19`
- The sequence is 19 → 82 (1 + 81) → 68 (64 + 4) → 100 (36 + 64) → 1.
- `fast` reaches 1, so the result is **true**.

**Dry run 2:** `n = 2`
- The sequence is 2 → 4 → 16 → 37 → 58 → 89 → 145 → 42 → 20 → 4 → …
- `slow` and `fast` meet inside the cycle, so the result is **false**.

#### 3. Complexity Analysis
- **Time Complexity:** O(log n). Computing `next` costs O(number of digits) = O(log n). After the first step, the values stay below about 243, so finding the cycle takes a constant number of further steps.
- **Space Complexity:** O(1).

<a id="problem-140"></a>

## 140. Plus One

**LeetCode:** [66. Plus One](https://leetcode.com/problems/plus-one/)

[Back to Index](#index)

### Problem Description
Given a large integer represented as an integer array `digits`, increment the large integer by one and return the resulting array of digits.

#### Example 1:
```text
Input: digits = [1, 2, 3]
Output: [1, 2, 4]
```

#### Example 2:
```text
Input: digits = [9, 9, 9]
Output: [1, 0, 0, 0]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Arrays;

class Solution {
    public int[] plusOne(int[] digits) {
        for (int i = digits.length - 1; i >= 0; i--) {
            if (digits[i] < 9) {
                digits[i]++;
                return digits;
            }
            digits[i] = 0;
        }

        // If all digits were 9, e.g., 999 -> 1000
        int[] res = new int[digits.length + 1];
        res[0] = 1;
        return res;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(Arrays.toString(s.plusOne(new int[]{1, 2, 3}))); // [1, 2, 4]
        System.out.println(Arrays.toString(s.plusOne(new int[]{9, 9, 9}))); // [1, 0, 0, 0]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
`digits` stores a big number with the most significant digit first. The task is to add one to it.

**Key insight (carry from the right):** start at the **last digit**:
- If the digit is **less than 9**, add 1 to it and **return immediately**. There is no carry, so no other digit changes.
- If the digit is **9**, it becomes 0 and a carry of 1 moves to the digit on its left.

If the loop finishes, **every digit was 9**, as in 999 → 1000. The answer is then a new array of length n+1: a 1 followed by zeros. Java initializes `int` arrays to 0, so only `res[0] = 1` needs to be set.

**Pattern:** Adding a carry, from the least significant digit.

#### 2. Algorithm Walkthrough
1. For `i = n-1` down to 0:
   - If `digits[i] < 9`, do `digits[i]++` and return `digits`.
   - Otherwise, set `digits[i] = 0` and continue with the carry.
2. Create a new array of size `n + 1`, set `res[0] = 1`, and return it.

**Dry run:**

| Input | Steps | Output |
|-------|-------|--------|
| [1, 2, 3] | 3 < 9, so it becomes 4 | [1, 2, 4] |
| [1, 9, 9] | 9 → 0, 9 → 0, then 1 → 2 | [2, 0, 0] |
| [9, 9, 9] | every digit becomes 0, so a new array is created | [1, 0, 0, 0] |

#### 3. Complexity Analysis
- **Time Complexity:** O(n) in the worst case (all 9s). It is O(1) on average, because the loop usually stops at the first digit that is not 9.
- **Space Complexity:** O(1) extra in place. In the all-9s case, it is O(n) for the new array.

<a id="problem-141"></a>

## 141. Pow(x, n)

**LeetCode:** [50. Pow(x, n)](https://leetcode.com/problems/powx-n/)

[Back to Index](#index)

### Problem Description
Implement `pow(x, n)`, which calculates `x` raised to the power `n` (`x^n`).

#### Example 1:
```text
Input: x = 2.0, n = 10
Output: 1024.0
```

#### Example 2:
```text
Input: x = 2.1, n = 3
Output: 9.261000000000001
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public double myPow(double x, int n) {
        long exp = n;
        if (exp < 0) {
            x = 1.0 / x;
            exp = -exp;
        }

        double res = 1.0;
        double currentProduct = x;

        while (exp > 0) {
            if ((exp & 1) == 1) {
                res *= currentProduct;
            }
            currentProduct *= currentProduct;
            exp >>= 1;
        }

        return res;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.myPow(2.0, 10));  // 1024.0
        System.out.println(s.myPow(2.1, 3));   // 9.261000000000001
        System.out.println(s.myPow(2.0, -2));  // 0.25
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to compute `xⁿ`, where `n` can be negative and as large as `±2³¹`.

**Brute force:** multiply `x` by itself `n` times, which is O(n). That is too slow when n is about 2 billion.

**Key insight (fast exponentiation by squaring):** write `n` in binary. For example, `x^10 = x^8 * x^2`, because 10 = `1010₂`. While going through the bits from the lowest to the highest:
- `currentProduct` holds `x^1, x^2, x^4, x^8, …`. It is squared at every step.
- When the current bit is 1, multiply `res` by `currentProduct`.

This needs only about log₂(n) multiplications.

**Handling negative exponents:** `x^(-n) = (1/x)^n`. The code stores `n` in a `long` before negating it. That matters because `-Integer.MIN_VALUE` overflows an `int`.

**Pattern:** Binary exponentiation (iterative).

#### 2. Algorithm Walkthrough
1. Set `exp = (long) n`. If it is negative, set `x = 1/x` and `exp = -exp`.
2. Set `res = 1` and `currentProduct = x`.
3. While `exp > 0`:
   - If `exp & 1`, do `res *= currentProduct`.
   - `currentProduct *= currentProduct` and `exp >>= 1`.
4. Return `res`.

**Dry run:** `x = 2`, `n = 10` (`1010₂`)

| exp (binary) | Lowest bit | res | currentProduct after squaring |
|--------------|------------|-----|-------------------------------|
| 1010 | 0 | 1 | 4 |
| 101 | 1 | 1 × 4 = 4 | 16 |
| 10 | 0 | 4 | 256 |
| 1 | 1 | 4 × 256 = **1024** | 65536 |

Result: **1024.0**. With `x = 2` and `n = -2`, the code uses `x = 0.5` and `exp = 2`, so the result is **0.25**.

#### 3. Complexity Analysis
- **Time Complexity:** O(log n). There is one loop step for each bit of `n`.
- **Space Complexity:** O(1). The recursive version would use O(log n) stack space.

<a id="problem-142"></a>

## 142. Multiply Strings

**LeetCode:** [43. Multiply Strings](https://leetcode.com/problems/multiply-strings/)

[Back to Index](#index)

### Problem Description
Given two non-negative integers `num1` and `num2` represented as strings, return the product of `num1` and `num2`, also represented as a string.

#### Example 1:
```text
Input: num1 = "2", num2 = "3"
Output: 6
```

#### Example 2:
```text
Input: num1 = "123", num2 = "456"
Output: 56088
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public String multiply(String num1, String num2) {
        if ("0".equals(num1) || "0".equals(num2)) {
            return "0";
        }

        int m = num1.length(), n = num2.length();
        int[] pos = new int[m + n];

        for (int i = m - 1; i >= 0; i--) {
            int d1 = num1.charAt(i) - '0';
            for (int j = n - 1; j >= 0; j--) {
                int d2 = num2.charAt(j) - '0';
                int mul = d1 * d2;
                int p1 = i + j, p2 = i + j + 1;
                int sum = mul + pos[p2];

                pos[p2] = sum % 10;
                pos[p1] += sum / 10;
            }
        }

        StringBuilder sb = new StringBuilder();
        for (int p : pos) {
            if (!(sb.length() == 0 && p == 0)) {
                sb.append(p);
            }
        }

        return sb.length() == 0 ? "0" : sb.toString();
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.multiply("2", "3"));       // 6
        System.out.println(s.multiply("123", "456"));   // 56088
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to multiply two numbers given as strings without converting them to integers, because they can be far too large for any built-in type.

**Key insight (long multiplication by position):** if the numbers have lengths `m` and `n`, the product has **at most `m + n` digits**. The product of the digits `num1[i]` and `num2[j]` affects exactly two positions in the result:
- `pos[i + j + 1]`: the **ones** digit of the partial sum.
- `pos[i + j]`: the **carry**.

Work from the right, so the carries move to the left. At each step, add `d1 × d2` to the value already at `pos[p2]`. Keep the remainder `% 10` at `p2`, and add the carry `/ 10` to `p1`.

The value at `pos[p1]` can briefly go above 9. That is fine, because the next step that writes to that position treats it as its own `p2` and normalizes it.

**Pattern:** Digit-by-digit arithmetic on arrays.

#### 2. Algorithm Walkthrough
1. If either number is `"0"`, return `"0"`.
2. Create `pos[m + n]`.
3. For `i` from `m-1` down to 0, and for `j` from `n-1` down to 0:
   - `sum = d1 * d2 + pos[i + j + 1]`.
   - `pos[i + j + 1] = sum % 10` and `pos[i + j] += sum / 10`.
4. Build the string, skipping leading zeros.

**Dry run:** `num1 = "12"`, `num2 = "34"`, `pos = [0, 0, 0, 0]`

| i, j | Digits | sum | pos after |
|------|--------|-----|-----------|
| 1, 1 | 2 × 4 | 8 + 0 = 8 | [0, 0, 0, 8] |
| 1, 0 | 2 × 3 | 6 + 0 = 6 | [0, 0, 6, 8] |
| 0, 1 | 1 × 4 | 4 + 6 = 10 | [0, 1, 0, 8] |
| 0, 0 | 1 × 3 | 3 + 1 = 4 | [0, 4, 0, 8] |

After skipping the leading 0, the result is **"408"**. The problem's example, `"2" × "3"`, gives `"6"`.

#### 3. Complexity Analysis
- **Time Complexity:** O(m × n). Every pair of digits is multiplied once.
- **Space Complexity:** O(m + n) for `pos` and the output.

<a id="problem-143"></a>

## 143. Detect Squares

**LeetCode:** [2013. Detect Squares](https://leetcode.com/problems/detect-squares/)

[Back to Index](#index)

### Problem Description
Design a data structure that maintains a stream of 2D points and counts the number of ways to form axis-aligned squares with a given query point as one of the four corners.

#### Example 1:
```text
Input: point = [11, 10]
Output: 1
```

#### Example 2:
```text
Input: point = [14, 8]
Output: 0
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.ArrayList;
import java.util.List;

class DetectSquares {
    private int[][] counts;
    private List<int[]> points;

    public DetectSquares() {
        counts = new int[1001][1001];
        points = new ArrayList<>();
    }

    public void add(int[] point) {
        counts[point[0]][point[1]]++;
        points.add(point);
    }

    public int count(int[] point) {
        int px = point[0], py = point[1];
        int total = 0;

        for (int[] p : points) {
            int x = p[0], y = p[1];
            // Must be diagonally opposite: non-zero equal side lengths
            if (px == x || py == y || Math.abs(px - x) != Math.abs(py - y)) {
                continue;
            }
            // Check existence of the other two corners: (px, y) and (x, py)
            total += counts[px][y] * counts[x][py];
        }

        return total;
    }

    public static void main(String[] args) {
        DetectSquares s = new DetectSquares();
        s.add(new int[]{3, 10});
        s.add(new int[]{11, 2});
        s.add(new int[]{3, 2});
        System.out.println(s.count(new int[]{11, 10})); // 1
        System.out.println(s.count(new int[]{14, 8}));  // 0
        s.add(new int[]{11, 2});
        System.out.println(s.count(new int[]{11, 10})); // 2
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Points are added to a collection, and duplicates are allowed. For a query point, the task is to count the **axis-aligned squares with positive area** that use the query point as one corner and three stored points as the other corners.

**Key insight (fix the diagonal corner):** in an axis-aligned square, the query point `(px, py)` and the **diagonally opposite corner** `(x, y)` decide the whole square. The other two corners must be `(px, y)` and `(x, py)`. So:
- Go through every stored point `(x, y)` that can be a **diagonal** corner. That needs `|px - x| == |py - y|`, with both differences non-zero.
- The number of squares with that diagonal is `count[px][y] × count[x][py]`. Duplicate points multiply the number of squares.

A count grid (`counts[1001][1001]`, since the coordinates are at most 1000) gives O(1) lookups. The list `points` keeps every added point, including duplicates, so each copy of the diagonal corner is counted separately.

**Pattern:** Hash or count table + a fixed diagonal.

#### 2. Algorithm Walkthrough
- **`add(p)`:** `counts[x][y]++` and add `p` to `points`.
- **`count(q)`:** for each stored `p`:
  - Skip it if `px == x`, `py == y` or `|dx| != |dy|`.
  - Otherwise, `total += counts[px][y] * counts[x][py]`.

**Dry run:** `add([3, 10])`, `add([11, 2])`, `add([3, 2])`, then `count([11, 10])`

| Stored p | Diagonal? | Other corners (11, 2) and (3, 10) | Added |
|----------|-----------|-----------------------------------|-------|
| (3, 10) | py == y, so skip | | 0 |
| (11, 2) | px == x, so skip | | 0 |
| (3, 2) | abs(8) == abs(8) ✔ | 1 × 1 | 1 |

Result: **1**. After `add([11, 2])` a second time, `counts[11][2] = 2`, so `count([11, 10])` returns **2**. `count([14, 8])` returns 0.

#### 3. Complexity Analysis
- **Time Complexity:**
  - `add`: O(1).
  - `count`: O(P), where P is the number of stored points, including duplicates. Iterating over the distinct points with their counts would make this O(distinct points).
- **Space Complexity:** O(1001² + P) for the count grid and the point list.

<a id="cat-bit-manipulation"></a>

# Bit Manipulation

<a id="problem-144"></a>

## 144. Single Number

**LeetCode:** [136. Single Number](https://leetcode.com/problems/single-number/)

[Back to Index](#index)

### Problem Description
Given a non-empty array of integers `nums`, every element appears twice except for one. Find that single one in linear time and constant extra space.

#### Example 1:
```text
Input: nums = [2, 2, 1]
Output: 1
```

#### Example 2:
```text
Input: nums = [4, 1, 2, 1, 2]
Output: 4
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
class Solution {
    public int singleNumber(int[] nums) {
        int res = 0;
        for (int num : nums) {
            res ^= num;
        }
        return res;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.singleNumber(new int[]{2, 2, 1}));       // 1
        System.out.println(s.singleNumber(new int[]{4, 1, 2, 1, 2})); // 4
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
Every element appears **twice** except for one. The task is to find that one element in O(n) time and with O(1) extra space.

**Simple approach:** use a HashSet or a count map, which takes O(n) space.

**Key insight (XOR):** XOR has three useful properties:
- `a ^ a = 0`: a number cancels itself out.
- `a ^ 0 = a`.
- XOR is **commutative and associative**, so the order does not matter.

XOR-ing every number together therefore cancels out each pair, and only the single number is left.

**Pattern:** Bit manipulation (XOR cancellation).

#### 2. Algorithm Walkthrough
1. Set `res = 0`.
2. For each `num`, do `res ^= num`.
3. Return `res`.

**Dry run:** `nums = [4, 1, 2, 1, 2]`

| num | res (binary) |
|-----|--------------|
| 4 | 100 |
| 1 | 101 |
| 2 | 111 |
| 1 | 110 |
| 2 | 100 = **4** |

Result: **4**. For `[2, 2, 1]`, the result is 1.

#### 3. Complexity Analysis
- **Time Complexity:** O(n).
- **Space Complexity:** O(1).

<a id="problem-145"></a>

## 145. Number of 1 Bits

**LeetCode:** [191. Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/)

[Back to Index](#index)

### Problem Description
Given a positive integer `n`, return the number of set bits (1s) in its binary representation (Hamming weight).

#### Example 1:
```text
Input: n = 11
Output: 3
```

#### Example 2:
```text
Input: n = 128
Output: 1
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int hammingWeight(int n) {
        int count = 0;
        while (n != 0) {
            n &= (n - 1);
            count++;
        }
        return count;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.hammingWeight(11));  // 3
        System.out.println(s.hammingWeight(128)); // 1
        System.out.println(s.hammingWeight(2147483645)); // 30
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to count the set bits (1 bits) in a 32-bit integer, also called the Hamming weight.

**Simple approach:** check all 32 bits with `n & 1` and an **unsigned** shift `>>>`. That always takes 32 steps.

**Key insight (Brian Kernighan's trick):** `n & (n - 1)` **clears the lowest set bit** of `n`. Subtracting 1 turns that lowest 1 into 0 and turns every 0 below it into 1, so the AND removes exactly that bit. Repeating until `n == 0` takes **one step per set bit**.

The loop checks `n != 0`, not `n > 0`. This makes it work for negative inputs, such as numbers with the sign bit set in Java's signed `int`.

**Pattern:** Bit manipulation (clearing the lowest set bit).

#### 2. Algorithm Walkthrough
1. Set `count = 0`.
2. While `n != 0`: `n &= (n - 1)` and `count++`.
3. Return `count`.

**Dry run:** `n = 11` (`1011₂`)

| n | n - 1 | n & (n - 1) | count |
|---|-------|-------------|-------|
| 1011 | 1010 | 1010 | 1 |
| 1010 | 1001 | 1000 | 2 |
| 1000 | 0111 | 0000 | 3 |

Result: **3**

#### 3. Complexity Analysis
- **Time Complexity:** O(k), where k is the number of set bits. That is at most 32, so it is O(1).
- **Space Complexity:** O(1).

<a id="problem-146"></a>

## 146. Counting Bits

**LeetCode:** [338. Counting Bits](https://leetcode.com/problems/counting-bits/)

[Back to Index](#index)

### Problem Description
Given an integer `n`, return an array `ans` of length `n + 1` such that for each `i` (`0 <= i <= n`), `ans[i]` is the number of 1's in the binary representation of `i`.

#### Example 1:
```text
Input: n = 2
Output: [0, 1, 1]
```

#### Example 2:
```text
Input: n = 5
Output: [0, 1, 1, 2, 1, 2]
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
import java.util.Arrays;

class Solution {
    public int[] countBits(int n) {
        int[] ans = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            ans[i] = ans[i >> 1] + (i & 1);
        }
        return ans;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(Arrays.toString(s.countBits(2))); // [0, 1, 1]
        System.out.println(Arrays.toString(s.countBits(5))); // [0, 1, 1, 2, 1, 2]
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to return the number of 1 bits for **every** number from `0` to `n`.

**Simple approach:** run the popcount from problem 145 on each number, which is O(n log n).

**Key insight (DP using a right shift):** `i >> 1` is `i` with its **last bit removed**, and it is always **smaller** than `i`, so its answer is already known. So:

```text
bits(i) = bits(i >> 1) + (i & 1)
```

That is, the count for `i` is the count for `i` without its last bit, plus that last bit.

**Alternative:** `bits(i) = bits(i & (i - 1)) + 1`, which uses the lowest-set-bit trick from problem 145.

**Pattern:** DP on bit patterns.

#### 2. Algorithm Walkthrough
1. Create `ans[0..n]` with `ans[0] = 0`.
2. For `i = 1..n`: `ans[i] = ans[i >> 1] + (i & 1)`.
3. Return `ans`.

**Dry run:** `n = 5`

| i | Binary | i >> 1 | i & 1 | ans[i] |
|---|--------|--------|-------|--------|
| 0 | 0 | - | - | 0 |
| 1 | 1 | 0 | 1 | 0 + 1 = 1 |
| 2 | 10 | 1 | 0 | 1 + 0 = 1 |
| 3 | 11 | 1 | 1 | 1 + 1 = 2 |
| 4 | 100 | 2 | 0 | 1 + 0 = 1 |
| 5 | 101 | 2 | 1 | 1 + 1 = 2 |

Result: `[0, 1, 1, 2, 1, 2]`. For `n = 2`, the result is `[0, 1, 1]`.

#### 3. Complexity Analysis
- **Time Complexity:** O(n). Each entry takes O(1).
- **Space Complexity:** O(1) extra, apart from the output array of size n+1.

<a id="problem-147"></a>

## 147. Reverse Bits

**LeetCode:** [190. Reverse Bits](https://leetcode.com/problems/reverse-bits/)

[Back to Index](#index)

### Problem Description
Reverse the bits of a given 32-bit unsigned integer.

#### Example 1:
```text
Input: n = 43261596
Output: 964176192
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int reverseBits(int n) {
        int res = 0;
        for (int i = 0; i < 32; i++) {
            res = (res << 1) | (n & 1);
            n >>>= 1;
        }
        return res;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.reverseBits(43261596)); // 964176192
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to reverse the order of all 32 bits of an integer. Bit 0 becomes bit 31, bit 1 becomes bit 30, and so on.

**Key insight:** treat the bits like a stack.
- Take the **lowest bit** of `n` with `n & 1`.
- Add it to the right end of `res` with `(res << 1) | bit`.
- Remove that bit from `n` with an **unsigned shift**, `n >>>= 1`.

Do this **exactly 32 times**. The bits that come out of `n` first move furthest to the left in `res`. Leading zeros in the input become trailing zeros in the output, which is why the loop must always run 32 times instead of stopping when `n == 0`.

`>>>` matters in Java. A signed shift `>>` would copy the sign bit and add 1s on the left for negative numbers.

**Optimization when called many times:** reverse one byte at a time using a 256-entry lookup table, or swap groups of bits with masks (16, 8, 4, 2, 1) in O(1).

**Pattern:** Bit manipulation (shift and build).

#### 2. Algorithm Walkthrough
1. Set `res = 0`.
2. Repeat 32 times: `res = (res << 1) | (n & 1)`, then `n >>>= 1`.
3. Return `res`.

**Dry run:** a 4-bit example for clarity, `n = 1011₂`

| Step | n & 1 | res | n after >>> |
|------|-------|-----|-------------|
| 1 | 1 | 1 | 101 |
| 2 | 1 | 11 | 10 |
| 3 | 0 | 110 | 1 |
| 4 | 1 | 1101 | 0 |

`1011` becomes `1101`. With 32 bits, `43261596` (`00000010100101000001111010011100`) becomes `964176192` (`00111001011110000010100101000000`).

#### 3. Complexity Analysis
- **Time Complexity:** O(32) = O(1).
- **Space Complexity:** O(1).

<a id="problem-148"></a>

## 148. Missing Number

**LeetCode:** [268. Missing Number](https://leetcode.com/problems/missing-number/)

[Back to Index](#index)

### Problem Description
Given an array `nums` containing `n` distinct numbers in the range `[0, n]`, return the only number in the range that is missing from the array.

#### Example 1:
```text
Input: nums = [3, 0, 1]
Output: 2
```

#### Example 2:
```text
Input: nums = [0, 1]
Output: 2
```

#### Constraints:
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Solution
```java
class Solution {
    public int missingNumber(int[] nums) {
        int res = nums.length;
        for (int i = 0; i < nums.length; i++) {
            res ^= i ^ nums[i];
        }
        return res;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.missingNumber(new int[]{3, 0, 1}));                   // 2
        System.out.println(s.missingNumber(new int[]{0, 1}));                      // 2
        System.out.println(s.missingNumber(new int[]{9, 6, 4, 2, 3, 5, 7, 0, 1})); // 8
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The array has `n` distinct numbers from the range `[0, n]`, so exactly one number is missing. The task is to find it.

**Approaches:**
- **Sum formula:** `n(n+1)/2 - sum(nums)`. This is simple, but the sum could overflow for very large n.
- **XOR (used here):** XOR all the indices `0..n` together with all the values. Every number that is present appears **twice**, once as an index and once as a value, so it cancels out (`a ^ a = 0`). Only the missing number is left.

`res` starts at `n`, because the loop's indices only go from 0 to n-1, and n must be included too.

**Pattern:** Bit manipulation (XOR cancellation), the same idea as problem 144.

#### 2. Algorithm Walkthrough
1. Set `res = n`.
2. For each `i`: `res ^= i ^ nums[i]`.
3. Return `res`.

**Dry run:** `nums = [3, 0, 1]`, `n = 3`

| i | nums[i] | res |
|---|---------|-----|
| start | | 3 |
| 0 | 3 | 3 ^ 0 ^ 3 = 0 |
| 1 | 0 | 0 ^ 1 ^ 0 = 1 |
| 2 | 1 | 1 ^ 2 ^ 1 = **2** |

Result: **2**. That is all of {0, 1, 2, 3} XOR-ed with {3, 0, 1}.

#### 3. Complexity Analysis
- **Time Complexity:** O(n).
- **Space Complexity:** O(1).

<a id="problem-149"></a>

## 149. Sum of Two Integers

**LeetCode:** [371. Sum of Two Integers](https://leetcode.com/problems/sum-of-two-integers/)

[Back to Index](#index)

### Problem Description
Given two integers `a` and `b`, return the sum of the two integers without using the operators `+` and `-`.

#### Example 1:
```text
Input: a = 1, b = 2
Output: 3
```

#### Example 2:
```text
Input: a = 2, b = 3
Output: 5
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int getSum(int a, int b) {
        while (b != 0) {
            int carry = (a & b) << 1;
            a = a ^ b;
            b = carry;
        }
        return a;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.getSum(1, 2));   // 3
        System.out.println(s.getSum(2, 3));   // 5
        System.out.println(s.getSum(-2, 3));  // 1
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to add two integers **without using `+` or `-`**.

**Key insight:** binary addition can be split into two parts:
- **The sum without carries** is `a ^ b`. XOR gives 1 where exactly one of the two bits is 1.
- **The carries** are `(a & b) << 1`. A carry happens where both bits are 1, and it moves one position to the left.

Adding these two parts gives the real sum, but adding them can create new carries. So repeat the process with `a = a ^ b` and `b = carry` until **no carries are left** (`b == 0`).

**Negative numbers:** Java `int`s use two's complement, so the same bit operations also work for negative numbers. The carry eventually shifts past bit 31 and disappears, so the loop always ends (after at most 32 rounds).

**Pattern:** Bit manipulation (a software adder).

#### 2. Algorithm Walkthrough
1. While `b != 0`:
   - `carry = (a & b) << 1`.
   - `a = a ^ b`.
   - `b = carry`.
2. Return `a`.

**Dry run:** `a = 2` (`010`), `b = 3` (`011`)

| Round | a & b | carry | a ^ b | New a, b |
|-------|-------|-------|-------|----------|
| 1 | 010 | 100 | 001 | a = 1, b = 4 |
| 2 | 000 | 000 | 101 | a = 5, b = 0 |

Result: **5**. For `a = 1` and `b = 2`, the bits do not overlap, so one round gives `a = 3`.

#### 3. Complexity Analysis
- **Time Complexity:** O(1). There are at most 32 rounds, one for each bit position the carry can move through.
- **Space Complexity:** O(1).

<a id="problem-150"></a>

## 150. Reverse Integer

**LeetCode:** [7. Reverse Integer](https://leetcode.com/problems/reverse-integer/)

[Back to Index](#index)

### Problem Description
Given a signed 32-bit integer `x`, return `x` with its digits reversed. If reversing `x` causes the value to go outside the signed 32-bit integer range `[-2^31, 2^31 - 1]`, return 0.

#### Example 1:
```text
Input: x = 123
Output: 321
```

#### Example 2:
```text
Input: x = -123
Output: -321
```

#### Constraints:
- `1 <= n <= 10^5`
- Operations remain within standard 32-bit signed integer limits.

### Solution
```java
class Solution {
    public int reverse(int x) {
        int res = 0;
        while (x != 0) {
            int pop = x % 10;
            x /= 10;

            // Check for potential overflow before multiplying by 10
            if (res > Integer.MAX_VALUE / 10 || (res == Integer.MAX_VALUE / 10 && pop > 7)) {
                return 0;
            }
            if (res < Integer.MIN_VALUE / 10 || (res == Integer.MIN_VALUE / 10 && pop < -8)) {
                return 0;
            }

            res = res * 10 + pop;
        }
        return res;
    }

    public static void main(String[] args) {
        Solution s = new Solution();
        System.out.println(s.reverse(123));         // 321
        System.out.println(s.reverse(-123));        // -321
        System.out.println(s.reverse(120));         // 21
        System.out.println(s.reverse(1534236469));  // 0
    }
}
```

### Detailed Explanation

#### 1. Intuition & Approach
The task is to reverse the digits of a 32-bit signed integer. If the reversed value **overflows** the `int` range `[-2³¹, 2³¹ - 1]`, return 0. Using `long` is not allowed.

**Key insight:** build the result by repeatedly **taking the last digit** (`x % 10`) and **adding it to the right end** (`res * 10 + pop`). Before each `res * 10 + pop`, **check whether it would overflow**:
- **Positive:** `res > MAX/10`, or `res == MAX/10` and `pop > 7`. `MAX = 2147483647` ends in 7.
- **Negative:** `res < MIN/10`, or `res == MIN/10` and `pop < -8`. `MIN = -2147483648` ends in 8.

**Signs:** in Java, `%` and `/` keep the sign of `x`. For negative `x`, `pop` is also negative, so the same loop builds a negative result without any special handling.

**Pattern:** Digit extraction + a check for overflow before it happens.

#### 2. Algorithm Walkthrough
1. Set `res = 0`.
2. While `x != 0`:
   - `pop = x % 10` and `x /= 10`.
   - If `res * 10 + pop` would overflow (by the checks above), return 0.
   - `res = res * 10 + pop`.
3. Return `res`.

**Dry run:**

| x | Steps (pop → res) | Result |
|---|-------------------|--------|
| 123 | 3 → 3, 2 → 32, 1 → 321 | **321** |
| -123 | -3 → -3, -2 → -32, -1 → -321 | **-321** |
| 120 | 0 → 0, 2 → 2, 1 → 21 | **21** |
| 1534236469 | … res = 964632435, then the next step would be res × 10 > MAX, since res > 214748364 | **0** |

#### 3. Complexity Analysis
- **Time Complexity:** O(log₁₀ |x|). There is one step per digit, at most 10 steps.
- **Space Complexity:** O(1).