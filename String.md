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

*Shortcomings

1. Much too slow for small subarrays

Because each function call needs its own count[] array

2. Huge number of small subarrays because of recursion

*Solution

Cutoff to insertion sort for small subarrays

*Performance. Number of characters examined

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
# R-way Tries
A Symbol-Table Algorithm which is faster than hashing, more flexible than BSTs
## Tries
[Tries from re_trie_val, pronounced "try"]

*Store characters in nodes (not keys).

*Each node has R children, one for each possible character.

*For now, we do not draw null links.

![image](https://user-images.githubusercontent.com/52681995/235337311-8b5f8d89-65c8-4b1b-8032-08ac2d107bda.png)

genius data structure

**Search in a trie**

Search hit: node where search ends has a non-null value. Return value associated with the key character

Search miss: reach null link or node where search ends has null value.

**Insertion into a trie**

Follow links corresponding to each character in the key.

Encounter a null link: create new node.

Encounter the last character of the key: set value in that node.

**Trie java implementation**
```
private static class Node
{
  private Object value;  // use Object instead of Value since no generic array creation in Java
  private Node[] next = new Node[R]; 
}
```

R represents there are R possible characters follow backwards, like 26 alphabet, 256 extended ASCII, yes it's kinda space-consuming.

![image](https://user-images.githubusercontent.com/52681995/235337526-574ec126-d4d3-4648-9fc5-cc47ed95ca64.png)

**R-way trie Java Implementation**
```
public class TrieST<Value>
{
  private static final int R = 256;
  private Node root = new Node();
 
  private static class Node
  { 
    private Object value;
    private Node[] next = new Node[R]; 
  }

 public void put(String key, Value val)
 { root = put(root, key, val, 0); }

 private Node put(Node x, String key, Value val, int d)
 // genius logic
 {
   if (x == null) x = new Node();
   if (d == key.length()) { x.val = val; return x; }
   char c = key.charAt(d);
   x.next[c] = put(x.next[c], key, val, d+1); // x.next[c] represents the Node which contains all keys start with the char c
   return x;
 }

  public boolean contains(String key)
  { return get(key) != null; }

  public Value get(String key)
  {
    Node x = get(root, key, 0);
    if (x == null) return null;
    return (Value) x.val;
  }

  private Node get(Node x, String key, int d)
  {
    if (x == null) return null;
    if (d == key.length()) return x;
    char c = key.charAt(d);
    return get(x.next[c], key, d+1); // x.next[c] represents the Node which contains all keys start with the char c
  }
}
```

**String symbol table API**
```
public class StringST<Value>
       StringST()                  create an empty symbol table
  void put(String key, Value val)  put key-value pair into the symbol table
 Value get(String key)             return value paired with given key
  void delete(String key)          delete key and corresponding value
       ...
```

**Performance**
Search hit. Need to examine all L characters for equality.

Search miss.

*Could have mismatch on first character.

*Typical case: examine only a few characters (sublinear).

Space. R null links at each leaf.(but sublinear space possible if many short strings share common prefixes)

Bottom line. Fast search hit and even faster search miss, but wastes space.

**Deletion in an R-way trie**

*Find the node corresponding to key and set value to null.

*If node has null value and all null links, remove that node (and recur).

**Analysis**

![image](https://user-images.githubusercontent.com/52681995/235338210-63f9d283-bbc2-40a9-9bf7-3b58cb592d3e.png)

Choice for small R, but too much memory for large R.

# Ternary search tries (TST)

*Store characters and values in nodes (not keys).

*Each node has 3 children: smaller (left), equal (middle), larger (right).

![image](https://user-images.githubusercontent.com/52681995/235341028-1c95febb-8134-411d-bedc-58a9b7c8eb09.png)

**Basic Rules**

Follow links corresponding to each character in the key.

*If less, take left link; if greater, take right link.

*If equal, take the middle link and move to the next key character.

Search hit. Node where search ends has a non-null value.

Search miss. Reach a null link or node where search ends has null value.

![image](https://user-images.githubusercontent.com/52681995/235341060-dab714e0-b323-40a8-afa8-4a274b62e619.png)

"get" ex.

![image](https://user-images.githubusercontent.com/52681995/235341090-b6aa34f3-adc1-437b-b859-b4f5c285d30f.png)

![image](https://user-images.githubusercontent.com/52681995/235341105-5d7a0af8-ad1e-429a-9444-4b6877147977.png)

26-way trie vs. TST

![image](https://user-images.githubusercontent.com/52681995/235341134-8d6d37db-010a-4e86-afa4-7ffe03383b25.png)

**TST: Java implementation**
```
public class TST<Value>
{
 private Node root;

 private class Node
 {
  private Value val;
  private char c;
  private Node left, mid, right; 
 }
 
 public void put(String key, Value val)
 { root = put(root, key, val, 0); }
 
 private Node put(Node x, String key, Value val, int d)
 {
   char c = key.charAt(d);
   if (x == null) { x = new Node(); x.c = c; }
   if (c < x.c)                   x.left = put(x.left, key, val, d);
   else if (c > x.c)              x.right = put(x.right, key, val, d);
   else if (d < key.length() - 1) x.mid = put(x.mid, key, val, d+1);
   else                           x.val = val;
   return x;
 }
 
 public boolean contains(String key)
 { return get(key) != null; }

 public Value get(String key)
 {
   Node x = get(root, key, 0);
   if (x == null) return null;
   return x.val;
 }

 private Node get(Node x, String key, int d)
 {
   if (x == null) return null;
   char c = key.charAt(d);
   if (c < x.c) return get(x.left, key, d);
   else if (c > x.c) return get(x.right, key, d);
   else if (d < key.length() - 1) return get(x.mid, key, d+1);
   else return x;
 }
}
```

TST with R2 branching at root

Hybrid of R-way trie and TST.

*Do R 2-way branching at root.

*Each of R 2 root nodes points to a TST.

![image](https://user-images.githubusercontent.com/52681995/235341288-bb31d68b-e568-467e-9e32-1de99ed012b2.png)

**Analysis**

![image](https://user-images.githubusercontent.com/52681995/235341307-65305ca7-7da0-4cbd-a48b-8e0eca5df304.png)

**TST vs. hashing**

Hashing.

*Need to examine entire key.

*Search hits and misses cost about the same.

*Performance relies on hash function.

*Does not support ordered symbol table operations.

TSTs.

*Works only for strings (or digital keys).

*Only examines just enough key characters.

*Search miss may involve only a few characters.

*Supports ordered symbol table operations (plus others!).

Bottom line. TSTs are:

*Faster than hashing (especially for search misses).

*More flexible than red-black BSTs. [stay tuned]

# Character-Based Operations

More functions for String symbol table
```
Iterable<String> keys()                    all keys
Iterable<String> keysWithPrefix(String s)  keys having s as a prefix
Iterable<String> keysThatMatch(String s)   keys that match s (where . is a wildcard)
          String longestPrefixOf(String s) longest key that is a prefix of s
```

1.Oredered iteration

To iterate through all keys in sorted order:

*Do inorder traversal of trie; add keys encountered to a queue.

*Maintain sequence of characters on path from root to node.

```
public Iterable<String> keys()
{
  Queue<String> queue = new Queue<String>();
  collect(root, "", queue);
  return queue;
}

private void collect(Node x, String prefix, Queue<String> q)
{
  if (x == null) return;
  if (x.val != null) q.enqueue(prefix);
  for (char c = 0; c < R; c++)
    collect(x.next[c], prefix + c, q);
}
```

2.Prefix matches

Find all keys in a symbol table starting with a given prefix.

```
public Iterable<String> keysWithPrefix(String prefix)
{
  Queue<String> queue = new Queue<String>();
  Node x = get(root, prefix, 0);
  collect(x, prefix, queue);
  return queue;
}
```

![image](https://user-images.githubusercontent.com/52681995/235356773-db791325-5c47-4fb7-bc46-0a46448134b7.png)

3.Longest prefix

Find longest key in symbol table that is a prefix of query string.

*Search for query string.

*Keep track of longest key encountered.

![image](https://user-images.githubusercontent.com/52681995/235356865-a5542fa9-e394-4677-94e1-65838f4cbf88.png)

```
 public String longestPrefixOf(String query)
 {
  int length = search(root, query, 0, 0);
  return query.substring(0, length);
 }

 private int search(Node x, String query, int d, int length)
 {
  if (x == null) return length;
  if (x.val != null) length = d;
  if (d == query.length()) return length;
  char c = query.charAt(d);
  return search(x.next[c], query, d+1, length);
 }
```

# Substring Search
Find pattern of length M in a text of length N. (Typically N >> M)

![image](https://user-images.githubusercontent.com/52681995/235596275-3b2fb33c-9770-49c6-816b-204e50beb88d.png)

Ex. Find string delimited by <b> and </b> after first occurrence of
pattern Last Trade:.

![image](https://user-images.githubusercontent.com/52681995/235596397-0596194f-f24f-4765-b736-0a66f081946b.png)

Java implementation. The indexOf() method in Java's string library returns the index of the first occurrence of a given string, starting at a given offset.
```
public class StockQuote
{
  public static void main(String[] args)
  {
    String name = "http://finance.yahoo.com/q?s=";
    In in = new In(name + args[0]);
    String text = in.readAll();
    int start = text.indexOf("Last Trade:", 0);
    int from = text.indexOf("<b>", start);
    int to = text.indexOf("</b>", from);
    String price = text.substring(from + 3, to);
    StdOut.println(price);
  }
}
```

## Brute Force

Check for pattern starting at each text position.

![image](https://user-images.githubusercontent.com/52681995/235599911-0adc6f07-a352-48fe-8048-317dfff9868f.png)

```
public static int search(String pat, String txt)
{
  int M = pat.length();
  int N = txt.length();
  for (int i = 0; i <= N - M; i++)
  {
    int j;
    for (j = 0; j < M; j++)
      if (txt.charAt(i+j) != pat.charAt(j))
        break;
    if (j == M) return i;  // index in text where pattern starts
  }
  return N;  // not found
}
```

Shortcoming: 

1.Slow: if text and pattern are repetitive.

Worst case: ~ MN char compares

![image](https://user-images.githubusercontent.com/52681995/235600461-50741a9d-c471-4f32-8603-d3edf3822d4f.png)

2.Backup

In many applications, we want to avoid backup in text stream.

Since often no room or time to save text.

Alternate implementation that intuitively show the backup

*i points to end of sequence of already-matched chars in text.

*j stores # of already-matched chars (end of sequence in pattern).

![image](https://user-images.githubusercontent.com/52681995/235601570-5316fdbb-bb51-4d34-a6b2-68c66569b6ae.png)

```
public static int search(String pat, String txt)
{
  int i, N = txt.length();
  int j, M = pat.length();
  for (i = 0, j = 0; i < N && j < M; i++)
  {
    if (txt.charAt(i) == pat.charAt(j)) j++;
    else { i -= j; j = 0; }  // explicit backup
  }
  if (j == M) return i - M;
  else return N;
}
```

## Knuth-Morris-Pratt

Genius!!!

## Deterministic finite state automaton (DFA)

DFA is abstract string-searching machine.

*Finite number of states (including start and halt).

*Exactly one transition for each char in alphabet.

*Accept if sequence of transitions leads to halt state.

![image](https://user-images.githubusercontent.com/52681995/235616195-e0b915d7-5214-44c9-bf46-d21ad297f9e3.png)

**Interpretation**

State(the first line index j) = number of characters in pattern that have been matched.

pat.charAt(j) (represent the i)= character that should be the next

dfa[][j] = the state should go to according to charAt(i)

**Java implementation**

Text pointer i never decrements
```
public int search(String txt)
{
  int i, j, N = txt.length();
  for (i = 0, j = 0; i < N && j < M; i++)
    j = dfa[txt.charAt(i)][j];
  if (j == M) return i - M;
  else        return N;
}
```
Could use input stream
```
public int search(In in)
{
  int i, j;
  for (i = 0, j = 0; !in.isEmpty() && j < M; i++)
    j = dfa[in.readChar()][j];  // no backup
  if (j == M) return i - M;
  else        return NOT_FOUND;
}
```

**Build FFA**

1. Match: In state j and next char c == pat.charAt(j), go to j+1.

![image](https://user-images.githubusercontent.com/52681995/235623250-4b8a61fe-59d8-45e9-b25e-cc6e5a3aa455.png)

![image](https://user-images.githubusercontent.com/52681995/235623316-0a27d78d-9229-4230-b49c-2441422c1f1b.png)

2. Mismatch transition: In state j and next char c != pat.charAt(j)

The last j-1 characters of input are pat[1..j-1], followed by c.

To compute dfa[c][j]: Simulate pat[1..j-1] on DFA and take transition c.

Running time. If we maintain state X, takes only constant time

Ex. X = simulation of BABA

![image](https://user-images.githubusercontent.com/52681995/235624760-6f444144-595c-4098-8644-08360187c5e1.png)

3. Build Example

(1) Match building: the same as 1.

(2) For state 0 and char != pat.charAt(j). set dfa[c][0] = 0

![image](https://user-images.githubusercontent.com/52681995/235625918-97d4c7f8-4acb-4550-a57c-fca06e92f91b.png)

![image](https://user-images.githubusercontent.com/52681995/235625952-d79c2694-2a2c-4df9-b8a4-b7de2abc2b1a.png)

(3) For each state j and char c!= pat.charAt(j), set dfa[c][j] = dfa[c][X]; then update X = dfa[pat.charAt(j)][X].(maintain state X)

①

![image](https://user-images.githubusercontent.com/52681995/235626590-8fc4c2ca-0d9e-465c-ab6d-543426952ff2.png)

![image](https://user-images.githubusercontent.com/52681995/235626640-82f2a5d4-c3d9-4b79-a220-ae03c6bd3d69.png)

②

![image](https://user-images.githubusercontent.com/52681995/235626956-f2721494-b92e-4c67-8c02-63983012e8d0.png)

![image](https://user-images.githubusercontent.com/52681995/235627011-fa376776-a776-4bb4-bb0e-709798a19c3e.png)

Repeat till the end

![image](https://user-images.githubusercontent.com/52681995/235627123-347f8faa-5a60-4b6d-9838-7f5d8f9a9c4e.png)

**Java implementation**
```
public KMP(String pat)
{
  this.pat = pat;
  M = pat.length();
  dfa = new int[R][M];
  dfa[pat.charAt(0)][0] = 1;
  for (int X = 0, j = 1; j < M; j++)
  {
    for (int c = 0; c < R; c++)
    dfa[c][j] = dfa[c][X];  // copy mismatch cases
    dfa[pat.charAt(j)][j] = j+1; // set match case
    X = dfa[pat.charAt(j)][X];  // update restart state
  }
}
```

Analysis

![image](https://user-images.githubusercontent.com/52681995/235627499-0c6ecff9-ab22-495c-b476-687b13ea2c65.png)

## Boyer-Moore

Intuition.

*Scan characters in pattern from right to left.

*Can skip as many as M text chars when finding one not in the pattern.

![image](https://user-images.githubusercontent.com/52681995/235648589-ec0e658f-db61-4cd0-8619-b7f1a9dd5cd0.png)

**How much to skip**

1.Mismatch character not in pattern

![image](https://user-images.githubusercontent.com/52681995/235650931-ac126d32-49fb-46b7-9ac3-9485f0b84e83.png)

2.Mismatch character in pattern

![image](https://user-images.githubusercontent.com/52681995/235650883-756d6367-b4d1-45d3-987a-30b53cf88340.png)

3.Mismatch character in pattern (but heuristic no help).

![image](https://user-images.githubusercontent.com/52681995/235650836-5f5646e6-62a4-4c0f-95e0-cfc0747ce42e.png)

**Precompute** index of rightmost occurrence of character c in pattern
 (-1 if character not in pattern).

![image](https://user-images.githubusercontent.com/52681995/235651146-79d844fb-7b35-4d7a-a564-677497c01b56.png)

**Java implementation**
```
 public int search(String txt)
 {
   int N = txt.length();
   int M = pat.length();
   int skip;
   for (int i = 0; i <= N-M; i += skip)
   {
     skip = 0;
     for (int j = M-1; j >= 0; j--)
     {
       if (pat.charAt(j) != txt.charAt(i+j))
       {
         skip = Math.max(1, j - right[txt.charAt(i+j)]); // compute skip value
         break;
       }
     }
     if (skip == 0) return i;
   }
   return N;
} 

```

## Rabin-Karp

Basic idea = modular hashing.

*Compute a hash of pattern characters 0 to M - 1.

*For each i, compute a hash of text characters i to M + i - 1.

*If pattern hash = text substring hash, check for a match.

![image](https://user-images.githubusercontent.com/52681995/235663351-8935aac6-00c9-469d-9354-d6542c26f329.png)

![image](https://user-images.githubusercontent.com/52681995/235663722-5628f010-1ea0-40f5-a6c4-7a51741b23e8.png)

**Java implementation**
```
public class RabinKarp
{
  private long patHash; // pattern hash value
  private int M; // pattern length
  private long Q; // modulus
  private int R; // radix
  private long RM; // R^(M-1) % Q
  
  public RabinKarp(String pat) {
    M = pat.length();
    R = 256;
    Q = longRandomPrime();
 
    RM = 1;
    for (int i = 1; i <= M-1; i++)
      RM = (R * RM) % Q;
    patHash = hash(pat, M);
 }

 private long hash(String key, int M)
 { 
   long h = 0;
   for (int j = 0; j < M; j++)
     h = (R * h + key.charAt(j)) % Q;
   return h; 
 }

 public int search(String txt)
 {
   int N = txt.length();  // check for hash collision using rolling hash function
   int txtHash = hash(txt, M);
   if (patHash == txtHash) return 0;
   for (int i = M; i < N; i++)
   {
     txtHash = (txtHash + Q - RM*txt.charAt(i-M) % Q) % Q;
     txtHash = (txtHash*R + txt.charAt(i)) % Q;
     if (patHash == txtHash) return i - M + 1;
   }
   return N;
 }
}
```
Monte Carlo version. Return match if hash match.

Las Vegas version. Check for substring match if hash match; continue search if false collision.

**Analysis**

Theory. If Q is a sufficiently large random prime (about M N 2), then the probability of a false collision is about 1 / N.

Practice. Choose Q to be a large prime (but not so large to cause overflow).Under reasonable assumptions, probability of a collision is about 1 / Q.

Monte Carlo version.


*Always runs in linear time.

*Extremely likely to return correct answer (but not always!).

Las Vegas version.

*Always returns correct answer.

*Extremely likely to run in linear time (but worst case is M N).

Advantages.

*Extends to 2d patterns.

*Extends to finding multiple patterns.

Disadvantages.

*Arithmetic ops slower than char compares.

*Las Vegas version requires backup.

*Poor worst-case guarantee.

Q. How would you extend Rabin-Karp to efficiently search for any one of P possible patterns in a text of length N ?

##Substring search cost summary

Cost of searching for an M-character pattern in an N-character text.

![image](https://user-images.githubusercontent.com/52681995/235664949-d055e85c-ea48-4aab-94c2-a7648ec6a141.png)

# Regular Expressions
## regular expressions
Find one of a specified set of strings in text

1.

![image](https://user-images.githubusercontent.com/52681995/236711849-d5fb4c2c-c2de-43df-96a2-38fc1d687a38.png)

P.S. 

or: AA|BAAB means AA or BAAB; A(A|B)AAB means AAAAB or ABAAB

closure: AB*A means 0 or quantities of B

parentheses: process first

Additional operations often added for convenience:

![image](https://user-images.githubusercontent.com/52681995/236711989-05b238b4-2dab-467b-b0a1-ad616542d506.png)

wildcard: "." can be any character

character class: 在例子中，它匹配以大写或小写字母开头的单词，后面可以跟零个或多个小写字母，例如"apple"、"Cat"、"Dog"等等

at least 1: = closure without the 0 quantity condition

exactly k: limit the number

[A-E]+ is shorthand for (A|B|C|D|E)(A|B|C|D|E)*

2.

Writing a RE is like writing a program.

*Need to understand programming model.

*Can be easier to write than read.

*Can be difficult to debug.

REs are amazingly powerful and expressive, but using them in applications can be amazingly complex and error-prone.

## REs and NFAs

DFA: Deterministic finite state automata, overview is the same as for KMP

![image](https://user-images.githubusercontent.com/52681995/236758601-65488318-70d9-44ef-9de2-16a6052a8d32.png)

Basic plan 

*Build DFA from RE.

*Simulate DFA with text as input.

Bad news it is infeasible (DFA may have exponential # of states).

**Nondeterministic finite state automata(NFA)**

Overview is similar to KMP

Quadratic-time guarantee(linear-time typical)

Regular-expression-matching NFA.

*We assume RE enclosed in parentheses.

*One state per RE character (start = 0, accept = M).

*Red ε-transition (change state, but don't scan text).

*Black match transition (change state and scan to next text char).

*Accept if any sequence of transitions ends in accept state.

![image](https://user-images.githubusercontent.com/52681995/236759523-6258dd1f-e4a5-4668-a98f-92b61c9cd353.png)

Nondeterministic: Systematically consider all possible transition sequences, if there is one, then match.

## NFA simulation

State names. Integers from 0 to M.

![image](https://user-images.githubusercontent.com/52681995/236770333-9f13e36e-fcff-4e07-9788-574b097a0c25.png)

Match-transitions. Keep regular expression in array re[].

![image](https://user-images.githubusercontent.com/52681995/236770392-977762d4-c0b8-4dc3-9505-4301c4295085.png)

ε-transitions. Store in a digraph G.

0→1, 1→2, 1→6, 2→3, 3→2, 3→4, 5→8, 8→9, 10→11

![image](https://user-images.githubusercontent.com/52681995/236770507-9e64873c-6c66-4490-b3d5-0200a72a8466.png)

Demo:

Read next input character

*Find states reachable by match transitions

*Find states reachable by ε-transitions

1.set of states reachable via ε-transitions from start

![image](https://user-images.githubusercontent.com/52681995/236772410-8b8ee69a-e6fd-49a5-9046-37bff37bf018.png)

set of states reachable via ε-transitions from start:{0,1,2,3,4,6}

2.match A transitions

![image](https://user-images.githubusercontent.com/52681995/236772870-317a9b2f-16f4-4f44-9c57-37e3e746f922.png)

set of states reachable after matching A: {3,7}

3.set of states reachable via ε-transitions after matching A

![image](https://user-images.githubusercontent.com/52681995/236773096-d2ab889d-20d1-4b26-9eb0-ce4bf7451b9f.png)

set of states reachable via ε-transitions after matching A:{2,3,4,7}

4.match the second A transitions

![image](https://user-images.githubusercontent.com/52681995/236773496-1c745b69-b5ec-4a66-93d8-aab369d608bd.png)

set of states reachable after matching A A: {3}

repeat until accept state or reject otherwise

**Java Implementation**
```
public class NFA
{
  private char[] re; // match transitions
  private Digraph G; // epsilon transition digraph
  private int M; // number of states
 
  public NFA(String regexp)
  {
    M = regexp.length();
    re = regexp.toCharArray();
    G = buildEpsilonTransitionDigraph();
  }

  public boolean recognizes(String txt)
  {
    Bag<Integer> pc = new Bag<Integer>();
    DirectedDFS dfs = new DirectedDFS(G, 0); // states reachable from start by ε-transitions
    for (int v = 0; v < G.V(); v++)
      if (dfs.marked(v)) pc.add(v);
 
    for (int i = 0; i < txt.length(); i++)
    {
    // scan through all characters from the given txt.
      Bag<Integer> states = new Bag<Integer>();  //set of states reachable after scanning past txt.charAt(i)
      for (int v : pc)
      {
        if (v == M) continue; //not necessarily a match (RE needs to match full text)
        if ((re[v] == txt.charAt(i)) || re[v] == '.')
          states.add(v+1);
      }

      dfs = new DirectedDFS(G, states);
      pc = new Bag<Integer>();
      for (int v = 0; v < G.V(); v++)  // follow ε-transitions
        if (dfs.marked(v)) pc.add(v);
     }
  
     for (int v : pc)
       if (v == M) return true;  //accept if can end in state M
     return false;
  }
 
  public Digraph buildEpsilonTransitionDigraph()
  { /* stay tuned */ }
}
```

Analysis:

Proposition. Determining whether an N-character text is recognized by the NFA corresponding to an M-character pattern takes time proportional to MN in the worst case.

Pf. For each of the N text characters, we iterate through a set of states of size no more than M and run DFS on the graph of ε-transitions.

[The NFA construction we will consider ensures the number of edges ≤ 3M.]

## NFA construction

Steps:

1.Concatenation: Add match-transition edge from state corresponding
to characters in the alphabet to next state.

![image](https://user-images.githubusercontent.com/52681995/236815674-498a82f9-7e87-45f1-8b7f-ec854e1d76c2.png)

2.Parentheses. Add ε-transition edge from parentheses to next state.

![image](https://user-images.githubusercontent.com/52681995/236815808-a3b88778-fbc1-4496-9dc6-e59642438f02.png)

3.Closure:Add three ε-transition edges for each * operator.

![image](https://user-images.githubusercontent.com/52681995/236815958-e2883dee-2986-463f-9a4d-e3c50ac9ee17.png)

![image](https://user-images.githubusercontent.com/52681995/236815987-c9c1568a-b7c5-4362-aab9-7ce41a642d71.png)

4.Or:Add two ε-transition edges for each | operator.

![image](https://user-images.githubusercontent.com/52681995/236816147-6444a5b9-5810-41b3-8c6e-4e6bfe6bca0f.png)

![image](https://user-images.githubusercontent.com/52681995/236816201-9c07689f-0c8e-4414-b8b4-6bdd007af1a7.png)

Implementation:

Key point: Remember left parentheses to implement closure and or;
remember | to implement or.

Solution. Maintain a stack

*( symbol: push ( onto stack.

*| symbol: push | onto stack.

*) symbol: pop corresponding ( and any intervening |;
add ε-transition edges for closure/or

**Java Implementation** for ε-transition construction
```
private Digraph buildEpsilonTransitionDigraph() {
  Digraph G = new Digraph(M+1);  // +1 for the accept point
  Stack<Integer> ops = new Stack<Integer>();
  for (int i = 0; i < M; i++) {
    int lp = i;  // start

    if (re[i] == '(' || re[i] == '|') ops.push(i);

    else if (re[i] == ')') {
      int or = ops.pop();
      if (re[or] == '|') {  // 2-way or
        lp = ops.pop();
        G.addEdge(lp, or+1);
        G.addEdge(or, i);
      }
      else lp = or;
   }
   
   if (i < M-1 && re[i+1] == '*') {  // closure (needs 1-character lookahead)
     G.addEdge(lp, i+1);
     G.addEdge(i+1, lp);
   }

   if (re[i] == '(' || re[i] == '*' || re[i] == ')') // metasymbols
     G.addEdge(i, i+1); 
  }
  return G;
} 
```

Analysis

Proposition. Building the NFA corresponding to an M-character RE takes time and space proportional to M.

Pf. For each of the M characters in the RE, we add at most three ε-transitions and execute at most two stack operations.

## Applications

















