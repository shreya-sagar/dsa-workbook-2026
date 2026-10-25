# Binary Search

**Pattern:** Eliminate half the search space each iteration.

- **Time:** `O(log n)` | **Space:** `O(1)`
- **Mid:** `start + (end - start) / 2` (avoids overflow)

## 1. Classic Binary Search — LC 704
**Goal:** Find target; return `-1` if absent.

- Initialize: `start = 0`, `end = n - 1`
- Loop: `start <= end`
- Found → return `mid`
- `nums[mid] < target` → `start = mid + 1`
- `nums[mid] > target` → `end = mid - 1`
- Loop ends → return `-1`

## 2. Lower Bound — LC 35
**Goal:** First index where `nums[i] >= target`.

- `nums[mid] < target` → `start = mid + 1`
- Otherwise → `end = mid - 1`
- Return `start` (insertion index if absent).

## 3. First & Last Occurrence — LC 34
Run binary search twice.

- **First:** Found → save `mid`; `end = mid - 1`
- **Last:** Found → save `mid`; `start = mid + 1`
- Otherwise: use classic pointer rules.
- Initialize result to `-1`; return after loop.

## 4. First Bad Version — LC 278
**Pattern:** First-true / boundary search.

- Bad → `end = mid` (mid may be the answer).
- Good → `start = mid + 1`.
- Loop: `start < end`.
- Return `start` when pointers converge.

## 5. Find Minimum in Rotated Sorted Array — LC 153
**Goal:** Find minimum in a rotated, distinct sorted array.

- Loop: `start < end`
- `nums[mid] > nums[end]` → `start = mid + 1`
- Otherwise → `end = mid`
- Return `nums[start]`.
- **Why `end = mid`?** `mid` could be the minimum.

## 6. Search in Rotated Sorted Array — LC 33
**Goal:** Find target; return `-1` if absent.

1. If `nums[mid] == target` → return `mid`.
2. If `nums[start] <= nums[mid]`, **left half is sorted**:
    - Target in `[nums[start], nums[mid])` → `end = mid - 1`
    - Otherwise → `start = mid + 1`
3. Otherwise, **right half is sorted**:
    - Target in `(nums[mid], nums[end]]` → `start = mid + 1`
    - Otherwise → `end = mid - 1`

**Key insight:** Identify the sorted half, then check whether the target lies within it.

## Common Mistakes
- Incorrect midpoint formula.
- Moving the wrong pointer.
- Eliminating `mid` when it could still be the answer.
- Returning immediately when searching for a boundary.
- Forgetting the absent-target case.

## Mental Checklist
1. What is the search space?
2. What do `start` and `end` represent?
3. Which half can I eliminate?
4. Could `mid` still be the answer?
5. When does the loop stop, and what do I return?

**Problems covered:** LC 704, 35, 34, 278, 153, 33.