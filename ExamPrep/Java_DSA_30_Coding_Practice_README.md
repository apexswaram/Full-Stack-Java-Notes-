# Java DSA -- 30 Coding Questions with Solutions

**Student practice workbook \| Java 17 \| Placement preparation**

This workbook contains 30 Java DSA coding problems. Questions **1--10
are the same core problems used in the Java DSA placement exam**, so
students can practise those first. Questions 11--30 extend the practice
to other frequently used placement patterns.

## How to use this workbook

1.  Read the problem and understand the input/output requirements.
2.  Try solving it yourself before opening the solution.
3.  Dry-run the algorithm with the sample input.
4.  Study the step-by-step logic and then the Java implementation.
5.  Test boundary cases, not just the sample.
6.  State the time and auxiliary-space complexity during interview
    practice.

**Java version:** Java 17\
**Program format:** Each solution is a standalone program using
`public class Main`. Compile and run one question at a time.

------------------------------------------------------------------------

# Part 1 -- Questions from the examination

## 1. Reverse an Array In-Place

**Difficulty:** Easy\
**Topics:** Arrays, two pointers

### Problem statement

Given an integer array, reverse its elements without creating another
array. Read `n`, followed by `n` integers, and print the reversed array
separated by spaces.

**Sample input**

``` text
5
10 20 30 40 50
```

**Expected output**

``` text
50 40 30 20 10
```

### Question explanation

The first element must become the last, the second must become the
second-last, and so on. The requirement "in-place" means we should
rearrange the original array rather than create a second array.

### Logic -- step by step

1.  Set `left` to index `0` and `right` to index `n - 1`.
2.  While `left` is smaller than `right`, store the left value
    temporarily.
3.  Copy the right value to the left position.
4.  Put the temporary value at the right position.
5.  Move `left` one step forward and `right` one step backward.
6.  Stop when the pointers meet or cross, then print the array.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int left = 0;
        int right = n - 1;

        while (left < right) {
            int temp = arr[left];
            arr[left] = arr[right];
            arr[right] = temp;

            left++;
            right--;
        }

        for (int value : arr) {
            System.out.print(value + " ");
        }
    }
}
```

### Code explanation

-   `left` and `right` identify the two positions to exchange.
-   `temp` prevents the left value from being lost during the swap.
-   Each loop iteration places two elements in their final positions.
-   The loop needs at most `n / 2` swaps.

**Complexity:** Time `O(n)`; auxiliary space `O(1)`.

**Try these cases:** one element; an even-length array; an odd-length
array; repeated values; negative values.

------------------------------------------------------------------------

## 2. Find the Second-Largest Distinct Element

**Difficulty:** Easy\
**Topics:** Arrays, tracking maximum values

### Problem statement

Find the second-largest **distinct** value in an integer array without
sorting. If the array contains fewer than two distinct values, print
`Not Found`.

**Sample input**

``` text
6
12 35 1 10 34 1
```

**Expected output**

``` text
34
```

### Question explanation

The largest value is `35`, so the next different value is `34`. If the
largest value occurs more than once, it must not be treated as the
second-largest distinct value.

### Logic -- step by step

1.  Keep two variables: `largest` and `secondLargest`.
2.  Initially, both are set to `Long.MIN_VALUE` to support negative
    values too.
3.  For each number:
    -   If it is greater than `largest`, move the old largest into
        `secondLargest`, then update `largest`.
    -   Otherwise, if it is smaller than `largest` but greater than
        `secondLargest`, update `secondLargest`.
4.  At the end, if `secondLargest` was never updated, print `Not Found`.
5.  Otherwise print `secondLargest`.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        long largest = Long.MIN_VALUE;
        long secondLargest = Long.MIN_VALUE;

        for (int i = 0; i < n; i++) {
            long value = sc.nextLong();

            if (value > largest) {
                secondLargest = largest;
                largest = value;
            } else if (value < largest && value > secondLargest) {
                secondLargest = value;
            }
        }

        if (secondLargest == Long.MIN_VALUE) {
            System.out.println("Not Found");
        } else {
            System.out.println(secondLargest);
        }
    }
}
```

### Code explanation

-   The first `if` handles a new maximum and shifts the previous maximum
    down.
-   The `else if` ignores duplicates of the maximum because it requires
    `value < largest`.
-   No sorting is needed, so only one pass through the array is
    performed.

**Complexity:** Time `O(n)`; auxiliary space `O(1)`.

**Try these cases:** `5 5 5`; `-5 -2 -9`; `Integer.MIN_VALUE` values; an
array with one element.

------------------------------------------------------------------------

## 3. Check Whether a String Is a Palindrome

**Difficulty:** Easy\
**Topics:** Strings, two pointers

### Problem statement

Read a string and determine whether it reads the same from left to right
and right to left. Do not use `StringBuilder.reverse()`. Print
`Palindrome` or `Not Palindrome`.

**Sample input**

``` text
madam
```

**Expected output**

``` text
Palindrome
```

### Question explanation

A palindrome has matching characters at mirrored positions. For example,
the first character must match the last, and the second must match the
second-last.

### Logic -- step by step

1.  Set `left = 0` and `right = length - 1`.
2.  Compare the characters at these positions.
3.  If they differ, the string is not a palindrome; stop.
4.  If they match, move both pointers towards the centre.
5.  If all pairs match, print `Palindrome`.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.nextLine();

        int left = 0;
        int right = s.length() - 1;
        boolean isPalindrome = true;

        while (left < right) {
            if (s.charAt(left) != s.charAt(right)) {
                isPalindrome = false;
                break;
            }
            left++;
            right--;
        }

        System.out.println(isPalindrome ? "Palindrome" : "Not Palindrome");
    }
}
```

### Code explanation

-   `charAt()` reads a character at a particular index.
-   The boolean variable records whether every compared pair matched.
-   A mismatch allows an immediate exit because the result is already
    known.

**Complexity:** Time `O(n)`; auxiliary space `O(1)`.

**Note:** This version is case-sensitive and treats spaces as
characters. For example, `Madam` is not considered equal to `madam`.

------------------------------------------------------------------------

## 4. Find the First Non-Repeating Character

**Difficulty:** Moderate\
**Topics:** Strings, HashMap, insertion order

### Problem statement

Find the first character in a string whose frequency is exactly one.
Print `Not Found` if every character repeats.

**Sample input**

``` text
swiss
```

**Expected output**

``` text
w
```

### Question explanation

In `swiss`, the frequencies are `s = 3`, `w = 1`, and `i = 1`. The first
character with frequency one is `w`, because it appears before `i` in
the original string.

### Logic -- step by step

1.  Create a `LinkedHashMap` to store each character and its frequency.
2.  Traverse the string and increase the frequency of each character.
3.  `LinkedHashMap` preserves the order in which characters were first
    inserted.
4.  Traverse the map entries in insertion order.
5.  Print the first character whose frequency is one.
6.  If none is found, print `Not Found`.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.nextLine();

        LinkedHashMap<Character, Integer> frequency = new LinkedHashMap<>();

        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            frequency.put(ch, frequency.getOrDefault(ch, 0) + 1);
        }

        boolean found = false;

        for (Map.Entry<Character, Integer> entry : frequency.entrySet()) {
            if (entry.getValue() == 1) {
                System.out.println(entry.getKey());
                found = true;
                break;
            }
        }

        if (!found) {
            System.out.println("Not Found");
        }
    }
}
```

