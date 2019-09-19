## .Promise

- different methods for chaining together promise functions

- .resolve - via .resolve(value) load a thing but then keep that value - so we can check if something's available and if it is, notice that and not have to keep asking
 
- .reject - throw an error if doesn't come back, nobody uses this

- .all - run a bunch of promises in parallel and return when they all come back

- .race - like all but just takes the first one that completes and does that. Check multiple CDNs to see which one coughs up fastest?

## Refactors

- think carefully about how many times you're looping through things. Use functions like .has or .get to look up the index of a thing vs. checking every single entry if possible

- abstract out functions in ways that makes them more scalable and easy to read

- return early from functions if possible (input empty, null, invalid etc.) 

- be intentional about writing code that's self documenting - that people can read vs. looking at 12 variables/loops and having to wonder what they all do until reading the next 20 lines

- do some extra planning. Businesses hate to pay for refactoring. 

## Functional Programming

- being intentional about ins, outs, scalability of your code

**pure functions** - produce same results given same input
- don't change any other stuff than what they return (global vars etc.)

**immutability** - function version of working on a branch. Instead of taking a given input and messing with it in place, do all the work on it in the function and return it, so it spends as little time as possible as a not-useful value that is neither input or desired output

**functions as first-class entities** - treat functions like variables, pass them around and let them have a space, not just be random spells cast into the ether.


