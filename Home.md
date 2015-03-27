Implement indexed priority queues. A binary heap is used to store the elements.  If an element x moves to a new index i, then you must call x.putIndex(i) to inform the element of its location in the heap.  The function decreaseKey will be called with the index of the element whose key has decreased, and the heap order needs to be restored at that index.
Implement Prim's algorithm using this indexed priority queue



•	Indexed Priority queue represents binary Min-heap structure. Every vertex in graph is an element in a priority queue and every vertex has name, weight, Edge Adjacency list and Index in the priority queue.
•	Index value gives the access to the element in the queue in O (1) time. 
•	Main functionality includes decrease key, percolate up, percolate down, DeleteMin for  priority queue
•	Decrease key will be called in prim’s algorithm when node key of the vertex is reduced (In this implementation key is weight that is associated with vertex).
•	Decrease key will restore heap order property after the priority of x has decreased. It will call percolate up function which restores the heap property.
•	DeleteMin function removes the 1st node of the heap (minimum weight node) and then call Percolate down because Heap order may be violated. 



Minimum Edge weight Data Structure	 Time Complexity
Adjacency Matrix, searching	O(|V*V|)
Binary Heap and adjacency List	O(E log V)


File Name	Vertices 	Edges	WMST	 Time Taken
Prim1 	50	140	84950	0mSec
Prim2	100	284	110419	3mSec
Prim3	200	580	153534	4mSec
Prim-ck	100000 	299971	3384476	220mSec

