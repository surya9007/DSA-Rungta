# Sorting

## 0. Basics

### 0.1 Important terms
| Term | Meaning |
|------|---------|
| **In-place** | Uses only O(1) (or very small) extra memory. Sorting happens inside the same array. |
| **Stable** | Equal elements keep their original relative order. E.g. `(4a, 4b, 3)` → `(3, 4a, 4b)`, not `(3, 4b, 4a)`. |
| **Comparison-based** | Decides order only by comparing two elements. Lower bound for any such algorithm is Ω(n log n). |
| **Adaptive** | Becomes faster if the input is already (nearly) sorted. |
| **Inversion** | A pair `(i, j)` with `i < j` but `a[i] > a[j]`. A sorted array has 0 inversions; a reversed array has n(n−1)/2. |

---

# 1. Bubble Sort

## 1.1 Idea
Compare **neighbouring** elements; if `a[j] > a[j+1]` swap them. In one full pass the largest element keeps getting swapped forward, like a bubble rising in water, and lands at the end. After pass `i`, the last `i` elements are in their final place, so the next pass can be shorter.

**Optimization:** if a whole pass does zero swaps, the array is sorted, so stop (this makes the best case O(n)).

## 1.2 Steps
1. For `i = 0 … n−2` (number of passes).
2. For `j = 0 … n−2−i`: if `a[j] > a[j+1]`, swap.
3. If no swap happened in this pass, break.

## 1.3 Example
`{38, 12, 27, 43, 9, 31, 18}`

| Pass | Array after pass | Fixed at end |
|------|------------------|--------------|
| Start | 38 12 27 43 9 31 18 | – |
| 1 | 12 27 38 9 31 18 **43** | 43 |
| 2 | 12 27 9 31 18 **38 43** | 38 |
| 3 | 12 9 27 18 **31 38 43** | 31 |
| 4 | 9 12 18 **27 31 38 43** | 27 |
| 5 | 9 12 18 27 31 38 43 | no swap → stop |

## 1.4 Java Code
```java
import java.util.Arrays;

class BubbleSort {
    static void bubbleSort(int a[]) {
        int n = a.length;
        for (int i = 0; i < n - 1; i++) {
            boolean swapped = false;
            for (int j = 0; j < n - 1 - i; j++) {
                if (a[j] > a[j + 1]) {
                    int temp = a[j];
                    a[j] = a[j + 1];
                    a[j + 1] = temp;
                    swapped = true;
                }
            }
            if (!swapped) {   // already sorted
                break;
            }
        }
    }

    public static void main(String args[]) {
        int a[] = {38, 12, 27, 43, 9, 31, 18};
        bubbleSort(a);
        System.out.println(Arrays.toString(a));
    }
}
```

## 1.5 Time Complexity
One pass costs `n−1` comparisons and fixes one element, leaving a problem of size `n−1`:

```
T(n) = T(n − 1) + (n − 1),   T(1) = 0

T(n) = (n−1) + (n−2) + ... + 1 = n(n−1)/2 = O(n²)
```

| Case | Time | Reason |
|------|------|--------|
| Best | O(n) | sorted input, one pass, no swaps |
| Average | O(n²) | |
| Worst | O(n²) | reversed input; swaps = n(n−1)/2 |
| Space | O(1) | |

**Properties:** stable, in-place, adaptive (with the flag). Number of swaps = number of inversions.

---

# 2. Selection Sort

## 2.1 Idea
Split the array into a **sorted part** (left) and an **unsorted part** (right). In each step, **select** the smallest element of the unsorted part and swap it into the first position of the unsorted part. The sorted part grows by one each step.

## 2.2 Steps
1. For `i = 0 … n−2`: assume `min = i`.
2. Scan `j = i+1 … n−1`; if `a[j] < a[min]`, update `min = j`.
3. Swap `a[i]` and `a[min]`.

## 2.3 Example
`{38, 12, 27, 43, 9, 31, 18}`

## 2.4 Code
```java
class SelectionSortNRec {
    static void selectionSort(int a[]) {
        int n = a.length;
        for (int i = 0; i < n - 1; i++) {
            int min = i;
            for (int j = i + 1; j < n; j++) {
                if (a[j] < a[min]) {
                    min = j;
                }
            }
            // Swap minimum element
            int temp = a[i];
            a[i] = a[min];
            a[min] = temp;
        }
    }
    public static void main(String args[]){
        int a[] = {38, 12, 27, 43, 9, 31, 18};
        selectionSort(a);
        for (int x : a) {
            System.out.print(x + " ");
        }
    }
}
```

