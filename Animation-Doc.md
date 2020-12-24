This will be an in-depth doc on the animation feature of this site to help gauge how we can tackle any generalized case.

# Animation Requirements
## Auto-play
* When animation mode is off, only play button should be visible. Everything else is grayed out. 

# Animation Log
This will be a modal that can be moved around the screen. Will consist of information necessary for the user to understand the steps in the animation process for their specific visualization.
# Animation Log Per Page
## Binary Tree
### Traversal

## Binary Search Tree
### Insertion
* Step format: \d (i.e. insertion value) [<>] \d (i.e. current node value). Go (left | right).

# Animation Descriptions Per Page
## Binary Tree
### Traversal
* Bordered animation element moves around the screen based on a series of steps.

## Binary Search Tree
### Insertion
* Animation element moves around the screen based on a series of steps. Will alwaysbe positioned above the current node.
### Search
* Bordered animation element moves around the screen based on a series of steps. (Similar to binary tree traversal)
### Deletion
* Bordered animation element moves around the screen based on a series of steps. 
* When node is found, replace current node value with inorder successor, and delete inorder successor node (i.e. fade out then replace tree)


# Requirements
* Every animation is a react-spring script that consists of steps.
* Every step consists of list of elements that are being animated and what its "animation variable" is animating to.
    * So basically every element has an "animation variable" that's defined in the beginning. In the case of the tree traversal element, its animation variable is xy, a list containing x and y values.
    * **NOTE**: This makes it such that elements will animate at the same speed at all times. Think it's okay in our case.
# Unknowns/questions
* For binary tree traversal, does going back up a node to get to the next step count as a step in itself?