### Code explanation

-   `getOrDefault(ch, 0)` returns the existing count or zero if the
    character is new.
-   `put()` stores the updated frequency.
-   `LinkedHashMap` is useful because the first occurrence order
    matters.
-   The second traversal locates the first entry with count one.

**Complexity:** Expected time `O(n)`; space `O(k)`, where `k` is the
number of distinct characters.

------------------------------------------------------------------------

## 5. Check Balanced Parentheses

**Difficulty:** Moderate\
**Topics:** Stack, strings

### Problem statement

Given an expression containing `(`, `)`, `{`, `}`, `[` and `]`, check
whether all brackets are correctly balanced and nested. Print `Balanced`
or `Not Balanced`.

**Sample input**

``` text
{[()]}
```

**Expected output**

``` text
Balanced
```

**Another example**

``` text
{[(])}
```

**Expected output**

``` text
Not Balanced
```

### Question explanation

Every opening bracket must have a matching closing bracket of the same
type. The most recently opened bracket must close first. This is exactly
the Last In, First Out behaviour of a stack.

### Logic -- step by step

1.  Create an empty stack of characters.
2.  Scan the expression from left to right.
3.  Push every opening bracket onto the stack.
4.  When a closing bracket appears:
    -   If the stack is empty, the expression is invalid.
    -   Otherwise pop the top and check whether the pair matches.
5.  After scanning, the expression is balanced only if the stack is
    empty.

### Full Java code

``` java
import java.util.*;

public class Main {
    static boolean isMatching(char open, char close) {
        return (open == '(' && close == ')')
            || (open == '{' && close == '}')
            || (open == '[' && close == ']');
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String expression = sc.nextLine();

        Deque<Character> stack = new ArrayDeque<>();
        boolean balanced = true;

        for (int i = 0; i < expression.length(); i++) {
            char ch = expression.charAt(i);

            if (ch == '(' || ch == '{' || ch == '[') {
                stack.push(ch);
            } else if (ch == ')' || ch == '}' || ch == ']') {
                if (stack.isEmpty() || !isMatching(stack.pop(), ch)) {
                    balanced = false;
                    break;
                }
            }
        }

        if (!stack.isEmpty()) {
            balanced = false;
        }

        System.out.println(balanced ? "Balanced" : "Not Balanced");
    }
}
```

### Code explanation

-   `ArrayDeque` is used as a stack with `push`, `pop`, and `isEmpty`.
-   `isMatching()` checks the three valid bracket pairs.
-   A closing bracket with no opening bracket, or with the wrong opening
    bracket, makes the expression invalid.
-   Leftover opening brackets also make it invalid.

**Complexity:** Time `O(n)`; auxiliary space `O(n)`.

------------------------------------------------------------------------

## 6. Find the Missing Number from 1 to N

**Difficulty:** Easy to Moderate\
**Topics:** Arrays, arithmetic, overflow handling

### Problem statement

An array contains `n - 1` distinct integers from the range `1` to `n`.
Exactly one number is missing. Find it.

**Sample input**

``` text
5
1 2 4 5
```

**Expected output**

``` text
3
```

### Question explanation

The complete range should contain `1, 2, 3, 4, 5`. Since `3` is absent,
it is the missing number. We can compare the expected sum of the
complete range with the sum of the supplied values.

### Logic -- step by step

1.  Read `n`.
2.  Calculate the expected sum using `n * (n + 1) / 2`.
3.  Read the `n - 1` values and calculate their sum.
4.  Subtract the actual sum from the expected sum.
5.  Print the difference.
6.  Use `long` so the sum does not overflow an `int` for larger input
    values.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        long expectedSum = (long) n * (n + 1) / 2;
        long actualSum = 0;

        for (int i = 0; i < n - 1; i++) {
            actualSum += sc.nextLong();
        }

        System.out.println(expectedSum - actualSum);
    }
}
```

### Code explanation

-   Casting `n` to `long` before multiplication helps prevent integer
    overflow.
-   The loop reads exactly `n - 1` values.
-   The difference between the complete-range sum and the input sum is
    the missing value.

**Complexity:** Time `O(n)`; auxiliary space `O(1)`.

**Assumption:** Input values are distinct and exactly one value from `1`
through `n` is missing.

------------------------------------------------------------------------

## 7. Maximum Subarray Sum -- Kadane's Algorithm

**Difficulty:** Moderate\
**Topics:** Arrays, dynamic programming pattern

### Problem statement

Find the maximum possible sum of a non-empty contiguous subarray.

**Sample input**

``` text
9
-2 1 -3 4 -1 2 1 -5 4
```

**Expected output**

``` text
6
```

The subarray `[4, -1, 2, 1]` has sum `6`.

### Question explanation

A subarray must contain consecutive elements. We need the largest sum
among all such possible subarrays. Checking every subarray would be
slower; Kadane's algorithm solves it in one pass.

### Logic -- step by step

1.  Initialize `currentSum` and `maxSum` with the first array element.
2.  For each next element, decide whether:
    -   to start a new subarray at this element, or
    -   to extend the previous subarray.
3.  Set `currentSum` to the larger of those two choices.
4.  Update `maxSum` whenever `currentSum` becomes larger.
5.  Print `maxSum`.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        long currentSum = arr[0];
        long maxSum = arr[0];

        for (int i = 1; i < n; i++) {
            currentSum = Math.max(arr[i], currentSum + arr[i]);
            maxSum = Math.max(maxSum, currentSum);
        }

        System.out.println(maxSum);
    }
}
```

### Code explanation

-   `Math.max(arr[i], currentSum + arr[i])` compares starting fresh with
    extending the current subarray.
-   `maxSum` stores the best sum seen anywhere so far.
-   Initializing from `arr[0]` ensures all-negative arrays are handled
    correctly.

**Complexity:** Time `O(n)`; auxiliary space `O(1)` excluding the input
array.

------------------------------------------------------------------------

## 8. Detect a Cycle in a Linked List

**Difficulty:** Moderate\
**Topics:** Linked Lists, fast and slow pointers

### Problem statement

Create a singly linked list from `n` values. The input also gives a
zero-based position `pos`. If `pos` is `-1`, the list has no cycle.
Otherwise, connect the last node to the node at index `pos`. Detect
whether the resulting linked list contains a cycle.

**Input format** - First line: `n` - Second line: `n` node values -
Third line: `pos`

**Sample input**

``` text
4
1 2 3 4
1
```

**Expected output**

``` text
Cycle Detected
```

### Question explanation

In this sample, the last node points back to the node at index `1`,
creating a loop. Floyd's Cycle Detection algorithm uses two pointers
moving at different speeds. If a cycle exists, they eventually meet.

### Logic -- step by step

