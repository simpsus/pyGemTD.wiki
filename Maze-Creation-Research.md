# Genetic Algorithm

Let the grid be a n x n square and valid(grid) a function

valid(grid) returns true if the grid provides access to all waypoints

## Individual Representation

An individual can be a square binary array of size n. 0 means that there is no block, 1 means an impassable block.

## Mutation

Flipping positions of the grid

## Offspring Generation

Method A) combining matrix slices (eg quarters). Expected to provide very bad results as local optimums (in one square) will not combine to a global optimum. 