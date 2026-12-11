# Sliding Window — DSA Patterns

## 1. What Is Sliding Window?

Sliding Window is a technique for problems involving **contiguous subarrays or substrings**.

Maintain a window and update its state as the window moves, instead of recalculating every possible subarray from scratch.

**Core idea:**
- Expand the window by adding an element.
- Remove elements that leave the window.
- Reuse the maintained state to update the answer.

This can reduce brute-force solutions such as `O(n*k)` or `O(n^2)` to `O(n)`.

---

## 2. Types of Sliding Window

### 2.1 Fixed-Size Window

The window always contains exactly `k` elements.

**Common clues:**
- Subarray or substring of length `k`
- Maximum/minimum sum or average of `k` elements
- Count of a property in every substring of length `k`

**Approach:**
1. Build the first window.
2. Add the incoming element.
3. Remove the outgoing element.
4. Update the answer.

**Core update:**
```java
windowState += incoming;
windowState -= outgoing;
```

For a sum:

```java
windowSum += nums[right] - nums[right - k];
```

**Typical complexity:** `O(n)` time. Auxiliary space depends on the state being maintained.

### 2.2 Variable-Size Window

The window grows and shrinks according to a condition.

**Common clues:**
- Longest valid substring or subarray
- Smallest window satisfying a condition
- At most `k` distinct elements
- No repeated characters

**Pointer roles:**
- `right` expands the window.
- `left` shrinks the window.
- The current window is `[left, right]`.

**General flow:**

```text
Expand → Check validity → Shrink if needed → Update answer
```

**Longest valid window:**
1. Expand `right`.
2. Shrink while the window is invalid.
3. Update the maximum length while the window is valid.

**Shortest valid window:**
1. Expand `right`.
2. Once the window is valid, update the minimum answer.
3. Shrink `left` while the window remains valid.

> The exact order of shrinking and updating depends on whether the problem asks for the longest valid or shortest valid window.

---

## 3. Completed Problem

### LC 643 — Maximum Average Subarray I

**Pattern:** Fixed-Size Window — Running Sum

**Problem:** Find the maximum average among all contiguous subarrays of length `k`.

**Constraints:**
- `1 <= k <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`

**Observations:**
- The window size is fixed at `k`.
- Since every candidate window has the same length, maximizing the average is equivalent to maximizing the sum.
- Build the first window once.
- For each move, add the incoming element and remove the outgoing element.

**Key snippets — build the first window:**

```java
for (int i = 0; i < k; i++) {
    sum += nums[i];
}
```

**Slide the window:**

```java
sum += nums[i] - nums[i - k];
maxSum = Math.max(maxSum, sum);
```

**Return the average:**

```java
(double) maxSum / k
```

Cast before division so Java performs floating-point division rather than integer division.

**Complexity:**
- Time: `O(n)`
- Auxiliary space: `O(1)`

---

## 4. Problem Roadmap

Solve these in order. Each problem is listed once.

### Phase 1 — Fixed-Size Window