1.  Create all nodes and connect them in normal linked-list order.
2.  Remember the node at index `pos`.
3.  If `pos` is not `-1`, connect the last node to that remembered node.
4.  Set `slow` and `fast` to the head.
5.  Move `slow` by one node and `fast` by two nodes.
6.  If they meet, a cycle exists.
7.  If `fast` or `fast.next` becomes `null`, no cycle exists.

### Full Java code

``` java
import java.util.*;

public class Main {
    static class ListNode {
        int val;
        ListNode next;

        ListNode(int val) {
            this.val = val;
        }
    }

    static boolean hasCycle(ListNode head) {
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
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        ListNode head = null;
        ListNode tail = null;
        ListNode cycleNode = null;

        for (int i = 0; i < n; i++) {
            ListNode node = new ListNode(sc.nextInt());

            if (head == null) {
                head = node;
            } else {
                tail.next = node;
            }

            tail = node;
            if (i == 0) {
                cycleNode = node;
            }
        }

        int pos = sc.nextInt();

        if (pos >= 0) {
            ListNode target = head;
            for (int i = 0; i < pos && target != null; i++) {
                target = target.next;
            }

            if (target != null && tail != null) {
                tail.next = target;
            }
        }

        System.out.println(hasCycle(head) ? "Cycle Detected" : "No Cycle");
    }
}
```

### Code explanation

-   `ListNode` stores a value and a reference to the next node.
-   The input-building section creates the list and optionally links the
    tail back to an earlier node.
-   `slow` moves one step; `fast` moves two steps.
-   The identity comparison `slow == fast` checks whether both
    references point to the same node.

**Complexity:** Detection time `O(n)`; auxiliary space `O(1)` for the
detection algorithm. List construction uses `O(n)` space.

------------------------------------------------------------------------

## 9. Find the Kth Largest Element Using a PriorityQueue

**Difficulty:** Moderate\
**Topics:** Heap, PriorityQueue

### Problem statement

Given an unsorted array and an integer `k`, find the kth largest
element. In this problem, duplicates count as separate elements.

**Sample input**

``` text
6
3 2 1 5 6 4
2
```

**Expected output**

``` text
5
```

### Question explanation

When sorted in descending order, the values are `6, 5, 4, 3, 2, 1`. The
second-largest element is `5`. We can avoid fully sorting the array by
keeping only the `k` largest values in a min-heap.

### Logic -- step by step

1.  Create a min-heap using Java's `PriorityQueue`.
2.  Insert each array value into the heap.
3.  If the heap size becomes greater than `k`, remove its smallest
    value.
4.  After processing all values, the heap contains the `k` largest
    values.
5.  The smallest value among those `k` values is at the heap root.
6.  Print the root. Validate that `k` is between `1` and `n`.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int k = sc.nextInt();

        if (k < 1 || k > n) {
            System.out.println("Invalid k");
            return;
        }

        PriorityQueue<Integer> minHeap = new PriorityQueue<>();

        for (int value : arr) {
            minHeap.offer(value);

            if (minHeap.size() > k) {
                minHeap.poll();
            }
        }

        System.out.println(minHeap.peek());
    }
}
```

### Code explanation

-   Java's default `PriorityQueue<Integer>` is a min-heap.
-   `offer()` inserts an element.
-   `poll()` removes the smallest element.
-   Keeping the heap size at `k` discards values that cannot be among
    the `k` largest.

**Complexity:** Time `O(n log k)`; auxiliary space `O(k)`.

------------------------------------------------------------------------

## 10. Longest Substring Without Repeating Characters

**Difficulty:** Moderate to Hard\
**Topics:** Strings, sliding window, HashMap

### Problem statement

Find the length of the longest substring that contains no repeated
characters.

**Sample input**

``` text
abcabcbb
```

**Expected output**

``` text
3
```

One longest substring is `abc`.

### Question explanation

A substring is a continuous part of a string. We need the maximum length
of a continuous window in which each character appears only once.

### Logic -- step by step

1.  Use `left` to mark the beginning of the current window.
2.  Use a `HashMap` to store the most recent index of each character.
3.  Move `right` through the string one character at a time.
4.  If the current character was seen inside the current window, move
    `left` to one position after its previous index.
5.  Update the character's most recent index.
6.  Calculate the current window length and update the maximum.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.nextLine();

        Map<Character, Integer> lastSeen = new HashMap<>();
        int left = 0;
        int maxLength = 0;

        for (int right = 0; right < s.length(); right++) {
            char ch = s.charAt(right);

            if (lastSeen.containsKey(ch)) {
                left = Math.max(left, lastSeen.get(ch) + 1);
            }

            lastSeen.put(ch, right);
            maxLength = Math.max(maxLength, right - left + 1);
        }

        System.out.println(maxLength);
    }
}
```

### Code explanation

-   `lastSeen` records the latest index of each character.
-   `Math.max()` prevents `left` from moving backwards.
-   `right - left + 1` is the current window length.
-   Each character is processed once, with expected constant-time map
    operations.

**Complexity:** Expected time `O(n)`; space
`O(min(n, character-set size))`.

------------------------------------------------------------------------

# Part 2 -- Additional placement practice

## 11. Two Sum

**Difficulty:** Easy to Moderate\
**Topics:** Arrays, HashMap

### Problem statement

Given an array and a target value, return the indices of two different
elements whose sum equals the target. Assume exactly one valid pair
exists. Print the two indices.

**Sample input**

``` text
4
2 7 11 15
9
```

**Expected output**

``` text
0 1
```

### Question explanation

The values at indices `0` and `1` are `2` and `7`; their sum is `9`.
Checking every pair takes `O(n²)`. A HashMap lets us look for the
complement as we scan.

### Logic -- step by step

1.  Create a map from number to its index.
2.  For each element `x`, calculate `target - x`.
3.  If the complement is already in the map, print its index and the
    current index.
4.  Otherwise store `x` and its index.
5.  Do not store the current value before checking, so the same element
    cannot be used twice.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int target = sc.nextInt();
        Map<Integer, Integer> indexMap = new HashMap<>();

        for (int i = 0; i < n; i++) {
            int complement = target - arr[i];

            if (indexMap.containsKey(complement)) {
                System.out.println(indexMap.get(complement) + " " + i);
                return;
            }

            indexMap.put(arr[i], i);
        }

        System.out.println("No solution");
    }
}
```

### Code explanation

-   `complement` is the value needed to reach the target.
-   The map gives the earlier index of that value.
-   Returning immediately prevents printing more than one pair.

**Complexity:** Expected time `O(n)`; space `O(n)`.

------------------------------------------------------------------------

## 12. Move All Zeros to the End

**Difficulty:** Easy\
**Topics:** Arrays, two pointers

### Problem statement

Move all zeros in an array to the end while preserving the relative
order of non-zero elements. Modify the array in place.

**Sample input**

``` text
6
0 1 0 3 12 0
```

**Expected output**

``` text
1 3 12 0 0 0
```

### Question explanation

Non-zero elements must retain their original order: `1`, `3`, and `12`.
The zeros are collected at the end. A write pointer identifies where the
next non-zero value belongs.

### Logic -- step by step

1.  Set `write = 0`.
2.  Scan each array value.
3.  When a value is non-zero, write it at `arr[write]` and increment
    `write`.
4.  After scanning, fill every position from `write` to the end with
    zero.
5.  Print the array.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int write = 0;

        for (int value : arr) {
            if (value != 0) {
                arr[write++] = value;
            }
        }

        while (write < n) {
            arr[write++] = 0;
        }

        for (int value : arr) {
            System.out.print(value + " ");
        }
    }
}
```

