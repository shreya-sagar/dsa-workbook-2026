# Arrays — DSA Patterns

## 1. Contains Duplicate — LC 217

**Pattern:** HashSet — Duplicate Detection

**Problem:** Return `true` if any element appears more than once.

**Constraints:**
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

**Observations:**
- Array is not necessarily sorted.
- Negative numbers and zero are valid.
- We only need to detect existence, not count duplicates.
- We don't need to track indices.

**Key Idea:** A HashSet stores unique values. If insertion fails, the element already exists.

**Snippet:**
```java
if (!seen.add(num)) return true;
```

**Complexity:**
- Time: `O(n)` average
- Space: `O(n)`

---

## 2. Contains Duplicate II — LC 219

**Pattern:** HashMap — Last-Seen Index

**Problem:** Return `true` if two equal values occur at indices whose absolute difference is at most `k`.

**Constraints:**
- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `0 <= k <= 10^5`

**Observations:**
- Duplicate values alone are insufficient; index distance matters.
- Store the most recent index for each value.
- Traverse left to right, so `i - previousIndex` is non-negative.
- Update the index after checking the condition.

**Key Idea:** Track the latest occurrence of every number.

**Snippet:**
```java
Integer prev = lastSeen.get(nums[i]);

if (prev != null && i - prev <= k) {
    return true;
}

lastSeen.put(nums[i], i);
```

**Complexity:**
- Time: `O(n)` average
- Space: `O(n)`

---

## 3. Valid Anagram — LC 242

**Pattern:** Frequency Counting — Frequency Array

**Problem:** Return `true` if two strings contain exactly the same characters with identical frequencies.

**Constraints:**
- `1 <= s.length, t.length <= 5 * 10^4`
- Both strings contain lowercase English letters (`a-z`).

**Observations:**
- Character order does not matter.
- Character frequency must match.
- Alphabet is fixed and contains only 26 characters.
- An integer array is sufficient; HashMap is unnecessary.
- Different string lengths mean they cannot be anagrams.

**Key Idea:** Increment frequency for one string and decrement for the other.

**Snippets:**
```java
freq[s.charAt(i) - 'a']++;
freq[t.charAt(i) - 'a']--;
```

```java
if (count != 0) return false;
```

**Complexity:**
- Time: `O(n)`
- Space: `O(1)` — fixed 26 elements.

---

## 4. Maximum Average Subarray I — LC 643

**Pattern:** Sliding Window — Fixed Size

**Problem:** Find the maximum average of a contiguous subarray of length `k`.

**Constraints:**
- `1 <= k <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`

**Observations:**
- Subarray must be contiguous.
- Window size is fixed at `k`.
- Since `k` is constant, maximizing average means maximizing sum.
- Recalculate the window by removing the outgoing element and adding the incoming element.
- Do not recalculate the entire window sum.

**Key Idea:** Reuse the previous window sum.

**Snippet:**
```java
sum = sum - nums[i - k] + nums[i];
maxSum = Math.max(maxSum, sum);
```

**Return Average:**
```java
(double) maxSum / k
```

Cast before division to avoid integer division.

**Complexity:**
- Time: `O(n)`
- Space: `O(1)`

---

# Pattern Recognition

| Requirement | Pattern | Data Structure |
|---|---|---|
| Detect repeated values | Duplicate Detection | HashSet |
| Track previous occurrence index | Last-Seen Index | HashMap |
| Count arbitrary values | Frequency Counting | HashMap |
| Count characters in fixed alphabet | Frequency Counting | int array |
| Process contiguous subarray of fixed length | Fixed Sliding Window | Variables |

---

# Java Quick Reference

| Operation | Usage |
|---|---|
| Insert into Set | `set.add(value)` |
| Check existence | `set.contains(value)` |
| Get Map value | `map.get(key)` |
| Get value/default | `map.getOrDefault(key, 0)` |
| Insert/update Map | `map.put(key, value)` |
| Compare Maps | `map.equals(otherMap)` |

---

# Completed Problems

- [x] LC 217 — Contains Duplicate
- [x] LC 219 — Contains Duplicate II
- [x] LC 242 — Valid Anagram
- [x] LC 643 — Maximum Average Subarray I

**Next:** LC 349 — Intersection of Two Arrays