| # | Problem | LeetCode | Main pattern | Difficulty |
|---|---|---:|---|---|
| 1 | Maximum Average Subarray I | [643](https://leetcode.com/problems/maximum-average-subarray-i/) | Running sum | Easy |
| 2 | Maximum Number of Vowels in a Substring of Given Length | [1456](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/) | Running count | Medium |
| 3 | Contains Duplicate II — HashSet approach | [219](https://leetcode.com/problems/contains-duplicate-ii/) | Window + HashSet | Easy |
| 4 | Permutation in String | [567](https://leetcode.com/problems/permutation-in-string/) | Frequency array | Medium |
| 5 | Find All Anagrams in a String | [438](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | Frequency array | Medium |

### Phase 2 — Variable-Size Window Fundamentals

| # | Problem | LeetCode | Main pattern | Difficulty |
|---|---|---:|---|---|
| 6 | Longest Substring Without Repeating Characters | [3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Set + variable window | Medium |
| 7 | Minimum Size Subarray Sum | [209](https://leetcode.com/problems/minimum-size-subarray-sum/) | Shrink to minimize | Medium |
| 8 | Max Consecutive Ones III | [1004](https://leetcode.com/problems/max-consecutive-ones-iii/) | At most `k` invalid elements | Medium |
| 9 | Fruit Into Baskets | [904](https://leetcode.com/problems/fruit-into-baskets/) | At most 2 distinct values | Medium |
| 10 | Longest Substring with At Most K Distinct Characters | [340](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/) | Frequency map | Medium |

### Phase 3 — Frequency-Based Windows

| # | Problem | LeetCode | Main pattern | Difficulty |
|---|---|---:|---|---|
| 11 | Longest Repeating Character Replacement | [424](https://leetcode.com/problems/longest-repeating-character-replacement/) | Frequency map + replacement budget | Medium |

### Phase 4 — Advanced Windows and Counting

| # | Problem | LeetCode | Main pattern | Difficulty |
|---|---|---:|---|---|
| 12 | Minimum Window Substring | [76](https://leetcode.com/problems/minimum-window-substring/) | Frequency map + minimum valid window | Hard |
| 13 | Sliding Window Maximum | [239](https://leetcode.com/problems/sliding-window-maximum/) | Monotonic deque | Hard |
| 14 | Subarrays with K Different Integers | [992](https://leetcode.com/problems/subarrays-with-k-different-integers/) | `AtMost(k) - AtMost(k-1)` | Hard |
| 15 | Minimum Window Subsequence | [727](https://leetcode.com/problems/minimum-window-subsequence/) | Advanced two-pointer window | Hard |
| 16 | Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit | [1438](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/) | Monotonic deques | Medium |
| 17 | Count Number of Nice Subarrays | [1248](https://leetcode.com/problems/count-number-of-nice-subarrays/) | Exactly K / AtMost trick | Medium |
| 18 | Binary Subarrays With Sum | [930](https://leetcode.com/problems/binary-subarrays-with-sum/) | Prefix sum / AtMost counting | Medium |
| 19 | Subarray Product Less Than K | [713](https://leetcode.com/problems/subarray-product-less-than-k/) | Variable window + counting | Medium |
| 20 | Maximum Erasure Value | [1695](https://leetcode.com/problems/maximum-erasure-value/) | Unique elements + running sum | Medium |

---

## 5. What to Track Inside a Window

Choose the state based on what the problem asks you to maintain.

- Running sum — sum or average problems
- Running count — vowels, zeros, or other qualifying elements
- `HashSet` — uniqueness or membership
- `Map<Character, Integer>` — character frequencies or distinct counts
- `int[26]` — frequency when input is limited to lowercase English letters
- Monotonic deque — window minimum/maximum

When removing an element from a frequency map:
1. Decrement its frequency.
2. If its frequency becomes zero, remove the key or decrement the distinct count.

---

## 6. Common Mistakes

- Applying Sliding Window to non-contiguous subsequences.
- Recalculating the entire window after every movement.
- Forgetting to remove the outgoing element.
- Shrinking before adding the incoming element.
- Updating the answer when the window is invalid.
- Confusing the conditions for longest and shortest windows.
- Assuming every variable-size window works with negative numbers. For example, the usual sum-based shrinking approach for LC 209 relies on positive numbers.

---

## 7. Problem-Solving Checklist

For every problem:

1. Understand the problem and constraints.
2. Think of a brute-force solution first.
3. Identify whether the elements must be contiguous.
4. Decide whether the window is fixed-size or variable-size.
5. Define exactly what state the window maintains.
6. Decide when to expand and when to shrink.
7. Decide when the answer should be updated.
8. Write the Java solution independently.
9. Dry-run edge cases.
10. Analyze time and auxiliary space complexity.

---

## 8. Progress

- [x] Phase 1
- [ ] Remaining problems in the roadmap
