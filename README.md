# Knight Travails

What is the shortest way for a knight from one square of a chess board to another? This finds it with a breadth first search.

The board is a graph: each square is a node, each legal jump is an edge. The search goes one move deeper at a time, so the first time it reaches the goal is also the shortest way. No backtracking and no regrets.

## Use it

Add a call at the end of `knight.js`, with squares from 0 to 7:

```js
knightMoves([0, 0], [7, 7]);
```

Then run it:

```bash
node knight.js
```

```
You made it in 6 moves, here is the breakdown :
[ 0, 0 ]
[ 2, 1 ]
[ 4, 2 ]
[ 6, 3 ]
[ 4, 4 ]
[ 6, 5 ]
[ 7, 7 ]
```

That is the number of moves and every square on the way. It does not play chess. Neither do I, really.

## What I practiced

- Seeing a graph in something that does not look like one
- Breadth first search with a queue and a set of visited squares

Part of [The Odin Project](https://www.theodinproject.com/).