## 2.5 Time Complexity
Finding the minimum of `k` elements always needs `k−1` comparisons, whatever the data looks like. The recursive form of this algorithm gives the recurrence:

```
T(n) = T(n − 1) + (n − 1),   T(1) = 0
     = (n−1) + (n−2) + ... + 1
     = n(n−1)/2 = Θ(n²)
```

| Case | Time |
|------|------|
| Best / Average / Worst | Θ(n²) comparisons (always) |
| Swaps | at most n−1, which is O(n) (fewest of all simple sorts) |
| Space | O(1) |

**Properties:** in-place, **not stable** (the long-distance swap can jump an element over an equal one), not adaptive. Useful when writes are expensive.

---

# 3. Insertion Sort

## 3.1 Idea
Works like sorting playing cards in your hand. The left part is always sorted. Take the next element and **insert** it into the correct position in the sorted part by moving it left while the element before it is bigger.

## 3.2 Steps
1. For `i = 1 … n−1`, let `j = i`.
2. While `j > 0` and `a[j−1] > a[j]`: swap them and do `j--`.
3. When the loop stops, `a[0..i]` is sorted.

## 3.3 Example
`{54, 65, 32, 12, 34}`

| i | Element inserted | Array after step |
|---|------------------|------------------|
| 1 | 65 (already ≥ 54) | 54 65 32 12 34 |
| 2 | 32 moves past 65, 54 | 32 54 65 12 34 |
| 3 | 12 moves to front | 12 32 54 65 34 |
| 4 | 34 moves past 65, 54, stops at 32 | 12 32 34 54 65 |

## 3.4 Code
```java
import java.util.*;
class InsertionSort{
	public static void main(String[] args) {
	    int a[]={54,65,32,12,34};
	    int n = a.length;
	    for(int i=0;i<n;i++){
	        int j=i;
	        while(j>0 && a[j-1]>a[j]){
	            int temp = a[j];
	            a[j]=a[j-1];
	            a[j-1]=temp;
	            j--;
	        } 
	    } 
		System.out.println(Arrays.toString(a));
	}
}
```
> Note: your outer loop starts at `i = 0`; for `i = 0` the `while` never runs, so it is harmless (you can start from `i = 1`).

## 3.5 Time Complexity
Inserting the `n`-th element into a sorted array of `n−1` elements costs up to `n−1` shifts/swaps:

```
Worst:  T(n) = T(n − 1) + Θ(n)  →  n(n−1)/2 = Θ(n²)    (reversed input)
Best:   T(n) = T(n − 1) + Θ(1)  →  Θ(n)                 (sorted input: only 1 comparison per element)
```

The number of swaps is exactly the number of inversions, so the running time is `Θ(n + I)` where `I` = inversions.

| Case | Time |
|------|------|
| Best | O(n) |
| Average | O(n²) |
| Worst | O(n²) |
| Space | O(1) |

**Properties:** stable (uses strict `>`), in-place, adaptive, online (can sort data as it arrives). Very fast for small or nearly sorted arrays, so many libraries use it for small sub-arrays.

---

# 4. Merge Sort 

## 4.1 Idea (Divide & Conquer)
1. **Divide:** split the array into two halves at `mid`.
2. **Conquer:** recursively sort each half.
3. **Combine:** **merge** the two sorted halves into one sorted array using a temporary array `b`.

Merging two sorted lists is easy: keep one pointer `l` on the left half and one pointer `r` on the right half, always copy the smaller one into `b`, then copy leftovers, then copy `b` back to `a`.

## 4.2 Example
`{38, 12, 27, 43, 9, 31, 18}`

```
                 [38 12 27 43 9 31 18]
                /                     \
        [38 12 27 43]               [9 31 18]
         /        \                  /      \
     [38 12]    [27 43]          [9 31]    [18]
     /    \      /    \          /   \
   [38]  [12]  [27]  [43]      [9]  [31]

merge ↑   [12 38]   [27 43]      [9 31]    [18]
merge ↑      [12 27 38 43]          [9 18 31]
merge ↑            [9 12 18 27 31 38 43]
```

