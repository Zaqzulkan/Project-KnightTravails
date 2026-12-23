# Knight Travails

Finds the shortest path for a knight between two squares on a chess board, using BFS. From [The Odin Project](https://www.theodinproject.com/).

The function isn't called anywhere in the file, so add this at the bottom of `knight.js`:

```js
knightMoves([0, 0], [7, 7]);
```

Then `node knight.js` gives you:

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