### Code explanation

-   The first loop copies non-zero values towards the beginning.
-   The second loop fills the remaining positions with zero.
-   The relative order of non-zero values is preserved.

**Complexity:** Time `O(n)`; auxiliary space `O(1)`.

------------------------------------------------------------------------

## 13. Merge Two Sorted Arrays

**Difficulty:** Easy to Moderate\
**Topics:** Arrays, two pointers

### Problem statement

Given two arrays sorted in ascending order, merge them into one sorted
array and print the result.

**Sample input**

``` text
3
1 3 5
3
2 4 6
```

**Expected output**

``` text
1 2 3 4 5 6
```

### Question explanation

Both arrays are already sorted. Compare the current unused value in each
array and copy the smaller one into the result. Once one array is
exhausted, copy the remaining values from the other.

### Logic -- step by step

1.  Create a result array of size `n + m`.
2.  Keep pointers `i` and `j` for the two input arrays.
3.  Compare `a[i]` and `b[j]`; copy the smaller value.
4.  Advance the pointer of the array from which the value was copied.
5.  Copy any remaining elements from either array.
6.  Print the merged array.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] a = new int[n];
        for (int i = 0; i < n; i++) a[i] = sc.nextInt();

        int m = sc.nextInt();
        int[] b = new int[m];
        for (int i = 0; i < m; i++) b[i] = sc.nextInt();

        int[] result = new int[n + m];
        int i = 0, j = 0, k = 0;

        while (i < n && j < m) {
            if (a[i] <= b[j]) {
                result[k++] = a[i++];
            } else {
                result[k++] = b[j++];
            }
        }

        while (i < n) result[k++] = a[i++];
        while (j < m) result[k++] = b[j++];

        for (int value : result) {
            System.out.print(value + " ");
        }
    }
}
```

### Code explanation

-   `i` and `j` track the next available values.
-   `k` tracks the next result position.
-   The remaining loops handle the case where one input finishes first.

**Complexity:** Time `O(n + m)`; extra space `O(n + m)`.

------------------------------------------------------------------------

## 14. Binary Search

**Difficulty:** Easy\
**Topics:** Searching, sorted arrays

### Problem statement

Given a sorted array and a target value, find its index using iterative
Binary Search. Print `-1` if the target is absent.

**Sample input**

``` text
5
10 20 30 40 50
40
```

**Expected output**

``` text
3
```

### Question explanation

Binary Search repeatedly halves the search range. It works only when the
array is sorted according to the searched order.

### Logic -- step by step

1.  Set `low = 0` and `high = n - 1`.
2.  Calculate the middle index using `low + (high - low) / 2`.
3.  If the middle value equals the target, return the middle index.
4.  If the target is smaller, search the left half.
5.  Otherwise search the right half.
6.  If `low` becomes greater than `high`, the target is absent.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) arr[i] = sc.nextInt();

        int target = sc.nextInt();
        int low = 0, high = n - 1;
        int answer = -1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (arr[mid] == target) {
                answer = mid;
                break;
            } else if (arr[mid] < target) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        System.out.println(answer);
    }
}
```

### Code explanation

-   `mid` identifies the middle of the current search interval.
-   Each comparison discards half of the remaining interval.
-   The safer midpoint formula avoids possible overflow from adding
    `low + high`.

**Complexity:** Time `O(log n)`; auxiliary space `O(1)`.

------------------------------------------------------------------------

## 15. Find the First and Last Position of a Target

**Difficulty:** Moderate\
**Topics:** Binary Search, arrays

### Problem statement

Given a sorted array that may contain duplicates, find the first and
last index of a target. Print `-1 -1` if it is absent.

**Sample input**

``` text
7
1 2 2 2 3 4 5
2
```

**Expected output**

``` text
1 3
```

### Question explanation

A normal Binary Search may find any occurrence of the target. To find
the first position, continue searching left after a match. To find the
last position, continue searching right.

### Logic -- step by step

1.  Write a helper method that performs Binary Search.
2.  When a match is found, save its index.
3.  For the first occurrence, move `high` left.
4.  For the last occurrence, move `low` right.
5.  Run the helper twice and print both results.

### Full Java code

``` java
import java.util.*;

public class Main {
    static int findPosition(int[] arr, int target, boolean findFirst) {
        int low = 0, high = arr.length - 1;
        int answer = -1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (arr[mid] == target) {
                answer = mid;

                if (findFirst) {
                    high = mid - 1;
                } else {
                    low = mid + 1;
                }
            } else if (arr[mid] < target) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return answer;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) arr[i] = sc.nextInt();

        int target = sc.nextInt();

        int first = findPosition(arr, target, true);
        int last = findPosition(arr, target, false);

        System.out.println(first + " " + last);
    }
}
```

### Code explanation

-   The helper method uses a boolean to choose which boundary to find.
-   It records a match but continues searching for an earlier or later
    match.
-   Two Binary Searches still take logarithmic time.

**Complexity:** Time `O(log n)`; auxiliary space `O(1)`.

------------------------------------------------------------------------

## 16. Rotate an Array to the Right by K Positions

**Difficulty:** Moderate\
**Topics:** Arrays, reversal technique

### Problem statement

Rotate an array to the right by `k` positions. If `k` is greater than
the array length, handle it using modulo.

**Sample input**

``` text
5
1 2 3 4 5
2
```

**Expected output**

``` text
4 5 1 2 3
```

### Question explanation

A right rotation by two positions moves the last two values to the
beginning. The reversal technique performs this in place without an
additional array.

### Logic -- step by step

1.  If the array is empty, handle it separately.
2.  Normalize `k` using `k % n`.
3.  Reverse the entire array.
4.  Reverse the first `k` elements.
5.  Reverse the remaining `n - k` elements.
6.  Print the result.

### Full Java code

``` java
import java.util.*;

public class Main {
    static void reverse(int[] arr, int left, int right) {
        while (left < right) {
            int temp = arr[left];
            arr[left] = arr[right];
            arr[right] = temp;
            left++;
            right--;
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) arr[i] = sc.nextInt();

        int k = sc.nextInt();

        if (n > 0) {
            k = k % n;

            reverse(arr, 0, n - 1);
            reverse(arr, 0, k - 1);
            reverse(arr, k, n - 1);
        }

        for (int value : arr) {
            System.out.print(value + " ");
        }
    }
}
```

### Code explanation

-   The `reverse()` method swaps values inside a selected range.
-   Reversing the full array puts the final `k` values at the front, in
    reverse order.
-   Reversing each section restores the internal order.

**Complexity:** Time `O(n)`; auxiliary space `O(1)`.

------------------------------------------------------------------------

## 17. Find the Majority Element

**Difficulty:** Moderate\
**Topics:** Arrays, Boyer-Moore Voting Algorithm

### Problem statement

Find the element that appears more than `n / 2` times. If no such
element exists, print `Not Found`.

