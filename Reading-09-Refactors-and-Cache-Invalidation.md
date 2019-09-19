## .Promise

- different methods for chaining together promise functions

- .resolve - via .resolve(value) load a thing but then keep that value - so we can check if something's available and if it is, notice that and not have to keep asking
 
- .reject - throw an error if doesn't come back, nobody uses this

- .all - run a bunch of promises in parallel and return when they all come back

- .race - like all but just takes the first one that completes and does that. Check multiple CDNs to see which one coughs up fastest?

## Refactors


