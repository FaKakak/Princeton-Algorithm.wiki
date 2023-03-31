# Undirected Graphs
Definition: Set of <u>vertices</u> connected pairwise by <u>edges</u>.

Graph terminology:

1.Path: Sequence of vertices connected by edges.

2.Cycle: Path whose first and last vertices are the same.

3.Connected: Two vertices that have a path between them.

4.Degree: The number of edges a vertex has with its adjacent vertices.

5.Length(of the path or cycle): The number of edges between the side vertices
![image](https://user-images.githubusercontent.com/52681995/228728957-e674fcef-8a9c-44b1-9cfb-2c00baf960db.png)

## Graph API
Use integers between 0 and V-1

Convert names and integers with symbol table

Be care of the anomalies
![image](https://user-images.githubusercontent.com/52681995/228729999-4671b741-68ed-495b-a6bc-bea4dfe5e432.png)

**API:**
```
public class Graph
                  Graph(int V)           create an empty graph with V vertices
                  Graph(In in)           create a graph from input stream
             void addEdge(int v, int w)  add an edge v-w
Iterable<Integer> adj(int v)             vertices adjacent to v
              int V()                    number of vertices
              int E()                    number of edges
           String toSrting()             string representation
```
Example(Graph input format): 
```
In in = new In(args[0]);
Graph G = new Graph(in);         // read graph from input stream

for (int v = 0; v < G.V(); v++)
  for (int w : G.adj(v))
    StdOut.printIn(v + "-" + w); // print out each edge (twice)
```
![image](https://user-images.githubusercontent.com/52681995/228731216-09eed198-ee02-40fb-9e0a-54334746af27.png)
## Typical graph-processing code
```
// compute the degree of v
public static int degree(Graph G, int v)
{
   int degree = 0;
   for (int w : G.adj(v)) degree++;
   return degree;
}

// compute maximum degree
public static int maxDegree(Graph G)
{
   int max = 0;
   for (int v = 0; v < G.V(); v++)
     if (degree(G, v) > max)
       max = degree(G, v);
   return max;
}

// compute average degree 
public static double averageDegree(Graph G)
{ 
   return 2.0 * G.E() / G.V(); 
}

// count self-loops
public static int numberOfSelfLoops(Graph G)
{
   int count = 0;
   for (int v = 0; v < G.V(); v++)
     for (int w : G.adj(v))
       if (v == w) count++;
   return count/2; // each edge counted twice
}
```
## Representation
1.Linked list or array
![image](https://user-images.githubusercontent.com/52681995/228732238-5846477a-1af3-4f39-a5ad-b5e67508dcce.png)

2.Adjacency-matrix graph representation

Maintain a two-dimensional V-by-V boolean array

For each edge v-w in graph: adj[v][w] = adj[w][v] = true.

Obiviously quite space-consuming
![image](https://user-images.githubusercontent.com/52681995/228732437-0ebe82f3-8ac5-461c-b537-388abc4cc4dd.png)

**3.Adjacenct-list graph representation**

Maintain vertex-indexed array of lists

Use Bag[], every bag represents the vertices connected with a certain vertex
![image](https://user-images.githubusercontent.com/52681995/228732711-8e47ef32-4cfd-49c0-a079-4abb7a8c008a.png)

Java implementation:
```
public class Graph
{
   private final int V;
   private Bag<Integer>[] adj;  // adjacency lists(using Bag data type)

   public Graph(int V)
   {
     this.V = V;
     adj = (Bag<Integer>[]) new Bag[V];  // create empty graph with V vertices
     for (int v = 0; v < V; v++)
       adj[v] = new Bag<Integer>();
 }
   public void addEdge(int v, int w)
   {
     adj[v].add(w);
     adj[w].add(v);  // add edge v-w (parallel edges and self-loops allowed)
   }
   public Iterable<Integer> adj(int v)  // iterator for vertices adjacent to v
   { return adj[v]; }
}
```

Comparations of three representations:
![image](https://user-images.githubusercontent.com/52681995/228733761-f28240dc-6efe-4fb7-a43c-f8558d01884a.png)

## Depth-first search (DFS)

Goal: Systematically search through a graph. 

Typical applications: Find all vertices connected to the specific vertex, and can return each path. / Find a path between two vertices.

Guideline:
```
DFS(to visit a vertex v)
Mark v as visited.
Recursively visit all unmarked vertices w adjacent to v.
```

**Implement:**

Decouple graph data type from graph processing

·Create a Graph object

·Pass the Graph to a graph-processing routine

·Query the graph-processing routine for information

```
public class Paths
                    Paths(Graph G, int s)  find paths in G from sourse s
            boolean hasPathTo(int v)       is there a path from s to v?
  Iterable<Integer> pathTo(int v)          path from s to v; null if no such path
```
Application
```
Path paths = new Paths(G,s);
for (int v = 0; v < G.V(); v++)
  if(paths.hasPathTo(v))
    StdOut.printIn(v);  // print all vertices in G connected to s
```
![image](https://user-images.githubusercontent.com/52681995/229050384-fd48a02e-f67b-41c2-beec-9ba2fae51610.png)

**Data structures**

· boolean[] marked to mark visited vertices

· int[] edgeTo to keep tree of paths (edgeTo[w] == v means that edge v-w taken to visit w for first time)

**Java Implement**
```
public class DepthFirstPaths
{
   private boolean[] marked; // marked[v] = true if v connected to s
   private int[] edgeTo;  // edgeTo[v] = previous vertex on path from s to v
   private int s;

   public DepthFirstPaths(Graph G, int s)
   {
     ...                   // initialize data structure
     dfs(G, s);            // find vertices connected to s
   }

   private void dfs(Graph G, int v)
   {                       // recursive DFS does the work
     marked[v] = true;
     for (int w : G.adj(v))
       if (!marked[w])     // if that vertex isn't marked
       {
         dfs(G, w);
         edgeTo[w] = v;
       }
   }

   public boolean hasPathTo(int v)
   { return marked[v]; }
   
   public Iterable<Integer> pathTo(int v)
   {
     // parent-link representation of a tree rooted at s
     if (!hasPathTo(v)) return null;
     Stack<Integer> path = new Stack<Integer>();
     for (int x = v; x != s; x = edgeTo[x])
       path.push(x);
     path.push(s);
     return path;
   }
}
```
OMG, that code logic is so beautiful.

Statement:

· If w marked, then w connected to s

· If w connected to s, then w marked

· Each vertex connected to s is visited once
![image](https://user-images.githubusercontent.com/52681995/229047651-d218f67b-1228-4b65-9bd3-dbacd8a34fe1.png)

Challenge: Flood fill(Photoshop magic wand)

Assumption: Picture has millios to billions of pixels, and all pixels connected to given pixel

## Breadth-first search
Guideline:

· Remove vertex v from queue

· Add to queue all unmarked vertices adjacent to _v_ and mark them
![image](https://user-images.githubusercontent.com/52681995/229050111-2d70369f-ee72-4f0b-bab5-0aadaef6037d.png)

Typical Application:

Shortest path. Find path from s to t that uses fewest number of edges

**Implement**
```
BFS(from source vertex s)
Put s onto a FIFO queue, and mark s as visited
Repeat until the queue is empty:
- remove the least recently added vertex v
- add each of v's unvisited neighbors to the queue, and mark them as visited
```
Intution
![image](https://user-images.githubusercontent.com/52681995/229051643-c867a203-42f6-472b-852d-cef5103bbc7d.png)

**Java Implement**
```
public class BreadthFirstPaths
{
   private boolean[] marked;
   private int[] edgeTo;
   …

   private void bfs(Graph G, int s)
   {
     Queue<Integer> q = new Queue<Integer>();
     q.enqueue(s);
     marked[s] = true;
     while (!q.isEmpty())
     {
       int v = q.dequeue();
       for (int w : G.adj(v))
       {
         if (!marked[w])
         {
           q.enqueue(w);
           marked[w] = true;
           edgeTo[w] = v;
         }
       }
     }
   }
}
```
## Connected components

Definition: A maximal set of connected vertices

Goal: Preprocess graph to answer queries of the form _is v connected to w_ in constant time

```
public class CC
          CC(Graph G)                 find connected components in G
  boolean connected(int v, int w)     are v and w connected?
      int count()                     number of connected components
      int id(int v)                   component identifier for v
```

Properties:

· Reflexive: v is connected to v

· Symmetric: if v is connected to w, then w is connected to v

· Transitive: if v connected to w and w connected to x, then v connected to x

Guideline:
```
Connected components
Initialize all vertices v as unmarked

For each unmarked vertex v, run DFS to identify all vertices discovered as part of the same component
```
To visit a vertex v:

· Mark vertex v as visited

· Recursively visit all unmarked vertices adjacent to v

![image](https://user-images.githubusercontent.com/52681995/229169352-50654d52-c753-4d7a-b0e2-29f3a74c33ab.png)

**Java Implement**
```
public class CC
{
   private boolean[] marked;
   private int[] id;        // id[v] = id of component containing v
   private int count;       // number of components
   
   public CC(Graph G)
   {
     marked = new boolean[G.V()];
     id = new int[G.V()];
     for (int v = 0; v < G.V(); v++)
     {
       if (!marked[v])
       {
         dfs(G, v);        // run DFS from one vertex in each component
         count++;
       }
     }
   }
    
    public int count()
    { return count; }
    public int id(int v)
    { return id[v]; }
    private void dfs(Graph G, int v)
    {
      marked[v] = true;
      id[v] = count;
      for (int w : G.adj(v))
        if (!marked[w])
          dfs(G,w);
    }
}
```