**Sample input**

``` text
7
2 2 1 1 1 2 2
```

**Expected output**

``` text
2
```

### Question explanation

A majority element appears more than half the time. Boyer-Moore Voting
finds a candidate in one pass, but a second pass is required to verify
that the candidate really has a majority.

### Logic -- step by step

1.  Set `candidate` and `count`.
2.  If `count` is zero, choose the current value as the candidate.
3.  If the current value equals the candidate, increment the count;
    otherwise decrement it.
4.  Count the candidate's occurrences in a second pass.
5.  Print it only if its count is greater than `n / 2`.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) arr[i] = sc.nextInt();

        int candidate = 0;
        int count = 0;

        for (int value : arr) {
            if (count == 0) {
                candidate = value;
            }

            if (value == candidate) {
                count++;
            } else {
                count--;
            }
        }

        int frequency = 0;
        for (int value : arr) {
            if (value == candidate) frequency++;
        }

        if (frequency > n / 2) {
            System.out.println(candidate);
        } else {
            System.out.println("Not Found");
        }
    }
}
```

### Code explanation

-   The voting phase cancels different values against one another.
-   A true majority cannot be completely cancelled.
-   Verification is essential because a majority element is not
    guaranteed by the input.

**Complexity:** Time `O(n)`; auxiliary space `O(1)`.

------------------------------------------------------------------------

## 18. Product of Array Except Self

**Difficulty:** Moderate\
**Topics:** Arrays, prefix and suffix products

### Problem statement

For each index, calculate the product of all array elements except the
element at that index. Do not use division.

**Sample input**

``` text
4
1 2 3 4
```

**Expected output**

``` text
24 12 8 6
```

### Question explanation

For index `1`, the product is `1 × 3 × 4 = 12`. Prefix products and
suffix products let us calculate each answer without division.

### Logic -- step by step

1.  Create an output array.
2.  Traverse from left to right, storing the product of all values
    before each index.
3.  Traverse from right to left while maintaining the product of all
    values after each index.
4.  Multiply the stored prefix product by the current suffix product.
5.  Print the output array.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        long[] arr = new long[n];

        for (int i = 0; i < n; i++) arr[i] = sc.nextLong();

        long[] result = new long[n];
        long prefix = 1;

        for (int i = 0; i < n; i++) {
            result[i] = prefix;
            prefix *= arr[i];
        }

        long suffix = 1;

        for (int i = n - 1; i >= 0; i--) {
            result[i] *= suffix;
            suffix *= arr[i];
        }

        for (long value : result) {
            System.out.print(value + " ");
        }
    }
}
```

### Code explanation

-   The first pass stores products strictly to the left of each index.
-   The second pass multiplies by products strictly to the right.
-   No division is used, so zero values are handled naturally.

**Complexity:** Time `O(n)`; auxiliary space `O(1)` excluding the output
array. Use sufficiently wide numeric types and consider overflow
constraints.

------------------------------------------------------------------------

## 19. Remove Duplicates from a Sorted Array

**Difficulty:** Easy to Moderate\
**Topics:** Arrays, two pointers

### Problem statement

Given a sorted integer array, remove duplicates in place so each
distinct value appears once. Print the number of unique values and then
the unique prefix of the array.

**Sample input**

``` text
8
1 1 2 2 2 3 4 4
```

**Expected output**

``` text
4
1 2 3 4
```

### Question explanation

Since the array is sorted, duplicate values appear next to each other. A
pointer can mark where the next new distinct value should be written.

### Logic -- step by step

1.  If the array is empty, print zero.
2.  Set `write = 1`, because the first element is already unique.
3.  Scan from index `1`.
4.  When the current value differs from the previous value, write it at
    `arr[write]`.
5.  Increment `write`.
6.  The first `write` positions contain the unique values.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) arr[i] = sc.nextInt();

        if (n == 0) {
            System.out.println(0);
            return;
        }

        int write = 1;

        for (int read = 1; read < n; read++) {
            if (arr[read] != arr[read - 1]) {
                arr[write] = arr[read];
                write++;
            }
        }

        System.out.println(write);
        for (int i = 0; i < write; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}
```

### Code explanation

-   `read` scans the original sorted sequence.
-   `write` marks the next position for a distinct value.
-   The method modifies the input array and uses no extra collection.

**Complexity:** Time `O(n)`; auxiliary space `O(1)`.

------------------------------------------------------------------------

## 20. Sort an Array Using Merge Sort

**Difficulty:** Moderate\
**Topics:** Sorting, divide and conquer, recursion

### Problem statement

Sort an integer array in ascending order using Merge Sort.

**Sample input**

``` text
6
38 27 43 3 9 82
```

**Expected output**

``` text
3 9 27 38 43 82
```

### Question explanation

Merge Sort divides the array into smaller halves until each part
contains one element. It then merges the sorted parts. A one-element
array is already sorted.

### Logic -- step by step

1.  Find the middle index.
2.  Recursively sort the left half.
3.  Recursively sort the right half.
4.  Merge both sorted halves into a temporary array in ascending order.
5.  Copy the merged values back to the original array.
6.  Continue until the entire array is sorted.

### Full Java code

``` java
import java.util.*;

public class Main {
    static void mergeSort(int[] arr, int left, int right) {
        if (left >= right) return;

        int mid = left + (right - left) / 2;

        mergeSort(arr, left, mid);
        mergeSort(arr, mid + 1, right);
        merge(arr, left, mid, right);
    }

    static void merge(int[] arr, int left, int mid, int right) {
        int[] temp = new int[right - left + 1];
        int i = left, j = mid + 1, k = 0;

        while (i <= mid && j <= right) {
            if (arr[i] <= arr[j]) {
                temp[k++] = arr[i++];
            } else {
                temp[k++] = arr[j++];
            }
        }

        while (i <= mid) temp[k++] = arr[i++];
        while (j <= right) temp[k++] = arr[j++];

        for (int x = 0; x < temp.length; x++) {
            arr[left + x] = temp[x];
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) arr[i] = sc.nextInt();

        mergeSort(arr, 0, n - 1);

        for (int value : arr) {
            System.out.print(value + " ");
        }
    }
}
```

### Code explanation

-   `mergeSort()` handles dividing the array.
-   `merge()` combines two already sorted ranges.
-   The temporary array stores the merged sequence before copying it
    back.

**Complexity:** Time `O(n log n)`; auxiliary space `O(n)`.

------------------------------------------------------------------------

## 21. Sort an Array Using Quick Sort

**Difficulty:** Moderate to Hard\
**Topics:** Sorting, partitioning, recursion

### Problem statement

Sort an integer array in ascending order using Quick Sort.

**Sample input**

``` text
6
10 7 8 9 1 5
```

**Expected output**

``` text
1 5 7 8 9 10
```

### Question explanation

Quick Sort selects a pivot and partitions the array so that smaller or
equal values are placed before the pivot and larger values after it. It
then recursively sorts the two partitions.

### Logic -- step by step

1.  Select the last element as the pivot.
2.  Use a pointer to track the boundary of values smaller than or equal
    to the pivot.
3.  Scan the range and move qualifying values to the left side.
4.  Put the pivot into its final position.
5.  Recursively sort the left and right partitions.
6.  Stop when a partition contains zero or one element.

### Full Java code

``` java
import java.util.*;

