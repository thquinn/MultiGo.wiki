**These rules are accurate for versions since the last rules change. (v0.02+)**

![1](https://user-images.githubusercontent.com/1022438/78632498-27a34000-786d-11ea-8290-cba1cb9d3f3c.png)

The rules of MultiGo are in addition to the [rules of Go](https://senseis.xmp.net/?BasicRulesOfGo).

When the game starts, players are put in a random order. Play progresses clockwise in the order shown by the player bubbles in the upper right. Your bubble is outlined in black. A circle orbits the player whose turn it is currently. Players take turns placing one stone on the board.

![2](https://user-images.githubusercontent.com/1022438/78632849-13137780-786e-11ea-8e3b-fe8a8402ed6c.png)

## Alliances

As in normal Go, when a player places a stone to remove a group's last liberty, it is captured... but in MultiGo, a group consists of the connected stones of a player **and every player they are allied with.**

Instead of making a move on your turn, you can request an alliance with another player. Click their player bubble in the upper right and hold until it's confirmed.

![3](https://user-images.githubusercontent.com/1022438/78633893-b06fab00-7870-11ea-9747-a90c3e28d013.png)

They will be sent an alliance request. If they accept, the alliance is formed and a line is drawn between your bubbles to illustrate. If they decline, the deal is off. **Whether they accept or decline, your turn immediately ends.**

![4](https://user-images.githubusercontent.com/1022438/78633768-61c21100-7870-11ea-9955-b8e4b2ff4eb9.png)

Adjacent stones of allied players are displayed with white diamonds between them to indicate that they are part of a single group. Adjacent same-colored stones, while part of the same group, are not displayed with white diamonds between them. It would just be way too many white diamonds.

![5](https://user-images.githubusercontent.com/1022438/78634556-35a78f80-7872-11ea-8188-6c363f9aec4b.png)

Note that just because Player 1 is allied with Player 2, and Player 2 is allied with Player 3, that doesn't mean Player 1 is allied with Player 3. The actual alliances can easily benefit them indirectly, by forming a big group using P2's stones as a bridge, but either of them can still surround and capture each other's solo groups.

Remember: though alliances are powerful tools, **only one player can win.**

## Breaking Alliances

**You may break any number of alliances on your turn,** before you make your move (placing a stone or requesting an alliance). Click and hold another player's bubble until the break is confirmed, just as you would to request an alliance with them. **The other player will not be asked to confirm.** When an alliance is broken, the board is immediately checked for captured groups. Any captured stones belonging to either of the formerly allied players are awarded to the other player. After you've broken any alliances you care to, make your normal move. Once you've made your move, your turn is over and you can't break alliances until your next turn.

## Other Stuff
* There's no ko rule, at least not one that's enforced. If it comes up, it must be handled ad hoc.
* There's no komi. Going later in the turn order is definitely a disadvantage, especially if you're fifth or later and don't get a chance at a corner. I'll figure this out in later versions.
* Suiciding your groups is not allowed.
* You may pass instead of playing a stone or requesting an alliance.
* End-game scoring isn't automatic. Like ko, players will have to figure it out as they go.

And that's it! Have fun?