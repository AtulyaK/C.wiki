This has the information related to my Linked List template work under linked-list/ folder and involving the files:
* test_template.c
* template.c
* template.h
* corresponding object files and main_template executable

***

Goals:
1. Learn and Understand Linked Lists
2. Practice pointers

***
Functions:
* node_t * create_node(int value)
> * Functionality: Creating a node for a Linked List
> * Returns: The node created
> * Parameters: An integer named value to be associated with node created
* node_t * add_node(node_t * node, node_t * head):
> * Functionality: Add a node to the end of a Linked List given the head
> * Returns: The head of the Linked List
> * Parameters: Node to Be added, Head Node of List
* node_t * delete_node(node_t * node, node_t * head):
> * Functionality: Delete a node in a Linked List given the head
> * Returns: The head of the Linked List
> * Parameters: Node to Be added, Head Node of List
***
GCC commands to compile and link program:
* gcc test_template.c -Wall -Werror -std=c17 -c -g -o test_template.o
* gcc template.c -c -Wall -Werror -std=c17 -g -o template.o
* gcc test_template.o template.o -o main_template
* ./main_template

***