public class Main {
    static int partition(int[] arr, int low, int high) {
        int pivot = arr[high];
        int i = low - 1;

        for (int j = low; j < high; j++) {
            if (arr[j] <= pivot) {
                i++;
                int temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }
        }

        int temp = arr[i + 1];
        arr[i + 1] = arr[high];
        arr[high] = temp;

        return i + 1;
    }

    static void quickSort(int[] arr, int low, int high) {
        if (low < high) {
            int pivotIndex = partition(arr, low, high);
            quickSort(arr, low, pivotIndex - 1);
            quickSort(arr, pivotIndex + 1, high);
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) arr[i] = sc.nextInt();

        quickSort(arr, 0, n - 1);

        for (int value : arr) {
            System.out.print(value + " ");
        }
    }
}
```

### Code explanation

-   `partition()` places the pivot in its final sorted position.
-   The returned pivot index divides the two recursive ranges.
-   This simple last-element pivot can perform poorly on already sorted
    or adversarial inputs.

**Complexity:** Average time `O(n log n)`; worst-case time `O(n²)`.
Average recursion space `O(log n)`; worst-case `O(n)`.

------------------------------------------------------------------------

## 22. Reverse a Singly Linked List

**Difficulty:** Moderate\
**Topics:** Linked Lists, pointer manipulation

### Problem statement

Create a singly linked list from `n` integers, reverse the links
iteratively, and print the list.

**Sample input**

``` text
5
1 2 3 4 5
```

**Expected output**

``` text
5 4 3 2 1
```

### Question explanation

Reversing a linked list means changing each node's `next` reference so
it points to the previous node. We must preserve the next node before
changing the link.

### Logic -- step by step

1.  Set `prev = null` and `current = head`.
2.  Store `current.next` in `nextNode`.
3.  Point `current.next` to `prev`.
4.  Move `prev` to `current`.
5.  Move `current` to `nextNode`.
6.  Repeat until `current` becomes null.
7.  The new head is `prev`.

### Full Java code

``` java
import java.util.*;

public class Main {
    static class Node {
        int data;
        Node next;

        Node(int data) {
            this.data = data;
        }
    }

    static Node reverse(Node head) {
        Node prev = null;
        Node current = head;

        while (current != null) {
            Node nextNode = current.next;
            current.next = prev;
            prev = current;
            current = nextNode;
        }

        return prev;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();

        Node head = null, tail = null;

        for (int i = 0; i < n; i++) {
            Node node = new Node(sc.nextInt());

            if (head == null) head = node;
            else tail.next = node;

            tail = node;
        }

        head = reverse(head);

        Node current = head;
        while (current != null) {
            System.out.print(current.data + " ");
            current = current.next;
        }
    }
}
```

### Code explanation

-   `nextNode` saves the rest of the list before the current link is
    reversed.
-   `prev` becomes the new previous node at every step.
-   Returning `prev` gives the new head.

**Complexity:** Time `O(n)`; auxiliary space `O(1)`.

------------------------------------------------------------------------

## 23. Find the Middle of a Linked List

**Difficulty:** Easy to Moderate\
**Topics:** Linked Lists, fast and slow pointers

### Problem statement

Given a singly linked list, print its middle element. If the list has an
even number of nodes, print the second middle element.

**Sample input**

``` text
6
10 20 30 40 50 60
```

**Expected output**

``` text
40
```

### Question explanation

The slow pointer moves one node at a time, while the fast pointer moves
two. When the fast pointer reaches the end, the slow pointer is at the
middle.

### Logic -- step by step

1.  Set `slow` and `fast` to the head.
2.  While `fast` and `fast.next` exist, move `slow` one step.
3.  Move `fast` two steps.
4.  When the loop ends, `slow` points to the middle node.
5.  Print its value.

### Full Java code

``` java
import java.util.*;

public class Main {
    static class Node {
        int data;
        Node next;

        Node(int data) {
            this.data = data;
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();

        Node head = null, tail = null;

        for (int i = 0; i < n; i++) {
            Node node = new Node(sc.nextInt());
            if (head == null) head = node;
            else tail.next = node;
            tail = node;
        }

        if (head == null) {
            System.out.println("Empty");
            return;
        }

        Node slow = head;
        Node fast = head;

        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }

        System.out.println(slow.data);
    }
}
```

### Code explanation

-   The two pointers move at different speeds.
-   For an even-length list, this loop condition makes `slow` reach the
    second middle node.
-   No length calculation or second traversal is needed.

**Complexity:** Time `O(n)`; auxiliary space `O(1)`.

------------------------------------------------------------------------

## 24. Implement a Queue Using Two Stacks

**Difficulty:** Moderate\
**Topics:** Stack, Queue, design

### Problem statement

Implement a queue using two stacks. Support the operations `ENQUEUE x`,
`DEQUEUE`, and `PEEK`. Print the result of each `DEQUEUE` and `PEEK`.
Print `Empty` when an operation is attempted on an empty queue.

**Sample input**

``` text
6
ENQUEUE 10
ENQUEUE 20
PEEK
DEQUEUE
DEQUEUE
DEQUEUE
```

**Expected output**

``` text
10
10
20
Empty
```

### Question explanation

A queue removes the oldest inserted element, while a stack removes the
newest. Two stacks can reverse the order twice: one stack receives new
values, and the other provides the oldest value first.

### Logic -- step by step

1.  Use `inStack` for incoming elements and `outStack` for outgoing
    elements.
2.  For enqueue, push the value into `inStack`.
3.  For dequeue or peek, if `outStack` is empty, transfer every item
    from `inStack` to `outStack`.
4.  The top of `outStack` is now the oldest queue element.
5.  Pop it for dequeue; only read it for peek.

### Full Java code

``` java
import java.util.*;

public class Main {
    static class MyQueue {
        Deque<Integer> inStack = new ArrayDeque<>();
        Deque<Integer> outStack = new ArrayDeque<>();

        void enqueue(int value) {
            inStack.push(value);
        }

        void transferIfNeeded() {
            if (outStack.isEmpty()) {
                while (!inStack.isEmpty()) {
                    outStack.push(inStack.pop());
                }
            }
        }

        String dequeue() {
            transferIfNeeded();
            return outStack.isEmpty() ? "Empty" : String.valueOf(outStack.pop());
        }

