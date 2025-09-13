# ✅ Product of Array Except Self

## 🚀 Problem Statement:

Given an integer array `nums` of length **n**, return an array `output` such that:

* `output[i]` is equal to the product of all the elements of `nums` except `nums[i]`.

### ⚠️ Constraints:

* Do **not use division**.
* Time complexity should be **O(n)**.
* Extra space complexity should be **O(1)** (ignoring the output array).

---

## ✅ Approach Overview:

We solve this using a two-pass prefix and suffix product strategy:

1. **First Pass (Prefix Products):**

   * Compute the product of all elements to the **left** of index `i` and store in `output[i]`.
2. **Second Pass (Suffix Products):**

   * Iterate from the end and multiply the **right side product** directly into `output[i]`.

This ensures the final `output[i] = prefix_product * suffix_product`.

---

## ✅ Time & Space Complexity:

| Complexity | Result                       |
| ---------- | ---------------------------- |
| Time       | O(n)                         |
| Space      | O(1) (ignoring output array) |

---

## ✅ Example:

**Input:**
`nums = [1, 2, 3, 4]`

**Output:**
`[24, 12, 8, 6]`

---

## ✅ Code Example:

```cpp
class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) {
        int n = nums.size();
        vector<int> output(n, 1);
        
        // Step 1: Prefix products
        int leftProduct = 1;
        for (int i = 0; i < n; i++) {
            output[i] = leftProduct;
            leftProduct *= nums[i];
        }
        
        // Step 2: Suffix products
        int rightProduct = 1;
        for (int i = n - 1; i >= 0; i--) {
            output[i] *= rightProduct;
            rightProduct *= nums[i];
        }
        
        return output;
    }
};
```

---

## ✅ Key Takeaways:

* No division used.
* Linear time solution with minimal extra space.
* Suitable for large input sizes.

