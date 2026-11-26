# Sliding Window — DSA Patterns

## What Is Sliding Window?

Sliding Window is a technique used to solve problems involving **contiguous subarrays or substrings**.

Instead of recalculating values for every possible subarray, we maintain a window and reuse information as it moves.

**Core idea:**
- Expand the window by adding a new element.
- Remove elements that are no longer part of the window.
- Reuse the previous window's calculation.

It often reduces time complexity from `O(n*k)` or `O(n^2)` to `O(n)`.

---

# Types of Sliding Window

## 1. Fixed-Size Sliding Window

The window size is given and remains constant.

**Problem clues:**
- Subarray/substring of size `k`
- Length exactly `k`
- Maximum/minimum sum of `k` elements
- Maximum average of `k` elements

### Approach

1. Calculate the first window.
2. Move the window one position at a time.
3. Add the incoming element.
4. Remove the outgoing element.
5. Update the answer.

**Core Formula:**
```java
windowSum = windowSum + incoming - outgoing;
```

**Complexity:**
- Time: `O(n)`
- Space: `O(1)` for simple window calculations.

---

## 2. Variable-Size Sliding Window

The window size changes depending on a condition.

**Problem clues:**
- Longest substring/subarray satisfying a condition
- Smallest subarray satisfying a condition
- At most `k` distinct elements
- No repeating characters

### Approach

1. Expand the window using `right`.
2. Add the incoming element to the window state.
3. Check whether the window is valid.
4. Shrink from the left while the window is invalid.
5. Update the answer.

### Pointer Roles

- `right`: Expands the window.
- `left`: Shrinks the window.
- Window: `[left, right]`

**General Flow:**
```
Expand → Check condition → Shrink → Update answer
```

---

# Problem 1: Maximum Average Subarray I — LC 643

**Pattern:** Fixed-Size Sliding Window

**Problem:** Find the maximum average of a contiguous subarray of length `k`.

**Constraints:**
- `1 <= k <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`

### Observations

- The window size is fixed.
- Since `k` is constant, maximizing average means maximizing sum.
- Calculate the first window sum.
- Slide by adding the incoming element and removing the outgoing element.

### Key Snippets

**Build the first window:**
```java
for (int i = 0; i < k; i++) {
    sum += nums[i];
}
```

**Slide the window:**
```java
sum = sum - nums[i - k] + nums[i];
maxSum = Math.max(maxSum, sum);
```

**Return average:**
```java
(double) maxSum / k
```

Cast before division to avoid integer division.

### Complexity

- Time: `O(n)`
- Space: `O(1)`

---

# Fixed-Size Window — Recognition

Ask yourself:

1. Is the problem about a contiguous subarray or substring?
2. Is the window size fixed (`k`)?
3. Can I reuse the previous window's calculation?

If yes, consider Fixed-Size Sliding Window.

---

# Variable-Size Window — Recognition

Ask yourself:

1. Is the problem about a contiguous subarray or substring?
2. Do I need the longest or shortest window?
3. Does a condition determine when the window becomes invalid?
4. Can I shrink from the left until the condition is satisfied?

If yes, consider Variable-Size Sliding Window.

---

# Common Mistakes

- Recalculating the entire window after every movement.
- Forgetting to remove the outgoing element.
- Forgetting to add the incoming element.
- Confusing subarray with subsequence.
- Updating the answer before the window is valid.
- Incorrectly moving `left`.
- Using Sliding Window when elements do not need to be contiguous.

---

# Sliding Window Problems — Roadmap

## Fixed Size

- [x] LC 643 — Maximum Average Subarray I
- [ ] LC 219 — Contains Duplicate II (HashSet Sliding Window approach)
- [ ] LC 1456 — Maximum Number of Vowels in a Substring of Given Length
- [ ] LC 567 — Permutation in String

## Variable Size

- [ ] LC 3 — Longest Substring Without Repeating Characters
- [ ] LC 209 — Minimum Size Subarray Sum
- [ ] LC 424 — Longest Repeating Character Replacement
- [ ] LC 76 — Minimum Window Substring

---

# Key Takeaways

- **Fixed window:** Window size remains constant.
- **Variable window:** Window size changes based on a condition.
- Sliding Window generally applies to **contiguous** elements.
- The goal is to reuse previous window information instead of recalculating.