        String peek() {
            transferIfNeeded();
            return outStack.isEmpty() ? "Empty" : String.valueOf(outStack.peek());
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int q = Integer.parseInt(sc.nextLine());

        MyQueue queue = new MyQueue();

        for (int i = 0; i < q; i++) {
            String line = sc.nextLine();
            String[] parts = line.split(" ");

            switch (parts[0]) {
                case "ENQUEUE":
                    queue.enqueue(Integer.parseInt(parts[1]));
                    break;
                case "DEQUEUE":
                    System.out.println(queue.dequeue());
                    break;
                case "PEEK":
                    System.out.println(queue.peek());
                    break;
            }
        }
    }
}
```

### Code explanation

-   `inStack` reverses the insertion order when transferred.
-   `outStack` then exposes the oldest item at its top.
-   Each element moves from one stack to the other at most once, giving
    amortized constant time per operation.

**Complexity:** Amortized time `O(1)` per operation; space `O(n)`.

------------------------------------------------------------------------

## 25. Next Greater Element

**Difficulty:** Moderate\
**Topics:** Stack, arrays, monotonic stack

### Problem statement

For each element in an array, find the first greater element to its
right. If no greater element exists, print `-1` for that position.

**Sample input**

``` text
4
4 5 2 25
```

**Expected output**

``` text
5 25 25 -1
```

### Question explanation

For `4`, the next greater value is `5`. For `5`, it is `25`. For `2`, it
is `25`. No value appears to the right of `25`, so its answer is `-1`.

### Logic -- step by step

1.  Create an answer array and an empty stack of indices.
2.  Traverse the array from right to left.
3.  While the stack is not empty and its top value is less than or equal
    to the current value, pop it.
4.  If the stack is empty, answer is `-1`; otherwise the top value is
    the next greater element.
5.  Push the current index.
6.  Print the answer array.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        int[] answer = new int[n];

        for (int i = 0; i < n; i++) arr[i] = sc.nextInt();

        Deque<Integer> stack = new ArrayDeque<>();

        for (int i = n - 1; i >= 0; i--) {
            while (!stack.isEmpty() && arr[stack.peek()] <= arr[i]) {
                stack.pop();
            }

            answer[i] = stack.isEmpty() ? -1 : arr[stack.peek()];
            stack.push(i);
        }

        for (int value : answer) {
            System.out.print(value + " ");
        }
    }
}
```

### Code explanation

-   The stack stores indices of possible next-greater candidates.
-   Values that are not greater than the current value can never be the
    answer for it, so they are removed.
-   Each index is pushed and popped at most once.

**Complexity:** Time `O(n)`; auxiliary space `O(n)`.

------------------------------------------------------------------------

## 26. Implement a Binary Search Tree and Print Inorder Traversal

**Difficulty:** Moderate\
**Topics:** Trees, BST, recursion

### Problem statement

Insert the given integers into a Binary Search Tree and print its
inorder traversal.

**Sample input**

``` text
6
50 30 70 20 40 60
```

**Expected output**

``` text
20 30 40 50 60 70
```

### Question explanation

In a Binary Search Tree, smaller values are placed in the left subtree
and larger values in the right subtree. Inorder traversal visits left
subtree, node, then right subtree. Therefore, it prints distinct BST
keys in sorted order.

### Logic -- step by step

1.  Start with an empty root.
2.  Insert each value by comparing it with the current node.
3.  Move left for smaller values and right for larger values.
4.  Create a new node when an empty position is found.
5.  For inorder traversal, recursively visit left, print current, then
    visit right.

### Full Java code

``` java
import java.util.*;

public class Main {
    static class Node {
        int data;
        Node left, right;

        Node(int data) {
            this.data = data;
        }
    }

    static Node insert(Node root, int value) {
        if (root == null) return new Node(value);

        if (value < root.data) {
            root.left = insert(root.left, value);
        } else if (value > root.data) {
            root.right = insert(root.right, value);
        }

        return root;
    }

    static void inorder(Node root) {
        if (root == null) return;

        inorder(root.left);
        System.out.print(root.data + " ");
        inorder(root.right);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();

        Node root = null;

        for (int i = 0; i < n; i++) {
            root = insert(root, sc.nextInt());
        }

        inorder(root);
    }
}
```

### Code explanation

-   `insert()` recursively finds the correct empty position.
-   Equal values are ignored in this implementation.
-   `inorder()` visits nodes in sorted order for a BST with distinct
    keys.

**Complexity:** Average insertion `O(log n)` per value; worst-case
`O(n)` per value. Inorder traversal `O(n)`.

------------------------------------------------------------------------

## 27. Level Order Traversal of a Binary Tree

**Difficulty:** Moderate\
**Topics:** Trees, BFS, Queue

### Problem statement

Given a binary tree in level-order input format, where `-1` represents a
missing child, print its level-order traversal.

**Sample input**

``` text
7
1 2 3 4 5 -1 6
```

**Expected output**

``` text
1 2 3 4 5 6
```

### Question explanation

Level-order traversal visits the root first, then its children, then the
next level. A queue ensures that nodes are processed in the order they
are discovered.

### Logic -- step by step

1.  Read the number of input tokens and create the root.
2.  Use a queue to process each existing parent.
3.  Read the next two tokens as its left and right child.
4.  Add each non-null child to the queue.
5.  For traversal, start a queue with the root.
6.  Remove a node, print it, and add its non-null children.

### Full Java code

``` java
import java.util.*;

public class Main {
    static class Node {
        int data;
        Node left, right;

        Node(int data) {
            this.data = data;
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();

        if (n == 0) return;

        int first = sc.nextInt();
        if (first == -1) return;

        Node root = new Node(first);
        Queue<Node> buildQueue = new ArrayDeque<>();
        buildQueue.offer(root);

        int read = 1;

        while (!buildQueue.isEmpty() && read < n) {
            Node current = buildQueue.poll();

            int leftValue = sc.nextInt();
            read++;

            if (leftValue != -1) {
                current.left = new Node(leftValue);
                buildQueue.offer(current.left);
            }

            if (read < n) {
                int rightValue = sc.nextInt();
                read++;

                if (rightValue != -1) {
                    current.right = new Node(rightValue);
                    buildQueue.offer(current.right);
                }
            }
        }

        Queue<Node> queue = new ArrayDeque<>();
        queue.offer(root);

        while (!queue.isEmpty()) {
            Node current = queue.poll();
            System.out.print(current.data + " ");

            if (current.left != null) queue.offer(current.left);
            if (current.right != null) queue.offer(current.right);
        }
    }
}
```

### Code explanation

-   The first queue builds the tree from level-order tokens.
-   The second queue performs the level-order traversal.
-   `ArrayDeque` does not accept null elements, so missing children are
    represented by not creating a node.

**Complexity:** Time `O(n)`; auxiliary space `O(n)`.

------------------------------------------------------------------------

## 28. Number of Islands

**Difficulty:** Moderate to Hard\
**Topics:** Graphs, DFS, grid traversal

### Problem statement

Given a grid containing `1` for land and `0` for water, count the number
of islands. Cells are connected horizontally or vertically, not
diagonally.

**Sample input**

``` text
4 5
1 1 0 0 0
1 1 0 1 1
0 0 0 1 1
1 0 0 0 0
```

**Expected output**

``` text
3
```

### Question explanation

An island is a connected group of land cells. Each time we find an
unvisited land cell, we have found a new island. DFS visits every land
cell connected to it so that it is not counted again.

### Logic -- step by step

1.  Read the grid.
2.  Scan every cell.
3.  When a cell contains `1`, increment the island count.
4.  Run DFS from that cell.
5.  DFS marks the current cell as visited by changing it to `0`.
6.  Visit its four valid neighbours.
7.  Continue scanning until all cells have been considered.

### Full Java code

``` java
import java.util.*;

public class Main {
    static int rows, cols;
    static int[][] grid;

    static void dfs(int r, int c) {
        if (r < 0 || c < 0 || r >= rows || c >= cols) return;
        if (grid[r][c] == 0) return;

        grid[r][c] = 0;

        dfs(r + 1, c);
        dfs(r - 1, c);
        dfs(r, c + 1);
        dfs(r, c - 1);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        rows = sc.nextInt();
        cols = sc.nextInt();
        grid = new int[rows][cols];

        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                grid[i][j] = sc.nextInt();
            }
        }

        int islands = 0;

        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                if (grid[i][j] == 1) {
                    islands++;
                    dfs(i, j);
                }
            }
        }

        System.out.println(islands);
    }
}
```

### Code explanation

-   The boundary checks prevent accessing cells outside the grid.
-   Changing visited land to zero prevents repeated visits.
-   Each cell is visited at most once.

**Complexity:** Time `O(rows × cols)`; recursion space up to
`O(rows × cols)` in the worst case.

------------------------------------------------------------------------

## 29. Shortest Path in an Unweighted Graph Using BFS

**Difficulty:** Moderate to Hard\
**Topics:** Graphs, BFS, shortest path

### Problem statement

Given an undirected unweighted graph with vertices numbered from `0` to
`V - 1`, find the shortest distance in number of edges from a source
vertex to a destination vertex. Print `-1` if the destination is
unreachable.

**Input format** - First line: `V E` - Next `E` lines: an edge `u v` -
Last line: source and destination

**Sample input**

``` text
5 5
0 1
0 2
1 3
2 3
3 4
0 4
```

**Expected output**

``` text
3
```

### Question explanation

In an unweighted graph, every edge has equal cost. BFS explores vertices
in increasing order of distance from the source, so the first time the
destination is reached its distance is shortest.

### Logic -- step by step

1.  Build an adjacency list for the undirected graph.
2.  Initialize all distances to `-1`.
3.  Set the source distance to zero and add it to a queue.
4.  Remove a vertex from the queue.
5.  For each unvisited neighbour, set its distance to current distance
    plus one and add it to the queue.
6.  Print the destination distance.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int vertices = sc.nextInt();
        int edges = sc.nextInt();

