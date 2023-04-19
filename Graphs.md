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

## Breadth-first search (BFS)
Guideline:

· Remove vertex v from queue

· Add to queue all unmarked vertices adjacent to _v_ and mark them

Example:
![image](https://user-images.githubusercontent.com/52681995/229050111-2d70369f-ee72-4f0b-bab5-0aadaef6037d.png)

First add 0 to the queue, then reach all its adjacent points, which are 2 1 5, since they are all unmarked, we add them into the queue, and mark them.
Then dequeue 2, repeat previous steps.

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

# Directed Graph
## Introduction
Definition: Set of vertices connected pairwise by directed edges.
![image](https://user-images.githubusercontent.com/52681995/229260425-0d6132ac-50ce-40db-b546-78d3523958ca.png)

Some digraph problems:

·Path: Is there a directed path from s to t?

·Shortest path

·Topological sort: Can you draw a digraph so that all edges point upwards

·Strong connectivity: Is there a directed path between all pairs of vertices?

·Transitive closure: For which vertices v and w is there a ptah from v to w?

·PageRank: What is the importance of a web page?

## API & Data Structure
API
```
public class Digraph
                  Digraph(int V)          create an empty digraph with V vertices
                  Digraph(In in)          create a digraph from input stream
             void addEdge(int v, int w)   add a directed edge v→w
Iterable<Integer> adj(int v)              vertices pointing from v
              int V()                     number of vertices
              int E()                     number of edges
          Digraph reverse()               reverse of this digraph
           String toString()              string representation
```
Data structure

the same as undirected graph: Adjacency-lists
![image](https://user-images.githubusercontent.com/52681995/229260706-59160b4a-5ba2-4973-a37f-2675b79a34d9.png)
**Java Implementation**
```
public class Digraph
{
   private final int V;
   private final Bag<Integer>[] adj;  // adjacency lists
   
   public Digraph(int V)
   {                                  // create empty digraph with V vertices
     this.V = V;
     adj = (Bag<Integer>[]) new Bag[V];
     for (int v = 0; v < V; v++)
       adj[v] = new Bag<Integer>();
   }

   public void addEdge(int v, int w)
   {
     adj[v].add(w);            // add edge v->w
   }

   public Iterable<Integer> adj(int v)
   { return adj[v]; }          // Itertor for vertices pointing from v
}
```
## Digraph Search
Goal: Find all vertices reachable from s along a directed path
![image](https://user-images.githubusercontent.com/52681995/229266624-fd64354c-f9eb-4b86-b136-46bc9e583a73.png)

Every undirected graph is a digraph (with edges in both directions)

So DFS and BFS are both digraph algorithm

### DFS in digraph
![image](https://user-images.githubusercontent.com/52681995/229266855-9cfc5b28-a3d2-461e-b781-f576a79b5e03.png)

```
public class DirectedDFS
{
   private boolean[] marked;      // true if path from s

   public DirectedDFS(Digraph G, int s)
   {
     marked = new boolean[G.V()]; // constructor marks vertices reachable from s
     dfs(G, s);
   }
   
   private void dfs(Digraph G, int v)
   { // recursive DFS does the work
     marked[v] = true;
     for (int w : G.adj(v))
       if (!marked[w]) dfs(G, w);
   }
    
   public boolean visited(int v)
   { return marked[v]; }   // client can ask whether any vertex is reachable from s
}
```
### BFS in digraph
![image](https://user-images.githubusercontent.com/52681995/229266870-949d3710-c5ed-41ca-b474-a86f34f6938c.png)
```
BFS (from source vertex s)
Put s onto a FIFO queue, and mark s as visited.
Repeat until the queue is empty:
 - remove the least recently added vertex v
 - for each unmarked vertex pointing from v:
 add to queue and mark as visited.
```
## topological sort
Goal: Given a set of tasks to be completed with precedence constraints, in which order should we schedule the tasks?

Digraph model: vertex = task; edge = precedence constraint.
![image](https://user-images.githubusercontent.com/52681995/229268085-4f7dd974-787c-4c99-a4ea-91ac7171271c.png)

Since we cannot do A before B and at the same time do B before A, the schedule is acyclic, the graph is

**Directed acyclic graph** all edges point upwards

No cycle exists

Run DFS, then return vertices in reverse postorder
![image](https://user-images.githubusercontent.com/52681995/229268261-a0ac2119-3bef-4e7a-8c20-9d953ac9a726.png)
Everytime a vertex has been done, put it into the stack,

After all vertices done, push the stack all and we got the topological sort order

Amazing......

**Java implementation**
```
public class DepthFirstOrder
{
   private boolean[] marked;
   private Stack<Integer> reversePost;
   
   public DepthFirstOrder(Digraph G)
   {
     reversePost = new Stack<Integer>();
     marked = new boolean[G.V()];
     for (int v = 0; v < G.V(); v++)
       if (!marked[v]) dfs(G, v);
   }

   private void dfs(Digraph G, int v)
   {
     marked[v] = true;
     for (int w : G.adj(v))
       if (!marked[w]) dfs(G, w);
     reversePost.push(v);
   }

   public Iterable<Integer> reversePost()
   { return reversePost; }
}
```
Correctness proof
![image](https://user-images.githubusercontent.com/52681995/229268524-cd04e2a3-22ad-4ee1-9a64-4e5a3217f93d.png)

## Strong Components
Definition: 

Strongly connected: Vertices v and w are strongly connected if there is both a directed path from v to w and a directed path from w to v.

Strong component: A strong component is a maximal subset of strongly-connected vertices
![image](https://user-images.githubusercontent.com/52681995/229271648-fe24b3fe-d1f7-4cd4-8aa5-259ba46d5af0.png)
Key property:

· v is strongly connected to v

· If v is strongly connected to w, then w is strongly connected to v

· If v is strongly connected to w and w to x, then v is strongly connected to x

### Kosaraju-Sharir algorithm
Reverse graph: Strong components in G are same as in reversed G (GR)

Kernel DAG: Contract each strong component into a single vertex

Idea: 

· Compute topological order (reverse postorder) in kernel DAG

· Run DFS, considering vertices in reverse topological order
![image](https://user-images.githubusercontent.com/52681995/229272112-0f5a282a-ff19-4db0-ab6e-2132955be7fe.png)

**Algorithm**
Phase1 Compute reverse postorder in GR

Phase2 Run DFS/BFS in G, visiting unmarked vertices in reverse postorder of GR
![image](https://user-images.githubusercontent.com/52681995/229272461-437364b1-d1e6-42f8-8c31-affe727d7ee0.png)
![image](https://user-images.githubusercontent.com/52681995/229272485-ac2b1243-4213-440c-af52-a0d7bda92554.png)

**Java implementation**
```
public class KosarajuSharirSCC
{
   private boolean marked[];
   private int[] id;
   private int count;
   
   public KosarajuSharirSCC(Digraph G)
   {
     marked = new boolean[G.V()];
     id = new int[G.V()];
     DepthFirstOrder dfs = new DepthFirstOrder(G.reverse());
     for (int v : dfs.reversePost())
     {
       if (!marked[v])
       {
          dfs(G, v);
          count++;
       }
     }
   }
    private void dfs(Digraph G, int v)
    {
      marked[v] = true;
      id[v] = count;
      for (int w : G.adj(v))
        if (!marked[w])
          dfs(G, w);
    }
    
    public boolean stronglyConnected(int v, int w)
    { return id[v] == id[w]; }
}
```

# Minimum Spanning Tree(MST)
Spanning Tree Definition: A spanning tree of G is a subgraph T that is both a tree(connected and acyclic) and spanning(includes all of the vertices)

MST Definition: Min weight spanning tree
![image](https://user-images.githubusercontent.com/52681995/230708145-41f44071-5f6d-48a5-9cd7-59df4168f7ab.png)

A MST must has V-1 edges

P.S. If the 24 path is also included, then it's not spanning tree because of the cycle. If the 5 path is abandoned, then it's also not because of the uncontinuity.

## Greedy Algorithm
I. For simplification, we assumpt edge weights are distinct and graph is connected, so the MST exists and is unique

** Cut property**

Def: A **cut** in a graph is a partition of its vertices into two (nonempty) sets.

Def: A crossing edge connects a vertex in one set with a vertex in the other

### Cut property 
Given any cut, the crossing edge of min weight is in the MST
![image](https://user-images.githubusercontent.com/52681995/230712745-f0390d32-beed-485d-83ee-b76447cdaf15.png)

P.S. 

1.all edges that ends with vertices from the two sets constitute the group of crossing edges

2.Among all the crossing edges, the shortest one is in the MST

Proof for Cut Property (Contradiction)
![image](https://user-images.githubusercontent.com/52681995/230713021-78938111-b740-4be4-b65a-e9c070782956.png)

### Greedy MST algorithm

* Start with all edges colored gray
* Find cut with no black crossing edges; color its min-weight edge black
* Repeat until V-1 edges are colored black

The paths colored black constitute the MST

II. Remove two simplifying assumptions

1. Edge weights are not all distinct

Greedy MST algorithm still correct

2. graph is not connected

Compute minimum spanning forest = MST of each component

## edge-weighted graph API
1. Edge API
```
public class Edge implements Comparable<Edge>
       Edge(int v, int w, double weight)   create a weighted edge v-w
   int either()                            either endpoint
   int other(int v)                        the endpoint that's not v
   int compareTo(Edge that)                compare this edge to that edge
double weight()                            the weight
String toString()                          string representation
```
![image](https://user-images.githubusercontent.com/52681995/230721081-b7b3a5e1-8304-4348-8d88-176baf5207ca.png)

Idiom for processing an edge e: int v = e.either(), w = e.other(v)

** Java Implementation **
```
public class Edge implements Comparable<Edge>
{
   private final int v, w;
   private final double weight;
   
   public Edge(int v, int w, double weight)
   {
     this.v = v;
     this.w = w;
     this.weight = weight;
   }
 
   public int either()
   { return v; }
 
   public int other(int vertex)
   {
     if (vertex == v) return w;
     else return v;
   }
   
   public int compareTo(Edge that)
   {
     if (this.weight < that.weight) return -1;
     else if (this.weight > that.weight) return +1;
     else return 0;
   }
}
```

2. Edge-weighted graph API
```
public class EdgeWeightedGraph
               EdgeWeightedGraph(int V)   create an empty graph with V vertices
               EdgeWeightedGraph(In in)   create a graph from input stream
          void addEdge(Edge e)            add weighted edge e to this graph
Iterable<Edge> adj(int v)                 edges incident to v
Iterable<Edge> edges()                    all edges in this graph
           int V()                        number of vertices
           int E()                        number of edges
        String toString()                 string representation
```
Allow self-loops and parallel edges

Edge-weighted graph: adjacenct-lists representation

Maintain vertex-indexed array of Edge lists

![image](https://user-images.githubusercontent.com/52681995/230721636-69961935-dc91-4466-b1b6-e319da3e3ed5.png)

adj[i] Bag contains every edge that take i as an endpoint

** java implementation **
```
public class EdgeWeightedGraph
{
   private final int V;
   private final Bag<Edge>[] adj;
   
   public EdgeWeightedGraph(int V)
   {
     this.V = V;
     adj = (Bag<Edge>[]) new Bag[V];
     for (int v = 0; v < V; v++)
       adj[v] = new Bag<Edge>();
   }

   public void addEdge(Edge e)
   {
     int v = e.either(), w = e.other(v);
     adj[v].add(e);
     adj[w].add(e);
   }

   public Iterable<Edge> adj(int v)
   { return adj[v]; }
}
```

3. Minimum spanning tree API
```
public class MST
               MST(EdgeWeightedGraph G)    constructor
Iterable<Edge> edges()                     edges in MST
        double weight()                    weight of MST
```
![image](https://user-images.githubusercontent.com/52681995/230721984-0e1759f0-7239-4c73-97da-124088d19e5d.png)

Client application:
![image](https://user-images.githubusercontent.com/52681995/230722009-c8c8eef4-2a5a-4a75-8478-dec953413c8b.png)

## Kruskal's Algorithm

Basic Rule: Consider edges in ascending order of weight, add next edge to tree T unless doing so would create a cycle.
![image](https://user-images.githubusercontent.com/52681995/230765662-fdf4dece-d095-4f8f-ba07-eeccbb09632c.png)

Check if cyclic: Union-Find Algorithm

* If v and w are already in the same set, then adding v-w would create a cycle
* To add v-w to T, merge sets containg v and w

** Java implementation **
```
public class KruskalMST
{
   private Queue<Edge> mst = new Queue<Edge>();
 
   public KruskalMST(EdgeWeightedGraph G)
   {
     MinPQ<Edge> pq = new MinPQ<Edge>();
     for (Edge e : G.edges())
       pq.insert(e);
     UF uf = new UF(G.V());
     while (!pq.isEmpty() && mst.size() < G.V()-1)
     {
       Edge e = pq.delMin();
       int v = e.either(), w = e.other(v);
       if (!uf.connected(v, w))
       {
         uf.union(v, w);
         mst.enqueue(e);
       }
     }
   }

   public Iterable<Edge> edges()
   { return mst; }
}
```

Running time analysis:
![image](https://user-images.githubusercontent.com/52681995/230765950-657a0f88-5a02-4d17-b8e4-181232f01ff2.png)

## Prim's Algorithm
Basic Rule:

* Start with vertex 0, add to priority queue all edges with adjacent vertices // Cut into two sets: 0 and other vertices

* Add to T the min weight edge with exactly one endpoint in T // Cut property, the min crossing edge is in the MST

* Add to priority queue all edges with that endpoint's adjacent vertices // First cut into two sets: 0 together with another endpoint and other vertices

* Repeat steps2-3 until V-1 edges // Cut and choose the min crossing edge repeatly

![image](https://user-images.githubusercontent.com/52681995/230770965-4fe0b698-1757-4836-9336-311181d1b626.png)

Proof:
![image](https://user-images.githubusercontent.com/52681995/230771079-f6019ba9-2052-4536-81cd-70f94441d586.png)

lazy implementation:

* Key = edge; priority = weight of edge.

* Delete-min to determine next edge e = v–w to add to T.

* Disregard if both endpoints v and w are marked (both in T).

* Otherwise, let w be the unmarked vertex (not in T ):

– add to PQ any edge incident to w (assuming other endpoint not in T)

– add e to T and mark w

![image](https://user-images.githubusercontent.com/52681995/230771384-31d9f884-d61b-476d-94e8-45ebfacdbcee.png)

** Java implementation **
```
public class LazyPrimMST
{
   private boolean[] marked; // MST vertices, to check if two endpoints are both in the MST
   private Queue<Edge> mst; // MST edges
   private MinPQ<Edge> pq; // PQ of edges, the adjacent edges
 
   public LazyPrimMST(WeightedGraph G)
   {
     pq = new MinPQ<Edge>();
     mst = new Queue<Edge>();
     marked = new boolean[G.V()];
     visit(G, 0);   // assume G is connected

     while (!pq.isEmpty() && mst.size() < G.V() - 1)
     {
       Edge e = pq.delMin();    // repeatedly delete the min weight edge e = v-w from PQ
       int v = e.either(), w = e.other(v);
       if (marked[v] && marked[w]) continue; // ignore if both endpoints in T
       mst.enqueue(e);  // add edge e to tree
       if (!marked[v]) visit(G, v);  // add v or w to tree
       if (!marked[w]) visit(G, w);
     }
   }
    
   private void visit(WeightedGraph G, int v)
   {
     marked[v] = true;           // add v to T
     for (Edge e : G.adj(v))     // for each edge e = v-w, add PQ if w not already in T
       if (!marked[e.other(v)])
         pq.insert(e);
   }
 
   public Iterable<Edge> mst()
   { return mst; }
}
```

Running time analysis:
![image](https://user-images.githubusercontent.com/52681995/230771735-f5bcefd5-63ea-4f01-a807-508c77d158da.png)

Since it's quite space-consuming, a better adaptation is implemented

** Eager solutioni **

Basic Rule:
Maintain a PQ of vertices connected by an edge to T, only the shortest edge connecting v to T is maintained

* Delete min vertex v and add its associated edge e = v–w to T.

* Update PQ by considering all edges e = v–x incident to v

– ignore if x is already in T

– add x to PQ if not already on it

– decrease priority of x if v–x becomes shortest edge connecting x to T

Demo:

* Start with vertex 0 and greedily grow tree T.

* Add to T the min weight edge with exactly one endpoint in T.

* Repeat until V - 1 edges.

![image](https://user-images.githubusercontent.com/52681995/230772054-ca8cc473-d93f-4914-b254-7c872808e0c8.png)

### Indexed priority queue
Associate an index between 0 and N - 1 with each key in a priority queue.

・Client can insert and delete-the-minimum.

・Client can change the key by specifying the index.
```
public class IndexMinPQ<Key extends Comparable<Key>>
        IndexMinPQ(int N)             create indexed priority queue with indices 0, 1, …, N-1
   void insert(int i, Key key)        associate key with index i
   void decreaseKey(int i, Key key)   decrease the key associated with index i
boolean contains(int i)               is i an index on the priority queue?
    int delMin()                      remove a minimal key and return its
associated index
boolean isEmpty()                     is the priority queue empty?
    int size()                        number of entries in the priority queue
```
** Implementation **


 索引优先队列的核心是维护pm[]和im[]数组，而优先队列的核心是不断交换或调整heap中实际元素；索引优先队列无需对实际元素进行操作，实际上IPQ操作对象为数组的索引号(比如vals[]数组)，通过维护pm[]和im[]数组达到索引化，从而让优先队列的访问更加灵活。

​ pm[]数组，pm(position map)数组实际上映射的是vals数组索引在二叉树上节点的序列号，形象记忆为KN(KeyIndex–>NodeIndex)，通过pm映射，我们可以立即找到某个values的keyindex在优先队列中的节点位置。

​ im[]数组，im(inverse map)实际上是把二叉树上节点的序列号映射到vals数组的索引，形象记忆为(NK)(NodeIndex–>KeyIndex)，通过im映射，我们可以立即找到某个二叉树上节点序列号所对应的keyindex.

![image](https://user-images.githubusercontent.com/52681995/230773562-175782c0-03ba-4ba0-9189-a7fe4ecee01e.png)

比如第一列，数组[0]储存的值为3，该值在二叉树的第2位；二叉树的第0位，储存的index为7，至于index7对应的value，则通过数组[7]直接得到。

# Shortest Paths

Def: Given an edge-weighted digraph, find the shortest path from s to t

Which vertices?

* Single sourse: from one vertex s to every other vertex

* Source-sink: from one vertex s to another t

* All pairs: between all pairs of vertices

Simplifying assumption: Shortest paths from s to each vertex v exist

## API
1. DirectedEdge
```
public class DirectedEdge
       DirectedEdge(int v, int w, double weight)   weighted edge v→w
   int from()                                      vertex v
   int to()                                        vertex w
double weight()                                    weight of this edge
String toString()                                  string representation
```

Idiom for processing an edge e: int v = e.from(), w = e.to()

** Java Implementation **
```
public class DirectedEdge
{
   private final int v, w;
   private final double weight;
 
   public DirectedEdge(int v, int w, double weight)
   {
     this.v = v;
     this.w = w;
     this.weight = weight;
   }

   public int from()
   { return v; }
 
   public int to()
   { return w; }
 
   public int weight()
   { return weight; }
}
```
2. EdgeWeightedDigraph
```
public class EdgeWeightedDigraph
                       EdgeWeightedDigraph(int V)   edge-weighted digraph with V vertices
                       EdgeWeightedDigraph(In in)   edge-weighted digraph from input stream
                  void addEdge(DirectedEdge e)      add weighted directed edge e
Iterable<DirectedEdge> adj(int v)                   edges pointing from v
                   int V()                          number of vertices
                   int E()                          number of edges
Iterable<DirectedEdge> edges()                      all edges
                String toString()                   string representation
```
Data Structure: still adjacency-lists

** Java Implementation **
```
public class EdgeWeightedDigraph
{
   private final int V;
   private final Bag<DirectedEdge>[] adj;
 
   public EdgeWeightedDigraph(int V)
   {
     this.V = V;
     adj = (Bag<DirectedEdge>[]) new Bag[V];
     for (int v = 0; v < V; v++)
       adj[v] = new Bag<DirectedEdge>();
    }
 
   public void addEdge(DirectedEdge e)
   {
     int v = e.from();
     adj[v].add(e);
   }

   public Iterable<DirectedEdge> adj(int v)
   { return adj[v]; }
}
```

3. Single-source shortest paths

Goal: Find the shortest path from s to every other vertex
```
public class SP
                        SP(EdgeWeightedDigraph G, int s)   shortest paths from s in graph G
                        double distTo(int v)               length of shortest path from s to v
Iterable <DirectedEdge> pathTo(int v)                      shortest path from s to v
                boolean hasPathTo(int v)                   is there a path from s to v?
```
## Shortest-Paths properties

1.Data structure for single-sourse shortest paths:

Represent the SPT(shortest-paths tree) with two vertex-indexed arrays:

* distTo[v] is length of shortest path from s to v

* edgeTo[v] is last edge on shortest path from s to v

![image](https://user-images.githubusercontent.com/52681995/231031808-34422493-4709-455a-817d-91becae6f387.png)
```
 public double distTo(int v)
 { return distTo[v]; }
 
 public Iterable<DirectedEdge> pathTo(int v)
 {
   Stack<DirectedEdge> path = new Stack<DirectedEdge>();
   for (DirectedEdge e = edgeTo[v]; e != null; e = edgeTo[e.from()])
     path.push(e);
   return path;
 }
```
2. Edge relaxation

Relax edge e = v -> w

distTo[v],distTo[w] is length of shortest known path from s to v and w

edgeTo[w] is last edge on shortest known path from s to w

if distTo[w] > distTo[v]+edgeTo[w], means we find a shorter path from s to w, which is the path s to v + the path v to w.

then we update both distTo[w] and edgeTo[w]

![image](https://user-images.githubusercontent.com/52681995/231032760-c0ae4cc0-4b72-4452-8713-f52040f8850a.png)

```
 private void relax(DirectedEdge e)
 {
   int v = e.from(), w = e.to();
   if (distTo[w] > distTo[v] + e.weight())
   {
    distTo[w] = distTo[v] + e.weight();
    edgeTo[w] = e;
   }
 }
```

3.Generic shortest-paths algorithm
```
Generic algorithm (to compute SPT from s)
Initialize distTo[s] = 0 and distTo[v] = ∞ for all other vertices.
Repeat until optimality conditions are satisfied:
 - Relax any edge.
```

## Dijkstra's algorithm
* Consider vertices in increasing order of distance from s (non-tree vertex with the lowest distTo[] value).

* Add vertex to tree and relax all edges pointing from that vertex.

![image](https://user-images.githubusercontent.com/52681995/231036458-8029fb11-de80-4618-8585-643b7bfe3ebb.png)

Start from 0, 
![image](https://user-images.githubusercontent.com/52681995/231036652-486bdc71-8397-452f-b46a-c25c6efc5e7c.png)

Since the shortest distTo[i] is 1
![image](https://user-images.githubusercontent.com/52681995/231037133-2a0fd3af-0c6f-40fe-93f1-694a77fb0ac0.png)

Repeat, then finally
![image](https://user-images.githubusercontent.com/52681995/231036566-0ecbb41b-7557-4356-9042-4677bd2211e3.png)

** Java implementation**
```
public class DijkstraSP
{
  private DirectedEdge[] edgeTo;
  private double[] distTo;
  private IndexMinPQ<Double> pq;
 
  public DijkstraSP(EdgeWeightedDigraph G, int s)
  {
    edgeTo = new DirectedEdge[G.V()];
    distTo = new double[G.V()];
    pq = new IndexMinPQ<Double>(G.V());

    for (int v = 0; v < G.V(); v++)
      distTo[v] = Double.POSITIVE_INFINITY;
    distTo[s] = 0.0;

    pq.insert(s, 0.0);
    while (!pq.isEmpty())
    {
      int v = pq.delMin();
      for (DirectedEdge e : G.adj(v))
     relax(e);
    }
  }

  private void relax(DirectedEdge e)
  {
    int v = e.from(), w = e.to();
    if (distTo[w] > distTo[v] + e.weight())
    {
      distTo[w] = distTo[v] + e.weight();
      edgeTo[w] = e;
      if (pq.contains(w)) pq.decreaseKey(w, distTo[w]);
      else                pq.insert (w, distTo[w]);
    }
  }
}
```

Little quiz:
![image](https://user-images.githubusercontent.com/52681995/231059546-d0bdf258-8dad-451f-bf0c-f5042f21096b.png)

## Edge-Weighted DAGs

Suppose that an edge-weighted digraph has no directed cycles. We use a simpler algorithm towards SPT

* Consider vertices in ** topological order **

* Relax all edges pointing from that vertex

Proposition: Topological sort algorithm cumputes SPT in any edge-weighted DAG in time proportional to E+V

Pf:

* Each edge e = v→w is relaxed exactly once (when v is relaxed), leaving distTo[w] ≤ distTo[v] + e.weight().

* Inequality holds until algorithm terminates because:

– distTo[w] cannot increase // distTo[] values are monotone decreasing

– distTo[v] will not change // because of topological order, no edge pointing to v will be relaxed after v is relaxed

* Thus, upon termination, shortest-paths optimality conditions hold.

** Java implementation **
```
public class AcyclicSP
{
   private DirectedEdge[] edgeTo;
   private double[] distTo;
 
   public AcyclicSP(EdgeWeightedDigraph G, int s)
   {
     edgeTo = new DirectedEdge[G.V()];
     distTo = new double[G.V()];
 
     for (int v = 0; v < G.V(); v++)
       distTo[v] = Double.POSITIVE_INFINITY;
     distTo[s] = 0.0;

     Topological topological = new Topological(G);
     for (int v : topological.order())
       for (DirectedEdge e : G.adj(v))
         relax(e);
    }
}
```
### Typical Applications
1.Content-aware resizing

Seam carving: Resize an image without distortion for display on cell phones and web browsers

To find vertical seam:

・Grid DAG: vertex = pixel; edge = from pixel to 3 downward neighbors.

・Weight of pixel = energy function of 8 neighboring pixels.

・Seam = shortest path (sum of vertex weights) from top to bottom.
![image](https://user-images.githubusercontent.com/52681995/231141469-96e36ea6-16c1-4ff8-a85a-e337b6097b43.png)

To remove vertical seam: Delete pixels on seam (one in each row)

2. Longest paths in edge-weighted DAGs

Negate all weights so the problems turn into shortest paths problem
![image](https://user-images.githubusercontent.com/52681995/231146970-e8c77929-0872-46d5-8c5a-653c2fd0234f.png)

3. Parallel job scheduling

Given a set of jobs with durations and precedence constraints, schedule the jobs (by finding a start time for each) so as to achieve the minimum completion time, while respecting the constraints.(DAG)
![image](https://user-images.githubusercontent.com/52681995/231148293-f9cca1d1-9e1e-4cb6-bd4c-f8aa4b201fec.png)

change into longest path problem:

* Source and sink vertices.

* Two vertices (begin and end) for each job.

* Three edges for each job.

– begin to end (weighted by duration)

– source to begin (0 weight)

– end to sink (0 weight)

* One edge for each precedence constraint (0 weight).
![image](https://user-images.githubusercontent.com/52681995/231148510-85bf2057-8967-4fda-895c-3ccae64b8250.png)

## Negative Weights

** Shortest paths summary **
1. Dijkstra Algorithm

* Nearly linear-time when weights are nonnegative

* Generalization encompasses DFS, BFS, and Prim

* Doesn't work when negative edge exists

![image](https://user-images.githubusercontent.com/52681995/231324961-4b3eb619-2bc7-4efa-b650-2769e090b42a.png)

Negative cycle: a directed cycle whose sum of edge weights is negative

![image](https://user-images.githubusercontent.com/52681995/231324990-9e7164fa-5e81-47f0-8038-e14e28931ea7.png)

2. Acyclic edge-weighted digraphs

* Arise in applicationss

* Faster than Dijkstra's algorithm

* Negative weights are no problem

A SPT exists iff no negative cycles (assuming all vertices reachable from s)

3. Bellman-Ford

* If no negative cycles, can find shortest paths

* If negative cycles, can find one via Bellman-Ford

1. Basic Rule:
Initialize distTo[s] = 0 and distTo[v] = ∞ for all other vertices.
Repeat V times:
 - Relax all E edges.

Java implementation
```
for (int i = 0; i < G.V(); i++)     // relax V times
  for (int v = 0; v < G.V(); v++)   // relax each edge
    for (DirectedEdge e : G.adj(v))
      relax(e);
```

If distTo[v] does not change during pass i, no need to relax any edge pointing from v in pass i+1

FIFO implementation: Maintain queue of vertices whose distTo[] changed

2. Finding a negative cycle

If there is a negative cylce, Bellman-Ford gets stuck in loop, updating distTo[] and edgeTo[] entries of vertices in the cycle

![image](https://user-images.githubusercontent.com/52681995/231409381-d9c3f691-5580-4058-bd78-34590581b55b.png)

### Negative cycle application
Arbitrage Detection

Given table of exchange rates, is there an arbitrage opportunity?

![image](https://user-images.githubusercontent.com/52681995/231409920-f2682c20-f523-4874-99d5-67e6caeacb0e.png)

Currency exchange graph

* Vertex = currency.

* Edge = transaction, with weight equal to exchange rate.

* Find a directed cycle whose product of edge weights is > 1.

![image](https://user-images.githubusercontent.com/52681995/231410586-775b3cfd-8467-4338-9b03-ef89d7d70122.png)

* Let weight of edge v→w be - ln (exchange rate from currency v to w).

* Multiplication turns to addition; > 1 turns to < 0.

* Find a directed cycle whose sum of edge weights is < 0 (negative cycle).

![image](https://user-images.githubusercontent.com/52681995/231411117-b5812116-7445-4511-9bc4-bc547f66c193.png)

# Mincut & Maxflow

1.Mincut: 

In an edge-weighted digraph, source vertex _s_, and target vertex _t_

Cut the digraph into two disjoint sets, with _s_ in one set A and _t_ in the other set B

Capacity is the sum of the capacities of the edges from A to B (don't count edges from B to A)

**Mincut Problem**: Find a cut of minimum capacity
![image](https://user-images.githubusercontent.com/52681995/232706704-d2821a06-b628-4a63-929b-6e5f3ea02b7d.png)
![image](https://user-images.githubusercontent.com/52681995/232706832-2c0128ee-ff82-4a8f-8eef-472674cc5dee.png)

Application:

(1)Cut supplies (if cold war turns into real war)
![image](https://user-images.githubusercontent.com/52681995/232708325-26da0667-83d3-41f9-9355-4bbdfc82326d.png)

(2)Government-in-power's goal (Cut off coommunication to set of people)
![image](https://user-images.githubusercontent.com/52681995/232708571-b35eb7ac-0835-42de-ac61-296254b5e43b.png)

2.Maxflow:

Inflow = outflow at every vertex (except s and t)
![image](https://user-images.githubusercontent.com/52681995/232708759-b11bfc07-f2ce-418f-b8b5-2f99aeeb5b61.png)

Value: the value of a flow is the inflow at t (in example above, it's 5+10+10=25)

**Maxflow problem**: Find a flow of maximum value
![image](https://user-images.githubusercontent.com/52681995/232709757-e88161b3-df55-4c2e-a2fc-57570a29f961.png)

Application:

(1)Maximize flow of supplies to Eastern Europe

![image](https://user-images.githubusercontent.com/52681995/232710011-7ad5d339-b370-41ac-9c25-23320e914040.png)

## Ford-Fulkerson algorithm

(1)Initialization: start with 0 flow

![image](https://user-images.githubusercontent.com/52681995/232715651-aff96595-d44c-45a4-a3f1-703f68e364e4.png)

(2)Increase flow along augmenting paths

Augmenting path: An undirected path from s to t such that:

* Can increase flow on forward edges (if it's not full)

* Can decrease flow on backward edges (if it's not empty) 

![image](https://user-images.githubusercontent.com/52681995/232716539-9f5bd29b-9c01-4f57-b57a-46b054ae1bd7.png)
![image](https://user-images.githubusercontent.com/52681995/232716619-f33f94e3-00e9-4f14-915c-0f9b1565b55a.png)
![image](https://user-images.githubusercontent.com/52681995/232716689-fbfc4708-db5c-4b7c-b4e7-667890b4c212.png)
![image](https://user-images.githubusercontent.com/52681995/232716734-82bbc372-0603-41da-b15a-f577b94147f0.png)

(3)Termination: when all paths from s to t are blocked by either a full forward edge or an empty backward edge

Quiz:
![image](https://user-images.githubusercontent.com/52681995/232714924-c7b6a65d-2bab-48c8-816f-caf414dcca67.png)

## Maxflow-Mincut Theorem

**Net flow across**: For a cut (A,B), (the sum of the flows on its edges from A to B) minus (the sum of the flows on its edges from B to A)

**Flow-value lemma**: _f_ be any flow, (A,B) be any cut. net flow across(A,B) = value of f

![image](https://user-images.githubusercontent.com/52681995/232737433-47d35e80-6088-4ec9-9fca-27de227cc90f.png)

Pf: By induction on the size of B

* Base case: B = {t}, and A contains all other vertices, obviously the net flow across = the value of f

Since inflow = outflow for any vertex, when move any vertex from A to B, the net flow across always = the value of f

Corollary: Outflow from s = inflow to t = value of flow

**Weak duality**: _f_ be any flow, (A,B) be any cut, the value of the flow ≤ the capacity of the cut

Pf: Value of flow f = net flow across cut (A, B) ≤ capacity of cut (A, B)

**Augmenting path theorem**: A flow _f_ is a maxflow iff no augmenting paths

**Maxflow-mincut theorem**: Value of the maxflow = capacity of mincut

Pf.The following three conditions are equivalent for any flow _f_:

i. If there exists a cut whose capacity = the value of the flow _f_  (Mincut is that cut! Since capacity always ≥ the value of the flow)

↓

ii. _f_ is a maxflow (since the value of any flow _f'_ ≤ capacity of (A, B) = value of _f_)

↓

iii. There is no augmenting path with respect to _f_ (Suppose that there is an augmenting path with respect to f. We can improve flow _f_ by sending flow along this path.)

↓

i. a cut whose capacity = the value of the flow _f_

Let (A, B) be a cut where A is the set of vertices connected to s by an undirected path with no full forward or empty backward edges.

・By definition, s is in A; since no augmenting path, t is in B.

・**Capacity of cut = net flow across cut(forward edges full, backward edges empty)** = value of flow f

**Computing a mincut from a maxflow**

Since capacity always ≥ the value of the flow, mincut is the cut whose capacity = the value of the maxflow

By augmenting path theorem, no augmenting paths with respect to _f_.

Compute A = set of vertices connected to s by an undirected path with no full forward or empty backward edges. (At that time, its capacity = net flow across = the value of the flow)

![image](https://user-images.githubusercontent.com/52681995/232992970-138e9b66-e6e2-44f7-8f80-f7d2de84214f.png)

## Java Implementation

(1)
** Flow edge data type **

Four components for the edge: flow(f), capacity(c), v, w
![image](https://user-images.githubusercontent.com/52681995/233008847-e361050e-5443-4f59-a7e8-d20a58241070.png)

** Residual network **

Residual capacity

* Forward edge: residual capacity = c- f

* Backward edge: residual capacity = f

![image](https://user-images.githubusercontent.com/52681995/233009439-25ba6c76-ea2a-4a04-9224-36e8755a5490.png)

Change original network into residual network, so that change the undirected augmenting paths into directed ones

![image](https://user-images.githubusercontent.com/52681995/233010170-6b08fb01-7a8c-4904-9c92-5f47c20fd155.png)

** Flow edge API **
```
public class FlowEdge
       FlowEdge(int v, int w, double capacity)  create a flow edge v→w
   int from()                             vertex this edge points from
   int to()                               vertex this edge points to
   int other(int v)                       other endpoint 
double capacity()                         capacity of this edge
double flow()                             flow in this edge
double residualCapacityTo(int v)          residual capacity toward v
  void addResidualFlowTo(int v, double delta) add delta flow toward v
String toString()                         string representation
```

**Flow edge Java Implementation**
```
public class FlowEdge
{
   private final int v, w; // from and to
   private final double capacity; // capacity
   private double flow; // flow variable(mutable)
 
   public FlowEdge(int v, int w, double capacity)
   {
     this.v = v;
     this.w = w;
     this.capacity = capacity;
   }

   public int from() { return v; }
   public int to() { return w; }
   public double capacity() { return capacity; }
   public double flow() { return flow; }
   
   public int other(int vertex)
   {
     if (vertex == v) return w;
     else if (vertex == w) return v;
     else throw new RuntimeException("Illegal endpoint");
   }
 
   public double residualCapacityTo(int vertex)
   {
     if (vertex == v) return flow;
     else if (vertex == w) return capacity - flow;
     else throw new IllegalArgumentException();
   }

   public void addResidualFlowTo(int vertex, double delta)
   {
     if (vertex == v) flow -= delta;   // backward edge
     else if (vertex == w) flow += delta;  // forward edge
     else throw new IllegalArgumentException();
   } 
}
```
(2)
**Flow network API**
```
public class FlowNetwork
                   FlowNetwork(int V)   create an empty flow network with V vertices
                   FlowNetwork(In in)   construct flow network input stream
              void addEdge(FlowEdge e)  add flow edge e to this flow network
Iterable<FlowEdge> adj(int v)          forward and backward edges incident to v
Iterable<FlowEdge> edges()             all edges in this flow network
               int V()                 number of vertices
               int E()                 number of edges
            String toString()          string representation
```

** Flow network Java Implementation **
```
public class FlowNetwork
{
// same as EdgeWeightedGraph,but adjacency lists of FlowEdges instead of Edges

   private final int V;
   private Bag<FlowEdge>[] adj;

   public FlowNetwork(int V)
   {
     this.V = V;
     adj = (Bag<FlowEdge>[]) new Bag[V];
     for (int v = 0; v < V; v++)
       adj[v] = new Bag<FlowEdge>();
   }
 
   public void addEdge(FlowEdge e)
   {
     int v = e.from();
     int w = e.to();
     adj[v].add(e);  // add forward edge
     adj[w].add(e);  // add backward edge
   }
 
   public Iterable<FlowEdge> adj(int v)
   { return adj[v]; }
} 
```
Adjacency-lists representation
![image](https://user-images.githubusercontent.com/52681995/233013204-85cf51cf-7c35-44e2-a70f-62af2c8b5545.png)

** Ford-Fulkerson Java Implementation **
```
public class FordFulkerson
{
 private boolean[] marked; // true if s->v path in residual network
 private FlowEdge[] edgeTo; // last edge on s->v path
 private double value; // value of flow
 
 public FordFulkerson(FlowNetwork G, int s, int t)
 {
   value = 0.0;
   while (hasAugmentingPath(G, s, t))
   {
     double bottle = Double.POSITIVE_INFINITY;
     for (int v = t; v != s; v = edgeTo[v].other(v))  // compute bottleneck capacity
       bottle = Math.min(bottle, edgeTo[v].residualCapacityTo(v));
 
     for (int v = t; v != s; v = edgeTo[v].other(v))  // augment flow
       edgeTo[v].addResidualFlowTo(v, bottle);

     value += bottle;
   }
 }

 private boolean hasAugmentingPath(FlowNetwork G, int s, int t)
 { 
   edgeTo = new FlowEdge[G.V()];
   marked = new boolean[G.V()];
 
   Queue<Integer> queue = new Queue<Integer>();
   queue.enqueue(s);
   marked[s] = true;
   while (!queue.isEmpty())
   {
     int v = queue.dequeue();
 
     for (FlowEdge e : G.adj(v))
     {
       int w = e.other(v);
       if (e.residualCapacityTo(w) > 0 && !marked[w]) // found path from s to w in the residual network?
       {
         edgeTo[w] = e;
         marked[w] = true;  // save last edge on path to w; mark w; add w to the queue
         queue.enqueue(w);
       }
     }
   }

   return marked[t];  // is t reachable from s in residual network?
 }
}

 public double value()
 { return value; }

 public boolean inCut(int v)
 { return marked[v]; }
}
```

## Applications






















