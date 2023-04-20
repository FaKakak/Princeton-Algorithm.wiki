# Strings in Java
String: Sequence of characters

(1)Java char data type: A 16-bit unsigned integer

* Supports original 16-bit Unicode

* Supports 21-bit Unicode 2.0

(2)String data type in Java: Sequence of characters (immutable)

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
