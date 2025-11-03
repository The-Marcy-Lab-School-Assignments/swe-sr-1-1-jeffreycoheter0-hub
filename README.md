# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response
According to MDN, a function is a "subprogram" that can be called by code external (or internal, in the case of recursion) to the function. You can think of a function like a bookmark. You have an idea where you left off in the book but can't remember specifacally what, instead of re-read the book you would typically bookmark what you want to remember. In code you have "idea" saved, and you can find exactly why you bookmarked it"the function".


[Replace with your explanation of the concept with an analogy]

Check out this example:

```js
const bookmark = (pageNum) => {
    return `You bookmarked ${pageNum}`;
};

bookmark(pageFive);
```

[Replace with your explanation of the example and explanation of the syntax]

The code block is the "bookmark" function itself, it will bookmark page Five in the example above. "Page Number" is different to "pageFive". PageNum is the placeholder name that is in the parameter. Does not need that exact name, but i placed it in the number so we have an idea of what the code is trying to use to make it work. What "return" does is it gives you the result of "You bookmarked page five". It is the end result of the function.