Last merge in detail: left = `12 27 38 43`, right = `9 18 31`

| Compare | Take | b so far |
|---------|------|----------|
| 12 vs 9 | 9 | 9 |
| 12 vs 18 | 12 | 9 12 |
| 27 vs 18 | 18 | 9 12 18 |
| 27 vs 31 | 27 | 9 12 18 27 |
| 38 vs 31 | 31 | 9 12 18 27 31 |
| right finished | copy 38, 43 | 9 12 18 27 31 38 43 |

## 4.3  Code
```java
class MergeSortRec {
    static void mergeSort(int a[], int i, int j) {
        if (i >= j) {
            return;
        }
        int mid = (i + j) / 2;
        mergeSort(a, i, mid);
        mergeSort(a, mid + 1, j);
        merge(a, i, mid, j);
    }
    static void merge(int a[], int i, int mid, int j) {
        int b[] = new int[j - i + 1];
        int l = i;
        int r = mid + 1;
        int m = 0;
        // Compare elements of both halves
        while (l <= mid && r <= j) {
            if (a[l] <= a[r]) {
                b[m++] = a[l++];  
            } else {
                b[m++] = a[r++];
            }
        }
        // Copy remaining elements
        while (l <= mid) {
            b[m++] = a[l++];
        }
        while (r<= j) {
            b[m++] = a[r++];
        }
        // Copy sorted elements back to original array
        for (int x = 0; x < b.length; x++) {
            a[i + x] = b[x];
        }
    }
    public static void main(String args[]) {
        int a[] = {38, 12, 27, 43, 9, 31, 18};
        mergeSort(a, 0, a.length - 1);
        for (int x : a) {
            System.out.print(x + " ");
        }
    }
}
```

## 4.4 Time Complexity
- Two recursive calls on halves: `2T(n/2)`
- `merge` visits every element once: `Θ(n)`

```
T(n) = 2T(n/2) + Θ(n),   T(1) = Θ(1)
```

**Master Theorem:** a = 2, b = 2, so `n^(log₂2) = n`. `f(n) = Θ(n)` equals it → Case 2:

```
T(n) = Θ(n log n)
```

**Recursion tree view:** each level does `n` total work, and there are `log₂ n + 1` levels → `n log n`.

| Case | Time |
|------|------|
| Best / Average / Worst | Θ(n log n) |
| Space | O(n) for temp array `b` (+ O(log n) recursion stack) |

**Properties:** **stable** (because of `<=`), not in-place, not adaptive, performance is predictable. Good for linked lists and external sorting.

---

# 5. Quick Sort

## 5.1 Idea (Divide & Conquer)
1. **Choose a pivot** (your code uses the first element `a[p]`).
2. **Partition:** rearrange so everything `<= pivot` is on the left, everything `> pivot` on the right, and the pivot sits at its **final sorted position** `m`.
3. **Recurse** on the left part `p…m−1` and the right part `m+1…q`.

Unlike merge sort, the work is done while dividing (partition); there is nothing to combine.

## 5.2 How your `Partition` works
```
x = a[p]  (pivot),  i = p
for j = p+1 … q:
    if a[j] <= x:  i++;  swap(a[i], a[j])
finally swap(a[i], a[p])  → pivot goes to index i
```
`i` always points to the last element of the "≤ pivot" zone. Elements between `i+1` and `j−1` are the "> pivot" zone.

## 5.3 Example
`{40, 20, 60, 10, 50, 30}`, pivot = 40

| j | a[j] | ≤ 40? | Action | Array |
|---|------|-------|--------|-------|
| 1 | 20 | yes | i=1, swap(a[1],a[1]) | 40 20 60 10 50 30 |
| 2 | 60 | no | – | 40 20 60 10 50 30 |
| 3 | 10 | yes | i=2, swap(a[2],a[3]) | 40 20 10 60 50 30 |
| 4 | 50 | no | – | 40 20 10 60 50 30 |
| 5 | 30 | yes | i=3, swap(a[3],a[5]) | 40 20 10 30 50 60 |
| end | | | swap(a[3], a[0]) | **30 20 10 \[40\] 50 60** |

