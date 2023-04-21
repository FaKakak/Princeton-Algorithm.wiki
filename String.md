# Strings in Java
String: Sequence of characters

(1) Java char data type: A 16-bit unsigned integer

* Supports original 16-bit Unicode

* Supports 21-bit Unicode 2.0

(2) String data type in Java: Sequence of characters (immutable)

* Length: Number of characters.

* Indexing: Get the ith character.

* Substring extraction: Get a contiguous subsequence of characters.

* String concatenation: Append one character to end of another string.

![image](https://user-images.githubusercontent.com/52681995/233247820-cafa9383-c04d-4836-ad00-81597148d018.png)

**String data type Java implementation**
```
public final class String implements Comparable<String>
{
  private char[] value; // characters
  private int offset;  // index of first char in array
  private int length;  // length of string
  private int hash;    // cache of hashCode()
  
  public int length()
  { return length; }
 
  public char charAt(int i)
  { return value[i + offset]; }

  private String(int offset, int length, char[] value)
  {
    this.offset = offset;
    this.length = length;
    this.value  = value;
  }

  public String substring(int from, int to)
  { return new String(offset + from, to - from, value); }
  ...
```

Underlying implementation: Immutable char[] array, offset, and length

String每赋予一个值，都会产生一个新地址

(3)StringBuilder data type in Java: Sequence of characters (mutable)

Underlying implementation: Resizing char[] array and length

StringBuilder相当于一个容器，前面赋的值会被后面赋的值替代，使用的都是一个地址，输出对象也会随之更新。适用于单线程下在字符缓冲区需进行大量操作的情况

(4)Performance Analysis for two data type:

![image](https://user-images.githubusercontent.com/52681995/233249236-a155f08f-cec1-440a-9996-b84d32f446b0.png)

VS1. Reverse a string
![image](https://user-images.githubusercontent.com/52681995/233249314-5f832dbb-b38a-44b8-a27b-8ff1084b82f9.png)

VS2. Array of suffixes

Q.
![image](https://user-images.githubusercontent.com/52681995/233249489-3fdeb9da-3753-41c8-acae-ee7f66667bbe.png)
String. Linear time and linear space
```
public static String[] suffixes(String s)
{
  int N = s.length();
  String[] suffixes = new String[N];
  for (int i = 0; i < N; i++)
    suffixes[i] = s.substring(i, N);
  return suffixes;
}
```
StringBuilder. Quadratic time and quadratic space
```
public static String[] suffixes(String s)
{
  int N = s.length();
  StringBuilder sb = new StringBuilder(s);
  String[] suffixes = new String[N];
  for (int i = 0; i < N; i++)
    suffixes[i] = sb.substring(i, N);
  return suffixes;
}
```

(5) Easy processing

Q1. Compute length of longest common prefix

![image](https://user-images.githubusercontent.com/52681995/233249700-8819801b-7bcd-4ff2-86a0-efb432d7798a.png)
```
public static int lcp(String s, String t)
{
  // linear time (worst case), sublinear time (typical case)
  int N = Math.min(s.length(), t.length());
  for (int i = 0; i < N; i++)
    if (s.charAt(i) != t.charAt(i))
      return i;
  return N;
 }
```

# String Sorts
## Key-Indexed Counting

Review that all compare-based algorithm require ~NlgN compares(lower bound)

If we look forward to do better despite the lower bound, instead of depending on key compares, we use

**Key-indexed counting**

Assumption. Keys are integers between 0 and R-1

Implication. Can use key as an array index

Ex.
![image](https://user-images.githubusercontent.com/52681995/233289822-57c69f2c-b37d-4cf4-9bf6-1425142baee0.png)

**Key-indexed counting demo** use four loops

Goal: Sort an array a[] of N integers between 0 and R-1 (in this ex. R=6)

1. Count frequencies of each letter using key as index
![image](https://user-images.githubusercontent.com/52681995/233291737-acdcde87-d2ae-410f-abc6-41f5ecf85c2b.png)
so the frequencies of a,b is 2,3 and so on
```
int N = a.length;
int[] count = new int[R+1]
for (int i = 0; i < N; i++)
// search through the array a[] to calculate the frequency of each letter
// in that case, we use a,b,c,d,e,f for 0,1,2,3,4,5
  count[a[i]+1]++;
```

2. Compute frequency cumulates with specify destinations
![image](https://user-images.githubusercontent.com/52681995/233294273-85c02fd9-0a20-4ef7-a848-ee1cf09c6a93.png)
so we know there are 6 keys less than d, and 8 keys less than e

thus d should be in the a[6] and a[7] place
```
for (int r = 0; r < R; r++)
  count[r+1] += count[r];
```
3. Access cumulates using key as index to move items

take d as an example, we first insert it into aux[6], the 6 is from count[d] = 6 (that's why we store the frequency offset by 1), after that step we increase the count[d] by 1, which is now 7, so the next d will be insert into aux[7]
![image](https://user-images.githubusercontent.com/52681995/233296129-1ff2f645-8e24-4bd3-93cc-b2122db03131.png)
```
for (int i = 0; i < N; i++)
  aux[count[a[i]]++] = a[i];
```
the final situation:
![image](https://user-images.githubusercontent.com/52681995/233297500-f17fe6bd-8067-40a8-844c-218261d43068.png)

4. Copy back into original array
```
for (int i = 0; i < N; i++)
  a[i] = aux[i];
```

**Analysis**

1.~ 11 N + 4 R array accesses to sort N items whose keys are integers between 0 and R - 1.

2.Extra space proportional to N + R.

3.Stable
![image](https://user-images.githubusercontent.com/52681995/233298075-8b6ce605-b123-4aab-ada7-727463f6bf8d.png)

## Least-significant-digit-first string sort (LSD string sort)

Sort fixed-length strings in ascending order

* Consider characters from right to left

* Stably sort using dth character as the key (using key-indexed counting)

![image](https://user-images.githubusercontent.com/52681995/233545979-816a9ce4-ea72-4c87-bd56-ac66550622e7.png)

**LSD String Sort Java Implementation**
```
public class LSD
{
 public static void sort(String[] a, int W)  // fixed-length W strings
 {
   int R = 256;   // radix R
   int N = a.length;
   String[] aux = new String[N];
 
   for (int d = W-1; d >= 0; d--)  // key-indexed counting for each digit from right to left
   {
     int[] count = new int[R+1];
     for (int i = 0; i < N; i++)
       count[a[i].charAt(d) + 1]++;
     for (int r = 0; r < R; r++)
       count[r+1] += count[r];
     for (int i = 0; i < N; i++)
       aux[count[a[i].charAt(d)]++] = a[i];
     for (int i = 0; i < N; i++)
       a[i] = aux[i];
   }
 }
}
```
Linear time proposition

## Most-significant-digit-first string sort (MSD radix sort)

* Partition array into R pieces according to first character (use key-indexed counting)

* Recursively sort all strings that start with each character (key-indexed counts delineate subarrays to sort)

![image](https://user-images.githubusercontent.com/52681995/233550705-02cc36af-b30c-4f3f-b230-e401253dbe0d.png)

Ex.
![image](https://user-images.githubusercontent.com/52681995/233552304-db36300e-e15f-48cd-9907-c24e80e1795f.png)

In order to compare via variable-length strings, we treat strings as if they had extra char at end which is smaller than any char
```
private static int charAt(String s, int d)
{
  if (d < s.length()) return s.charAt(d);
  else return -1;
}
```

**MSD string sort Java Implementation**
```
public static void sort(String[] a)
{
 aux = new String[a.length];  // aux[] array can be recycle
 sort(a, aux, 0, a.length-1, 0);
}

private static void sort(String[] a, String[] aux, int lo, int hi, int d)
{
 if (hi <= lo) return;
 // key-indexed counting
 int[] count = new int[R+2];  // 不是很懂为什么+2
 for (int i = lo; i <= hi; i++)
   count[charAt(a[i], d) + 2]++;  // 对应的这里+2
 for (int r = 0; r < R+1; r++)
   count[r+1] += count[r];
 for (int i = lo; i <= hi; i++)
   aux[count[charAt(a[i], d) + 1]++] = a[i];  // 对应的这里+1
 for (int i = lo; i <= hi; i++)
   a[i] = aux[i - lo];

 for (int r = 0; r < R; r++)
 // sort R subarrays recursively
   sort(a, aux, lo + count[r], lo + count[r+1] - 1, d+1);
}
 // lo+count[r] is the begin index of the r in a[]
```

Shortcomings

1. Much too slow for small subarrays

Because each function call needs its own count[] array

2. Huge number of small subarrays because of recursion

Solution

Cutoff to insertion sort for small subarrays

Performance. Number of characters examined

once the group has only one member, it returns
![image](https://user-images.githubusercontent.com/52681995/233555624-cb878083-2f44-4301-90a9-18e9028feb3f.png)

## 3-way radix quicksort

Combine advantages of MSD and quicksort

1. Overview. Do 3-way partitioning on the dth character
![image](https://user-images.githubusercontent.com/52681995/233559411-c53e5894-fbef-4f79-988b-2069db79409a.png)
![image](https://user-images.githubusercontent.com/52681995/233559548-a0505db1-56cf-4da3-a000-fc0c9a400c07.png)

**Java Implementation**
```
 private static void sort(String[] a)
 { sort(a, 0, a.length - 1, 0); }

 private static void sort(String[] a, int lo, int hi, int d)
 {
   if (hi <= lo) return;
   int lt = lo, gt = hi;
   int v = charAt(a[lo], d);
   int i = lo + 1;
   while (i <= gt)
   {
     int t = charAt(a[i], d);
     if (t < v) exch(a, lt++, i++);
     else if (t > v) exch(a, i, gt--);
     else i++;
   }

   sort(a, lo, lt-1, d);
   if (v >= 0) sort(a, lt, gt, d+1);
   sort(a, gt+1, hi, d);
 }
```
2. Comparation 

(1) 3-way string quicksort vs. standard quicksort

Standard quicksort.

* Uses ~ 2N ln N **string compares** on average.

* Costly for keys with long common prefixes (and this is a common case!)

3-way string (radix) quicksort.

* Uses ~ 2N ln N **character compares** on average for random strings.

* Avoids re-comparing long common prefixes.

(2) 3-way string quicksort vs. MSD string sort

MSD string sort.

* Is cache-inefficient.

* Too much memory storing count[].

* Too much overhead reinitializing count[] and aux[].

3-way string quicksort.

* Has a short inner loop.

* Is cache-friendly.

* Is in-place.

**Summary of the performance of sorting algorithms**
![image](https://user-images.githubusercontent.com/52681995/233561928-e8d1eb3f-bc2a-4806-bde6-b2ababfab261.png)

## Suffix arrays
Keyword-in-context search

Given a text of N characters, preprocess it to enable fast substring search (find all occurrences of query string context).

**Suffix sort**

![image](https://user-images.githubusercontent.com/52681995/233567168-c83287fa-f134-4674-9cf3-552b548bde07.png)

Preprecess: Suffix sort the text

Query: Binary search for query; scan until mismatch

**Longest repeated substring**
Given a string of N characters, find the longest repeated substring. 

![image](https://user-images.githubusercontent.com/52681995/233567777-e5472347-8144-4ed6-8870-1f0b804f5299.png)

```
 public String lrs(String s)
 {
   int N = s.length();
 
   String[] suffixes = new String[N];
   for (int i = 0; i < N; i++)
     suffixes[i] = s.substring(i, N);  // create suffixes (linear time and space)
 
   Arrays.sort(suffixes);  // sort suffixes

   String lrs = "";
   for (int i = 0; i < N-1; i++)  // find LCP between adjacent suffixes in sorted order
   {
     int len = lcp(suffixes[i], suffixes[i+1]);
     if (len > lrs.length())
       lrs = suffixes[i].substring(0, len);
   }
   return lrs;
 }
```




