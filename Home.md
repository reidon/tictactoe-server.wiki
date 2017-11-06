Welcome to the tictactoe-server wiki!

Client repo: https://github.com/RasmusJoergensen/tictactoe-client

Server repo: https://github.com/reidon/tictactoe-server 

UML Class Diagram

![](https://i.imgur.com/xidhOLr.png)

Figure 1

UML Sequence Diagram

![](https://i.imgur.com/ut13HhN.png)

Figure 2

The github contribution count did not update, apparently because we needed to update a file called ‘Browse.VC.db’ every time we pushed, but every time we did that, it messed everything up for us so we couldn’t pull each other’s commits. Therefore we ticked it off in the github desktop version (figure 3) and it apparently didn’t update who did what whenever we pushed.

![](https://i.imgur.com/1sK26vt.png)

Figure 3



In the start page it says that there are only 2 contributors Rasmus and Emanuel (figure 4) even though Daniel also has contributed with a lot (figure 5).

It seems like it records commits as seen on Github/commits (figure 5) but nothing else.

![](https://i.imgur.com/4EX0xdp.png)

Figure 4

![](https://i.imgur.com/er7HQIv.png)

Figure 5

For the server the same problem with the commits was also present.

Description of communication protocol 
The communication protocol that was used in the making of client and server classes is TCP (Transmission Control Protocol). TCP differs from UDP (User Datagram Protocol) . The reason for using TCP was so no data will be lost when communication between server and the client. Losing data about what move a player made could prove game-breaking.