40 is now at index 3 (final place). Then:
- Left `{30, 20, 10}` → pivot 30 → `10 20 [30]` → left `{10,20}` → pivot 10 → done.
- Right `{50, 60}` → pivot 50 → already fine.

Final: **10 20 30 40 50 60**

## 5.4 Code
```java
import java.util.Arrays;
class QuickSort {
    static int Partition(int a[], int p, int q) {
        int x = a[p];
        int i = p;
        for (int j = p + 1; j <= q; j++){
            if (a[j] <= x) {
                i = i + 1;
                int temp = a[i];
                a[i] = a[j];
                a[j] = temp;
            }
        }
        int temp = a[i];
        a[i] = a[p];
        a[p] = temp;
        return i;
    }
    static void QS(int a[], int p, int q){
        // if (p < q) {
        //     int m = Partition(a, p, q);
        //     QS(a, p, m - 1);
        //     QS(a, m + 1, q);
        // }
     if (p >= q){
        return;
    }
    int m = Partition(a, p, q);
    QS(a, p, m - 1);
    QS(a, m + 1, q);
    }
    public static void main(String args[]) {
        int a[] = {40, 20, 60, 10, 50, 30};
        QS(a, 0, a.length - 1);
            System.out.print(Arrays.toString(a));
        
    }
}
```

## 5.5 Time Complexity
`Partition` always costs `Θ(n)` for `n` elements. The recurrence depends on how the pivot splits the array.

**Best case (pivot is the median, equal halves):**
```
T(n) = 2T(n/2) + Θ(n)   →   Θ(n log n)      (Master Theorem, Case 2)
```

**Worst case (pivot is the smallest or largest, split 0 : n−1):**
```
T(n) = T(n − 1) + T(0) + Θ(n) = T(n − 1) + Θ(n)
     = n + (n−1) + ... + 1 = Θ(n²)
```
With the **first element as pivot** (as in your code), this happens for an **already sorted or reverse-sorted** array.

**Average case (every split position equally likely):**
```
T(n) = (1/n) · Σ_{k=0}^{n−1} [ T(k) + T(n−1−k) ] + Θ(n)   →   Θ(n log n)
```
Even a 9 : 1 split gives `T(n) = T(9n/10) + T(n/10) + n`, which is still `O(n log n)`.

| Case | Time |
|------|------|
| Best | O(n log n) |
| Average | O(n log n) |
| Worst | O(n²) |
| Space | O(log n) stack on average, O(n) in the worst case |

**Properties:** in-place, **not stable**, usually the fastest in practice (cache friendly, small constants). Fix for the worst case: random pivot or median-of-three.

---

# 6. Heap Sort

## 6.1 Idea
A **max-heap** is a complete binary tree stored in an array where every parent ≥ its children. For 0-based index `i`:

- left child = `2i + 1`
- right child = `2i + 2`
- parent = `(i − 1) / 2`

The root `a[0]` is always the maximum.

**Algorithm**
1. **Build max-heap** from the array: call `heapify` on every non-leaf node, from `n/2 − 1` down to `0`.
2. Repeat `n−1` times: swap root (max) with the last element of the heap, reduce heap size by 1, `heapify(root)`. The max goes to its final position at the end.

`heapify(i)` = "sink" `a[i]` down: compare it with its children, swap with the larger child if needed, and continue downward.

## 6.2 Example
`{38, 12, 27, 43, 9, 31, 18}`

**Phase 1 – Build max-heap**
- i = 2: 27 vs children (31, 18) → swap with 31 → `38 12 31 43 9 27 18`
- i = 1: 12 vs children (43, 9) → swap with 43 → `38 43 31 12 9 27 18`
- i = 0: 38 vs children (43, 31) → swap with 43 → `43 38 31 12 9 27 18`

```
          43
        /    \
      38      31
     /  \    /  \
   12    9  27   18
```

**Phase 2 – Extract max repeatedly**

| Step | Swap | Heap part (after heapify) | Sorted part |
|------|------|---------------------------|-------------|
| 1 | 43 ↔ 18 | 38 18 31 12 9 27 | 43 |
| 2 | 38 ↔ 27 | 31 18 27 12 9 | 38 43 |
| 3 | 31 ↔ 9 | 27 18 9 12 | 31 38 43 |
| 4 | 27 ↔ 12 | 18 12 9 | 27 31 38 43 |
| 5 | 18 ↔ 9 | 12 9 | 18 27 31 38 43 |
| 6 | 12 ↔ 9 | 9 | 12 18 27 31 38 43 |

