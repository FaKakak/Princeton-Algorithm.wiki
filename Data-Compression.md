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
   void write(charc,int r)  write the r least significant bits of the specified char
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