        List<List<Integer>> graph = new ArrayList<>();

        for (int i = 0; i < vertices; i++) {
            graph.add(new ArrayList<>());
        }

        for (int i = 0; i < edges; i++) {
            int u = sc.nextInt();
            int v = sc.nextInt();

            graph.get(u).add(v);
            graph.get(v).add(u);
        }

        int source = sc.nextInt();
        int destination = sc.nextInt();

        int[] distance = new int[vertices];
        Arrays.fill(distance, -1);

        Queue<Integer> queue = new ArrayDeque<>();
        distance[source] = 0;
        queue.offer(source);

        while (!queue.isEmpty()) {
            int current = queue.poll();

            for (int neighbour : graph.get(current)) {
                if (distance[neighbour] == -1) {
                    distance[neighbour] = distance[current] + 1;
                    queue.offer(neighbour);
                }
            }
        }

        System.out.println(distance[destination]);
    }
}
```

### Code explanation

-   The adjacency list stores each vertex's neighbours.
-   `distance == -1` means a vertex has not been visited.
-   Marking the distance when adding a vertex prevents duplicate queue
    entries.
-   BFS guarantees shortest edge-count distance in an unweighted graph.

**Complexity:** Time `O(V + E)`; space `O(V + E)`.

------------------------------------------------------------------------

## 30. Climbing Stairs -- Dynamic Programming

**Difficulty:** Easy to Moderate\
**Topics:** Dynamic Programming, Fibonacci pattern

### Problem statement

You are climbing a staircase with `n` steps. Each time you can climb
either one step or two steps. Find the number of distinct ways to reach
the top.

**Sample input**

``` text
5
```

**Expected output**

``` text
8
```

### Question explanation

To reach step `n`, the final move must have come from either step
`n - 1` or step `n - 2`. Therefore, the number of ways to reach `n` is
the sum of the ways to reach those two previous steps.

### Logic -- step by step

1.  There is one way to reach step zero: do nothing.
2.  There is one way to reach step one.
3.  For each step from two through `n`, calculate
    `current = previousOne + previousTwo`.
4.  Shift the previous values forward.
5.  Print the final count.

### Full Java code

``` java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();

        if (n < 0) {
            System.out.println("Invalid input");
            return;
        }

        if (n <= 1) {
            System.out.println(1);
            return;
        }

        long previousTwo = 1;
        long previousOne = 1;

        for (int step = 2; step <= n; step++) {
            long current = previousOne + previousTwo;
            previousTwo = previousOne;
            previousOne = current;
        }

        System.out.println(previousOne);
    }
}
```

### Code explanation

-   `previousTwo` represents the number of ways for two steps before the
    current step.
-   `previousOne` represents the number of ways for the previous step.
-   Only two previous results are needed, so a full DP array is
    unnecessary.
-   `long` supports a larger range than `int`, but sufficiently large
    `n` can still overflow.

**Complexity:** Time `O(n)`; auxiliary space `O(1)`.

------------------------------------------------------------------------

# Final revision sheet

## Important DSA patterns to remember

  -----------------------------------------------------------------------
  Pattern                 What it helps solve     Questions
  ----------------------- ----------------------- -----------------------
  Two Pointers            Compare or process both 1, 3, 12, 13, 19
                          ends / maintain two     
                          positions               

  HashMap / HashSet       Frequency, lookup,      4, 11
                          complements             

  Stack                   Matching brackets, next 5, 25
                          greater element         

  Fast and Slow Pointers  Linked-list cycle and   8, 23
                          middle                  

  Sliding Window          Continuous substring or 10
                          subarray ranges         

  Binary Search           Search in sorted data   14, 15

  Prefix / Suffix         Combine information     18
                          from both sides         

  Divide and Conquer      Split, solve, and merge 20, 21

  BFS                     Level traversal and     27, 29
                          unweighted shortest     
                          paths                   

  DFS                     Explore connected       28
                          regions                 

  Dynamic Programming     Reuse results of        30
                          smaller subproblems     
  -----------------------------------------------------------------------

## Complexity quick reference

  Complexity     Typical example
  -------------- --------------------------------
  `O(1)`         Array index access
  `O(log n)`     Binary Search
  `O(n)`         Linear scan
  `O(n log n)`   Merge Sort
  `O(n²)`        Comparing every pair
  `O(V + E)`     BFS / DFS with adjacency lists

## Student self-checklist

-   [ ] I can explain the problem in my own words.
-   [ ] I can identify the correct data structure or algorithm.
-   [ ] I can dry-run the solution without executing it.
-   [ ] I can write the Java code independently.
-   [ ] I can handle empty, single-element, duplicate, negative, and
    boundary inputs where relevant.
-   [ ] I can explain time and space complexity.
-   [ ] I can solve the 10 examination questions without referring to
    the solutions.

**Practice advice:** First attempt all 30 questions independently. Then
compare your approach with the explanation and code. Do not memorize
code line by line; understand why each data structure, pointer, loop,
and condition is used.
