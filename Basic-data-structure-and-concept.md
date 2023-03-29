# Union-Find
Function: 
1. union two sets 
2. search whether two elements are in the same set

Example:
​​​​![](https://img-blog.csdnimg.cn/b2162fd22d0941bd9a40cabc2a5961be.png)
1. N elements (in this example, 10 numbers), every number has its parent node represented as id[i]. Now every number's parent node is itself, thus we have 10 sets whose size are both 1.
2. Union(3,8) void function: Union 3 and 8, then 3 and 8 are in the same set.
3. Connected(3,8) boolean function: Check whether 3 and 8 are in the same set.

## Quick Find
Method:
1. Union: when union(p,q), traverse the array, change every id[i] == id[p] into id[q].
2. Connected: when connect(p,q), check whether id[p] == id[q].

Analysis:
Quick to find, but every union needs to traverse the array, which is very time-consuming

Code:
```public class QuickFindUF
{
 private int[] id;

 public QuickFindUF(int N)
 {
     id = new int[N];
     for (int i = 0; i < N; i++)
         id[i] = i;
 }

 public boolean connected(int p, int q)
 { return id[p] == id[q]; }

 public void union(int p, int q)
 {
     int pid = id[p];
     int qid = id[q];
     for (int i = 0; i < id.length; i++)
         if (id[i] == pid) id[i] = qid;
 }
}
```

## Quick Union
Tree structure
1. Union: when union(p,q), search the root of p and q, then change the id of p's root into id of q's
2. Connected: when connected(p,q), check whether p and q have the same root. (The root node's id is itself)
Example:
![image](https://user-images.githubusercontent.com/52681995/227461898-fefd8468-fb5b-49d4-996d-5ebaf6dbdcf3.png)

Code:
```public class QuickUnionUF
{
 private int[] id;

 public QuickUnionUF(int N)
 {
     id = new int[N];
     for (int i = 0; i < N; i++) id[i] = i;
 }

 private int root(int i)
 {
     while (i != id[i]) i = id[i];
     return i;
 }

 public boolean connected(int p, int q)
 {
     return root(p) == root(q);
 }

 public void union(int p, int q)
 {
     int i = root(p);
     int j = root(q);
     id[i] = j;
 }
}
```

## Weighted Quick Union
To prevent the problem that the height of tree is too high, we'd rather move the small tree under the large tree
Thus we need to record every tree's height or size, and add some code of Union()
```
public void union(int p, int q)
 {
    int i = root(p);
    int j = root(q);
    if (i == j) return;
    if (sz[i] < sz[j]) { id[i] = j; sz[j] += sz[i]; }
    else { id[j] = i; sz[i] += sz[j]; }
 }
```

## WQUPC (path compression)
An extension of Weighted Quick Union by path compression
For example, when find the root of 9 is 0, we move the 9 tree under 0
Path compression can make the tree flat.
We apply it in function root()
```
private int root(int i)
{
     while (i != id[i])
     {
         id[i] = id[id[i]];
         i = id[i];
     }
     return i;
}
```
## Summary
![](https://img-blog.csdnimg.cn/e7e8e3f6bc634629b66c70478e9c5ea8.png)
![](https://img-blog.csdnimg.cn/229bbda92e7741b988ae8a2566096213.png)

# Stacks & Queues
![image](https://user-images.githubusercontent.com/52681995/227899409-9f49cb2f-3454-4439-b691-2a2d82fd1c82.png)
## Stack
LIFO(Last in first out), examine the item most recently added
1.API(partly)
```
public class StackofStrings
             StackOfStrings()   create an empty stack
        void push(String item)  insert a new string onto stack
      String pop()              remove and return the string most recently added
     boolean isEmpty()          is the stack empty?
```
2.Link-list
(1) Basic structure: One item, one next node
(2) Push: Push the new item at the head of the link-list, first we copy the old link-list, then we create a new node, whose item is our pushed value, and next is our old link-list
(3) Pop: Pop the head value of the link-list, first we store the head value, then { first = first.next; }
```
public class LinkedStackOfStrings
{
  private Node first = null;

  private class Node
  {
    String item;
    Node next;
  }

  public boolean isEmpty()
  { return first == null; }

  public void push(String item)
  {
    Node oldfirst = first;
    first = new Node();
    first.item = item;
    first.next = oldfirst;
  }

  public String pop()
  {
    String item = first.item;
    first = first.next;
    return item;
  }

}
3. Array
(1)Basics:
Use array s[] to store N items on stack
push(): add new item at s[N]
pop(): remove item froms[N-1]
Defect: Stack overflows when N exceeds capacity.
(2) Overflow solution: resize array

```
## Queue
FIFO(First in first out), examine the item least recently added


