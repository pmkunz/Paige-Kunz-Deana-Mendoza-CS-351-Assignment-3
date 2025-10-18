Paige Kunz & Deana Mendoza

Overview:

    Files:
        - BFS.txt has the output from our Breadth-First Search
        - DFS.txt has the output from our Depth-First Search
        - graph_impl.py is the implementation of our graph structure
        - graph_interfaces.py has the interface definitions we use in our implementation. 
        - graph.txt has the source, destination, highway, and distance used for the mapping of our vertex locations.
        - old_graph.py 
        - program.py holds our implementation of our Breadth-First Search and Depth-First Search and is where we run our program.
        - README.md is where we describe our implementation.

    How to run our program:
        - Run program.py, which will then prompt for user-input for the start vertex. 
        - After entering the vertex name, the DFS traversal and BFS traversal will be printed in the terminal as well as in the BFS.txt and DFS.txt files respectively.

        -If there is an issue with running our program, you may need to first run this in the terminal: cd "C:\Users\YourName\Downloads\CS-351-Assignment-3-main"
        - And then you can run python program.py

Description of our implementation:

    This project implements two graph traversal algorithms: Breadth-First Search and Depth-First Search. BFS works by exploring vertices level by level, starting from the given source vertex and visiting its immediate neighbors. DFS works by visiting each vertex along a path as deeply as possible before backtracking.

    Our program is structured using interfaces IGraph, IVertex, and IEdge. Each component of the graph- the vertices, edges, and graph itself- is each represented as a class with their own attribtues and methods to manage connetions as we traverse the path. 

Any assumptions or design decisions we made?
    - Each edge goes from a source vertex to a destination vertex, rather than going both ways
    - We did not necessarily always check for duplicates
    - For our own readabilty we didn't use list comprehension, which made our code more lengthy in some areas
    - We named our variables to give context as to what is happening 
    - We added docstrings for each function/method, as well as some other commentary throughout our code
