# LeetCode 169 - Majority Element

🔗 **Problem Link:** [LeetCode 169](https://leetcode.com/problems/majority-element)

---

## 🧠 Problem Statement

Given an array `nums` of size `n`, return the element that appears more than `n / 2` times.

---

## ✅ Approach: Boyer-Moore Voting Algorithm

We maintain:
- A `candidate` number
- A `count` tracker

### Logic:
- If `count == 0`, assign new candidate
- If current number == candidate → `count++`
- Else → `count--`
- At the end, the remaining candidate is the majority

---

## 👨‍💻 Java Code

```java
public class MajorityElement_169 {
    public int majorityElement(int[] nums) {
        int count = 0;
        int candidate = 0;

        for (int i = 0; i < nums.length; i++) {
            if (count == 0) {
                candidate = nums[i];
            }

            if (nums[i] == candidate) {
                count++;
            } else {
                count--;
            }
        }

        return candidate
