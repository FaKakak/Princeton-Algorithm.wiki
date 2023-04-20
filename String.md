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





