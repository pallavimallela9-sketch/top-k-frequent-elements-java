# Top K Frequent Elements

## LeetCode Problem

**Problem Number:** 347 - Top K Frequent Elements

## Problem Description

Given an integer array `nums` and an integer `k`, return the `k` most frequent elements.

## Example

### Input

```text
nums = [1, 1, 1, 2, 2, 3]
k = 2
```

### Output

```text
[1, 2]
```

## Approach

1. Use a HashMap to count the frequency of each number.
2. Use a PriorityQueue as a Min Heap.
3. Add each number to the heap.
4. If the heap size becomes greater than `k`, remove the least frequent element.
5. The remaining elements are the `k` most frequent elements.

## Concepts Used

* HashMap
* PriorityQueue
* Min Heap
* Frequency Counting
* Arrays

## Time Complexity

`O(n log k)`

## Space Complexity

`O(n)`

## Language

Java

## File Name

`TopKFrequentElements.java`

## Author

**M. Pallavi**