Result: **9 12 18 27 31 38 43**

## 6.3 Code
```java
import java.util.Arrays;

class HeapSort {
    // Restore max-heap property for subtree rooted at i (heap size = n)
    static void heapify(int a[], int n, int i) {
        int largest = i;
        int l = 2 * i + 1;
        int r = 2 * i + 2;

        if (l < n && a[l] > a[largest]) {
            largest = l;
        }
        if (r < n && a[r] > a[largest]) {
            largest = r;
        }
        if (largest != i) {
            int temp = a[i];
            a[i] = a[largest];
            a[largest] = temp;
            heapify(a, n, largest);   // recurse down
        }
    }

    static void heapSort(int a[]) {
        int n = a.length;

        // Phase 1: build max-heap
        for (int i = n / 2 - 1; i >= 0; i--) {
            heapify(a, n, i);
        }

        // Phase 2: extract maximum one by one
        for (int end = n - 1; end > 0; end--) {
            int temp = a[0];
            a[0] = a[end];
            a[end] = temp;
            heapify(a, end, 0);
        }
    }

    public static void main(String args[]) {
        int a[] = {38, 12, 27, 43, 9, 31, 18};
        heapSort(a);
        System.out.println(Arrays.toString(a));
    }
}
```

## 6.4 Time Complexity

**(a) Heapify.** In the worst case the last level is half full, so one child subtree has at most `2n/3` nodes. `heapify` does `Θ(1)` work and recurses into one child:
```
T(n) ≤ T(2n/3) + Θ(1)
```
Master Theorem: a = 1, b = 3/2, `n^(log_{3/2} 1) = n⁰ = 1`, `f(n) = Θ(1)` equals it → Case 2 → `T(n) = Θ(log n)`. (Equivalent: cost = height of the heap.)

**(b) Build-heap.** A node at height `h` costs `O(h)`, and there are at most `⌈n / 2^(h+1)⌉` nodes at that height:
```
T_build(n) = Σ_{h=0}^{log n} ⌈n / 2^(h+1)⌉ · O(h) = O( n · Σ h/2^h ) = O(2n) = O(n)
```
This is not O(n log n), because most nodes are near the bottom and sink very little.

**(c) Sorting phase.** Heap shrinks by 1 each time, and each step does one heapify:
```
T(n) = T(n − 1) + O(log n)
     = log n + log(n−1) + ... + log 2 = log(n!) = Θ(n log n)
```

**Total:** `O(n) + O(n log n) = O(n log n)`

| Case | Time |
|------|------|
| Best / Average / Worst | Θ(n log n) |
| Space | O(1) iterative heapify, O(log n) with the recursive one above |

**Properties:** in-place, **not stable**, guaranteed n log n, but poorer cache behaviour than quick sort. Also the basis of the priority queue.

---

# 7. Bucket Sort

## 7.1 Idea
Instead of comparing, **distribute** elements into buckets by value, **sort each bucket**, and **concatenate**. Each bucket covers a sub-range of values, so every element of bucket `i` is smaller than every element of bucket `i+1`.

Best when input is **uniformly distributed** over a known range (e.g. marks 0–100, or decimals in [0, 1)).

## 7.2 Steps
1. Find `min` and `max`.
2. Create `k` empty buckets.
3. Put `x` in bucket `index = (x − min) * k / (max − min + 1)`.
4. Sort each bucket (insertion sort, as buckets are small).
5. Concatenate buckets 0 … k−1.

## 7.3 Example
`{29, 25, 3, 49, 9, 37, 21, 43}`, `k = 5`, min = 3, max = 49, range = 47

| Element | Index = (x−3)·5/47 | Bucket |
|---------|--------------------|--------|
| 29 | 26·5/47 = 2 | 2 |
| 25 | 22·5/47 = 2 | 2 |
| 3 | 0 | 0 |
| 49 | 46·5/47 = 4 | 4 |
| 9 | 6·5/47 = 0 | 0 |
| 37 | 34·5/47 = 3 | 3 |
| 21 | 18·5/47 = 1 | 1 |
| 43 | 40·5/47 = 4 | 4 |

