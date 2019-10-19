# Linked Lists
A **Linked List** is a sequence of Nodes that are connected/linked to each other. The most defining feature of a Linked List is that each node references the next node in the link. 
- Linked Lists are linear data structures; which means that there is a sequence and an order to how they are constructed and traversed. 
- Picture linear data structure like a game of hopscotch: in order to get to the end of the list, we have to go through all the items of the list in a **sequential order**. 

- Arrays and linked lists are similar in that "order matters" in both of these structures, but what makes them different? 

### Memory Management
- Linked lists are dynamic data structures, which can shrink and grow in memory; it doesn't need a set amount of memory to be allocated in order to exist, its size and shape can change, and the amount of memory it needs can change as well. 
- When an array is created, it needs a certain amount of memory. If we had 7 letters that we needed to store in an array, we would need 7 bytes of memory to represent that array. 
- When a linked list is born, it doesn't need 7 bytes of memory all in one place. The memory they use can be scattered throughout. 

### 2 types of Linked Lists
- **Singly**- refers to the number of references the node has. A Singly linked list means that there is only one reference, and the reference points to the next node in a linked list.
- **Doubly**- refers to there being two references within the node. A Doubly linked list means that there is a reference to both the "next" and "previous" node. 

- **Nodes** are the individual items/links that live in a linked list. Each node contains the data for each link. 