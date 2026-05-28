# linked-list

class Node:
    # Creates a single node for the linked list
    def __init__(self, value):
        self.data = value      # Stores the value inside the node
        self.next = None       # Points to the next node


class LinkedList:
    
    # Creates an empty linked list
    def __init__(self):
        self.head = None

    # Inserts a node at the beginning of the list
    def addToBeginning(self, value):
        newNode = Node(value)        
        newNode.next = self.head      
        self.head = newNode         

    # Inserts a node at a specific position
    def addAtPosition(self, value, index):
        
        # If index is 0, insert at the beginning
        if index == 0:
            self.addToBeginning(value)
            return

        newNode = Node(value)          # Create a new node
        currentNode = self.head        # Start traversal from the head
        count = 0

        # Move to the node before the desired index
        while currentNode is not None and count < index - 1:
            currentNode = currentNode.next
            count += 1

        # Check if the index is invalid
        if currentNode is None:
            print("Index not found.")
            return

        # Insert the new node into the list
        newNode.next = currentNode.next
        currentNode.next = newNode

    # Adds a node to the end of the list
    def addToEnd(self, value):
        newNode = Node(value)          # Create a new node

        # If the list is empty, make new node the head
        if not self.head:
            self.head = newNode
            return

        currentNode = self.head

        # Traverse to the last node
        while currentNode.next is not None:
            currentNode = currentNode.next

        # Link last node to the new node
        currentNode.next = newNode

    # Updates the value of a node at a given index
    def changeNode(self, value, index):
        currentNode = self.head
        count = 0

        # Traverse until reaching the target index
        while currentNode is not None and count != index:
            currentNode = currentNode.next
            count += 1

        # Check if index exists
        if currentNode is None:
            print("Index not found.")
        else:
            currentNode.data = value   # Update node value

    # Removes the first node in the list
    def deleteFirst(self):
        
        # Make the second node the new head
        if self.head is not None:
            self.head = self.head.next

    # Displays all nodes in the linked list
    def display(self):
        currentNode = self.head

        # Traverse and print each node
        while currentNode:
            print(currentNode.data, end=" -> ")
            currentNode = currentNode.next

        # Marks the end of the list
        print("None")

#Driver code
namesList = LinkedList()

# Inserting nodes into the linked list
namesList.addToBeginning("Caleb")
namesList.addAtPosition("Wes", 1)
namesList.addAtPosition("Andrew", 2)
namesList.addAtPosition("Tyler", 3)
namesList.addAtPosition("Dylan", 4)
namesList.addAtPosition("Abraham", 5)
namesList.addAtPosition("Alex", 6)
namesList.addAtPosition("Chris", 7)
namesList.addAtPosition("Brandon", 8)
namesList.addToEnd("Martins")

# Print the final linked list
namesList.display()
