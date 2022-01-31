## How do I know where to write my answers?

You can edit anything except the name of the function

## What do I actually need to do in a PCE?

The core task of a PCE exercise is writing your code in a function, so you need to know a bit about functions (more on this in the first couple weeks of class)

Functions are basically machines that take some input(s), do some operations on the input(s), and then produce an output.

In Python, functions consist of three main components:
1. Parameters: what are the main input variables your function will be manipulating?
2. Body of the function: what operations will your function be performing on/with the input variables?
3. Return value: what will your function's _output _be (i.e., what will come out of the function to the code that is calling the function)?

As a super simple example, the following function minus() has input parameters x and y, a _body _of code that subtracts y from x and stores the result in the variable result, and a return value that is the value of the variable result. 

[ ] insert image here from the Google Doc
    
Each exercise you'll want to
1. Check that you have appropriate parameters in your function definition
2. Write code to go in the body of the function, to do the thing that the function is meant to do with the input variables
3. Check that you have an appropriate return values defined
4. Test that your function is working, using the cell that is headed by the comment "test your function here". Feel free to edit this cell however you like! Or add new cells to test the function more or prototype other.
5. Make sure Python "remembers" your definition of the function by running the function definition cell. When you run the cell with the function definition in it, you're "saving" the function so Python can use it when the function is "called"
6. Test your function's correctness against the autograder cell. This cell "calls" the function, by giving it arguments, which are the input values that will be "slotted into" the parameters of the function. Make sure the arguments are defined before you tell Python to give it to the function! Often we will do something with the return value.