# Data Compression

1.Basic concept:

Message: Binary data B we want to compress.

Compress: Generates a "compressed" representation C(B). Hope to use fewer bits

Expand: Reconstructs original bitstream B.

Compression ratio：Bits in C(B) / bits in B. Hope to < 1.

2.Reading and writing binary data

Binary standard input and standard output. Libraries to read and write bits from standard input and to standard output
```
public class BinaryStdIn
boolean readBoolean()    read 1 bit of data and return as a boolean value, if read 1 return true, 0 return false
   char readChar()       read 8 bits of data and return as a char value(ASCII)
   char readChar(int r)  read r bits of data and return as a char value
[similar methods for byte (8 bits); short (16 bits); int (32 bits); long and double (64 bits)]
boolean isEmpty()        is the bitstream empty?
   void close()          close the bitstream
```
```
public class BinaryStdOut
   void write(boolean b)    write the specified bit
   void write(char c)       write the specified 8-bit char
   void write(char c,int r)  write the r least significant bits of the specified char
[similar methods for byte (8 bits); short (16 bits); int (32 bits); long and double (64 bits)]
   void close()             close the bitstream
```

No algorithm can compress every bitstring

## Run-Length Coding
Simple type of redundancy in a bitstream. Long runs of repeated bits.

00000000 00000001 11111100 00000111 11111111 (40bits)

Representation. 4-bit counts to represent alternating runs of 0s and 1s: 15 0s, then 7 1s, then 7 0s, then 11 1s.