```
Before sorting :  B0:[3, 9]  B1:[21]  B2:[29, 25]  B3:[37]  B4:[49, 43]
After sorting  :  B0:[3, 9]  B1:[21]  B2:[25, 29]  B3:[37]  B4:[43, 49]
Concatenate    :  3 9 21 25 29 37 43 49
```

## 7.4 Java Code
```java
import java.util.*;

class BucketSort {
    static void insertionSort(List<Integer> list) {
        for (int i = 1; i < list.size(); i++) {
            int key = list.get(i);
            int j = i - 1;
            while (j >= 0 && list.get(j) > key) {
                list.set(j + 1, list.get(j));
                j--;
            }
            list.set(j + 1, key);
        }
    }

    static void bucketSort(int a[], int k) {
        int n = a.length;
        if (n <= 1) return;

        int min = a[0], max = a[0];
        for (int x : a) {
            if (x < min) min = x;
            if (x > max) max = x;
        }

        // 1. create buckets
        List<List<Integer>> buckets = new ArrayList<>();
        for (int i = 0; i < k; i++) {
            buckets.add(new ArrayList<>());
        }

        // 2. distribute elements
        long range = (long) max - min + 1;
        for (int x : a) {
            int index = (int) (((long) x - min) * k / range);
            buckets.get(index).add(x);
        }

        // 3. sort each bucket
        for (List<Integer> b : buckets) {
            insertionSort(b);
        }

        // 4. concatenate
        int idx = 0;
        for (List<Integer> b : buckets) {
            for (int x : b) {
                a[idx++] = x;
            }
        }
    }

    public static void main(String args[]) {
        int a[] = {29, 25, 3, 49, 9, 37, 21, 43};
        bucketSort(a, 5);
        System.out.println(Arrays.toString(a));
    }
}
```

## 7.5 Time Complexity
Let `n_i` be the size of bucket `i` (so Σ n_i = n). This is not divide-and-conquer, so the cost is a sum rather than a recurrence:

```
T(n) = Θ(n)          // find min/max + distribute
     + Θ(k)          // create and traverse buckets
     + Σ f(n_i)      // sort each bucket (insertion sort: f(n_i) = O(n_i²))
     + Θ(n)          // concatenate
```

**Average (uniform input, k ≈ n):** each bucket holds about 1 element, so `E[n_i²] = O(1)`:
```
T(n) = Θ(n + k) + k·O(1) = O(n)
```

**Worst (all elements in one bucket):** `n_1 = n`:
```
T(n) = Θ(n) + O(n²) = O(n²)       (O(n log n) if a better sort is used inside buckets)
```

| Case | Time |
|------|------|
| Best / Average | O(n + k) |
| Worst | O(n²) |
| Space | O(n + k) |

**Properties:** stable (with a stable inner sort), not in-place, beats the n log n comparison bound only because of the uniform-distribution assumption.

---

# 8. TC

| Algorithm | Best | Average | Worst | Space | Stable | In-place | Recurrence |
|-----------|------|---------|-------|-------|--------|----------|------------|
| Bubble | O(n)* | O(n²) | O(n²) | O(1) | Yes | Yes | T(n) = T(n−1) + n |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No | Yes | T(n) = T(n−1) + n |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes | T(n) = T(n−1) + n (worst) |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | No | T(n) = 2T(n/2) + n |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | No | Yes | best: 2T(n/2) + n; worst: T(n−1) + n |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Yes | T(n) = T(n−1) + log n |
| Bucket | O(n + k) | O(n + k) | O(n²) | O(n + k) | Yes** | No | sum of bucket costs |

\* with the early-exit flag  
\** if the inner sort is stable


| Situation | Best choice |
|-----------|-------------|
| Very small or nearly sorted array | Insertion sort |
| Need guaranteed O(n log n) and stability | Merge sort |
| General purpose, fastest on average | Quick sort (random pivot) |
| Need O(n log n) worst case with O(1) extra memory | Heap sort |
| Uniformly distributed numbers in a known range | Bucket sort |
| Swaps/writes are very costly | Selection sort (max n−1 swaps) |
| Teaching / understanding basics | Bubble sort |