![image](https://user-images.githubusercontent.com/52681995/237036099-5d654276-0d04-480a-af70-b2c9f001163b.png)

*Typically use 8 bits to store the counts

If longer than 255 when run length exceeds max count, intersperse runs of length 0.
```
public class RunLength
{
  private final static int R = 256;  // maximum run-length count
  private final static int lgR = 8;  // number of bits per count
 
  public static void compress()
  { }
 
  public static void expand()
  {
    boolean bit = false;
    while (!BinaryStdIn.isEmpty())
    {
      int run = BinaryStdIn.readInt(lgR);  // read 8-bit count from standard input
      for (int i = 0; i < run; i++)
        BinaryStdOut.write(bit);  // write 1 bit to standard output
      bit = !bit;
    }
    BinaryStdOut.close();  // pad 0s for byte alignment
  }
}
```
Ex.
bit == false, suppose the next 8(lgR,lg256) bit of the standardIn is 00000111, then run = BinaryStdIn.readInt(8) = 7, indicate we have seven 0 in the original data, then we use for-loop to expand the original data, that means we output seven 0 to the standardOut, finally bit = !true, next we repeat the steps and the output bit is 1(true)

## Huffman compression

(1)Basic idea: Create a Huffman trie that code every character with prefix-free code, based on frequency of characters, code more-used character with shorter code

(2)Trie representation

* Chars in leaves

* Codeword is path from root to leaf

![image](https://github.com/FaKakak/Princeton-Algorithm/assets/52681995/3d922c2d-2281-486a-aeba-8e278bb08772)

**Huffman trie node data type**
```
private static class Node implements Comparable<Node>
{
 private final char ch; // used only for leaf nodes
 private final int freq; // used only for compress
 private final Node left, right;

 public Node(char ch, int freq, Node left, Node right)
 { // initializing construction
   this.ch = ch;
   this.freq = freq;
   this.left = left;
   this.right = right;
 }

 public boolean isLeaf()
 { return left == null && right == null; }

 public int compareTo(Node that)
 { return this.freq - that.freq; }  // compare Nodes by frequency
}
```

(3)Compression

* Method 1: start at leaf; follow path up to the root; print bits in reverse.

* Method 2: create ST of key-value pairs.

(4)Expansion

* Start at root.

* Go left if bit is 0; go right if 1.

* If leaf node, print char and return to root.
```
public void expand()
{
 Node root = readTrie(); // read in encoding trie
 int N = BinaryStdIn.readInt(); // read in number of chars

 for (int i = 0; i < N; i++)
 {  // expand codeword for ith char
   Node x = root;
   while (!x.isLeaf())
   {
     if (!BinaryStdIn.readBoolean())
       x = x.left;
     else
       x = x.right;
   }
   BinaryStdOut.write(x.ch, 8); // 将叶节点的char的二进制码写入输出流
 }
 BinaryStdOut.close();
}
```
(5) write and read the trie

**read**

Write preorder traversal of trie; mark leaf and internal nodes with a bit.

遍历，分支口记为0，而后的两部分分别是它的左右支，1代表有char，1后边紧接着的8bit是该char的二进制码

![image](https://github.com/FaKakak/Princeton-Algorithm/assets/52681995/fd7a5cda-6612-4809-89a3-f33ed41117ed)
```
private static void writeTrie(Node x)
{
  if (x.isLeaf())
  {
    BinaryStdOut.write(true);  // 1代表有char
    BinaryStdOut.write(x.ch, 8);  // 该char的8bit二进制码
    return;
  }
  BinaryStdOut.write(false);  // 0代表分支口
  writeTrie(x.left);   // 左支
  writeTrie(x.right);  // 右支
}
```
**read**
```
private static Node readTrie()
{
  if (BinaryStdIn.readBoolean()) // 读到1了，代表这是叶节点，接下来8bit是char的二进制码
  {
    char c = BinaryStdIn.readChar(8);
    return new Node(c, 0, null, null); // char = c; fre = 0; 左右支null
  }
  // 读到0，分支口
  Node x = readTrie();
  Node y = readTrie();
  return new Node('\0', 0, x, y);  // '\0' used only for leaf nodes
} 
```
(6) Best prefix-free code

* Count frequency freq[i] for each char i in input

![image](https://github.com/FaKakak/Princeton-Algorithm/assets/52681995/80a25122-bd32-46c2-8483-543a85ebcaf6)

* Start with one node corresponding to each char i (with weight freq[i])

* Repeat until single trie formed:

- select two tries with min weight freq[i] and freq[j]

![image](https://github.com/FaKakak/Princeton-Algorithm/assets/52681995/8e1c4fb3-4a93-4c57-8e87-b951097a8f29)

![image](https://github.com/FaKakak/Princeton-Algorithm/assets/52681995/3eed2f3e-3829-4392-9e33-aeebd095a48d)

- merge into single trie with weight freq[i] + freq[j]

![image](https://github.com/FaKakak/Princeton-Algorithm/assets/52681995/0a1b6b7e-51f1-4bd3-a19e-d9a3926d4684)
```
private static Node buildTrie(int[] freq)
{
 MinPQ<Node> pq = new MinPQ<Node>();
 for (char i = 0; i < R; i++)  // initialize  PQ with singleton tries
   if (freq[i] > 0)
     pq.insert(new Node(i, freq[i], null, null));

 while (pq.size() > 1)
 {  // merge two smallest tries
  Node x = pq.delMin();
  Node y = pq.delMin();
  Node parent = new Node('\0', x.freq + y.freq, x, y);
  pq.insert(parent);
 }

 return pq.delMin();
}
```
(7) Analysis

Running time: Using a binary heap -- N+RlogR

## LZW compression

An adaptive model that progressively learn and update model as you read text

(1)Compression

![image](https://github.com/FaKakak/Princeton-Algorithm/assets/52681995/64231be4-d337-46f5-a215-2a6b2ed81681)

压缩字符串ABRACADABRABRABRA
初始化的codeword table，只有单个字符的key和其对应的value，比如A-41，B-42，最末尾的value值为80，为终止密码子
第一个字符A，输出其value 41，下一个字符为B，先更新table，AB-81；第二个字符B，输出value 42，下一个字符R，更新BR-82；以此类推到更新完DA-87，再下一串匹配字符为AB，输出value 81，下一个字符R，更新ABR-88；以此类推，直到压缩完，加上终止密码子80
这串最终就被压缩为41 42 52 41 43 41 44 81 83 82 88

representation

![image](https://github.com/FaKakak/Princeton-Algorithm/assets/52681995/0d2d5df3-2090-4dda-b7f6-0ddd88de9c00)

implementation
```
public static void compress()
{
 String input = BinaryStdIn.readString(); // read in input as a string

 TST<Integer> st = new TST<Integer>();
 for (int i = 0; i < R; i++)  // codewords for single-char, radix R keys
   st.put("" + (char) i, i);
 int code = R+1;

 while (input.length() > 0)
 {
   String s = st.longestPrefixOf(input); // find longest prefix match s
   BinaryStdOut.write(st.get(s), W);  // write W-bit codeword for s
   int t = s.length();
   if (t < input.length() && code < L)
     st.put(input.substring(0, t+1), code++); // add new codeword
   input = input.substring(t); // scan past s in input
 }

 BinaryStdOut.write(R, W);  // write "stop" codeword and close input stream
 BinaryStdOut.close();
}
```
(2)Expansion

![image](https://github.com/FaKakak/Princeton-Algorithm/assets/52681995/04355af9-bed3-49e0-9b02-18d27cda9c6d)

41对应key为A，输出A；42对应B，输出B，并更新tableAB-81；52对应R，输出R，更新BR-82；以此类推，到81对应AB，更新DA-87；83对应RA，更新ABR-88，即该字符串的第一个和上一团拼在一起更新

representation：An array of size 2^W

![image](https://github.com/FaKakak/Princeton-Algorithm/assets/52681995/f5011d61-937f-46e7-85ca-3abe226576e8)

![image](https://github.com/FaKakak/Princeton-Algorithm/assets/52681995/7211a7ed-87d5-4c64-872c-710636ad3c3c)





