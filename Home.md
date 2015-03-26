Welcome to the SettlersOfCatan wiki!

**Group Members**:
* Paul Soderquist (paulsoderquist3@gmail.com) (801-624-0238)
* Eric Romrell (emromrell14@gmail.com) (503-679-0157)
* Michael Frampton (mframp@gmail.com) (610-858-6478)
* Eric Seaman (eric_ctr_seaman247@yahoo.com) (607-661-0296)
* Cannon Collins (cannon.j.collins@gmail.com) (480-415-0077)

## **Phase 0:**
Completed Individually

## **Phase 1:**
Coding Policies:
* Classes: UpperCamelCase
* Methods/Variables: lowerCamelCase
* Opening brackets on new lines

TODO:  
Model Classes: Romrell  
Proxy: Seaman  
Facade: Everyone  
Server:   
Javadocs: Paul, Romrell  
Interface: Romrell  
Poller:    
Abstraction:  
JSON (to, from):  
Handlers:  


## **Phase 2:**  

**TO DO as of 1pm 2 March:**  
1. Place settlement on top of other peoples settlements**(DONE)**  
2. Place road next to existing roads**(think it's done)**  
3. Points controller not working(**DONE**)  
4. Computers freeze game after setup round(**think it's done**)  
5. discard cards(**done**)  
6. update resource bar values(**DONE**)  
7. Place robber(**DONE**)  
8. Where is the controller for the bottom left window that shows all players' points?(**done**)  
9. get robbing victims sometimes wrong(**done I think**)  
10. When a player registers with the server they can't join a game until the next time the client is run(**done**)  
11. Build settlement not working when it's not the setup phase(**think it's done**)  
12. Robbing after discarding not working(**done**)  
13. Build city isn't replacing a settlement, it just paints over it, it also doesn't decrease your resources(**done**)  
14. DevCard module doesn't show what dev cards you have or how many(**think it's done**)  
15. Maritime trade that isn't 4:1 ratio  (**Done**)  
16. Victory points in bottom left are rewriting over previous numbers, not replacing them. (**Done**)  
17. Largest Army/Longest Road don't show up immediately when you receive it  (**Done**)  
18. It sometimes rolls twice in a row  
19. After winning, redirect to game hub  (**exited the program**)  
20. If playing with multiple clients, any client can click end turn (**Done**)  
21. Playing with multiple clients, domestic trade doesn't actually trade resources  (**Done**)  
22. Playing with multiple clients, forced to discard even though I don't have more than 7 cards (**Done**)  
23. When placing the robber on location with no settlements, freezes gameplay.  (**Done**)  
24. **Not sure its a bug** - can build 2 roads even if all roads are spent in inventory  (**Done**)  
25. Possibly freezes turn when buying dev card and no devcards left (**TAs said don't worry about it**).  
26. On second maritime trade the bottom resource bar needs to get reset.(**done**)  
27. Gamehub does not update dynamically.  
28. Longest road doesn't go to player who wins it from other player  (**Fixed**)


**Errors To Check on Other Team:**  
1. Check for over 10 victory points (**done**)  
2. Everything to do with direction (robbing, building, ports, canBuilds, etc)  
3. Maritime trade with a port  
4. Largest Army/Longest Road (does it draw in the bottom left as well?) (**done**)  
5. Create game, cancel, join another game (**done**)  
6. Place settlements on other people's settlements (**done**)  
7. Everything to do with arrows (incrementing and decrementing) (**done**)  
8. Resetting to "none" in maritime trade resets values (**done**)  
9. Test Play Soldier (increment soldier count) (**done**)  
10. Victory Points in bottom left corner (**done**)  
11. Playing dev cards should remove them (**done**)   
12. Try building on top of another player's road/building (**done**)  
13. Maritime Trade not resetting on cancel/trade (**done**)  
14. Quit a game in the middle of an Accept/Decline trade, then reopen the games and see whats up! (**done**)  
15. Play dev card, quit before ending turn, rejoin game and you can play another dev card (**done**)  
16. Double click (quickly) on the maritime lets you get two of a resource (**done**)  

**Errors to fix:**  
1. Shows join modal after game is joined  
2. Clicking on OK when you win a game doesn't do anything (**not an error**)  
3. I can send a trade offer without offering resources (**Recreated error. Looking into the code. Found and fixed error. (L:290/310 C:DomesticTradeController)**)  
4. No waiting screen for when others are discarding a card  
5. Send and receive for trade are backwards  
6. I can multiply obtain unlimited resources with domestic trade  
7. Unable to play Road Building with only one road left (**found error. Need to chat with team L:585 C:Player**)  
8. Map doesn't draw after manual command load  

**Errors that Eric found:**
1. Resources aren't allocated correctly at the beginning of the game...  
2. Players don't have to wait while other players place their settlements...  
3. Join game during trade (can't choose color)...  


**client.communication - ERIC SEAMAN**
* ChatController
    * sendMessage(String message)
* GameHistoryController
    * initFromModel()

**client.devcards**
* DevCardController - Done
    * startBuyCard()
    * cancelBuyCard()
    * buyCard()
    * startPlayCard()
    * cancelPlayCard()
    * playMonopolyCard(ResourceType resource)
    * playMonumentCard()
    * playRoadBuildCard()
    * playSoldierCard()
    * playYearOfPlentyCard(ResourceType resource1, ResourceType resource2)

**client.discard**
* DiscardController - Cannon
    * increaseAmount(ResourceType resource)
    * decreaseAmount(ResourceType resource)
    * discard()

**client.domestic**
* DomesticTradeController
    * startTrade()
    * decreaseResourceAmount(ResourceType resource)
    * increaseResourceAmount(ResourceType resource)
    * sendTradeOffer()
    * setPlayerToTradeWith(int playerIndex)
    * setResourceToReceive(ResourceType resource)
    * setResourceToSend(ResourceType resource)
    * unsetResource(ResourceType resource)
    * cancelTrade()
    * acceptTrade()

**client.join (mframp)** 
* JoinGameController - Mike
    * start()
    * startCreateNewGame()
    * cancelCreateNewGame()
    * createNewGame()
    * startJoinGame(GameInfo game)
    * cancelJoinGame()
    * joinGame(CatanColor color)
* PlayerWaitingController
    * start()
    * addAI()

**client.login**-ERIC SEAMAN
* LoginController
    * start()
    * signIn()
    * register()

**client.map**
* MapController - Paul/Mike
    * canPlaceRoad(EdgeLocation edgeLoc)
    * canPlaceSettlement(VertexLocation vertLoc)
    * canPlaceCity(VertexLocation vertLoc)
    * canPlaceRobber(HexLocation hexLoc)
    * placeRoad(EdgeLocation edgeLoc)
    * placeSettlement(VertexLocation vertLoc)
    * placeCity(VertexLocation vertLoc)
    * placeRobber(HexLocation hexLoc)
    * startMove(PieceType pieceType, boolean isFree, boolean allowDisconnected)
    * cancelMove()
    * playSoldierCard()
    * playRoadBuildingCard()
    * robPlayer(RobPlayerInfo victim)

**client.maritime - Cannon/mike**
* MaritimeTradeController
    * startTrade()
    * makeTrade()
    * cancelTrade()
    * setGetResource(ResourceType resource)
    * setGiveResource(ResourceType resource)
    * unsetGetValue()
    * unsetGiveValue()

**client.points - ERIC SEAMAN**
* PointsController
    * initFromModel()

**client.resources**
* ResourceBarController - Cannon/Paul
    * buildRoad()
    * buildSettlement()
    * buildCity()
    * buyCard()
    * playCard()

**client.roll**
* RollController - Eric R.
    * rollDice()

**client.turntracker - Eric Seaman, but he admits he has forgotten the code**
* TurnTrackerController
    * endTurn()



## **Phase 3:**

1. DONE - Rolled a 7 on first turn, never gets our of discard phase  
2. DONE - Get resources after setup phase 
3. DONE - Rolling - canRollDice throws an exception
4. DONE - commandsHandler needs to be coded  
5. DONE - resetHandler  
6. DONE - saveHandler  
7. DONE - loadHandler
8. rejoining a game the color that you choose keeps resetting.  
9. DONE - Can play multiple dev cards in one turn (fixed but the buttons don't disable which is actually a client bug)  
10. DONE - Domestic trade broken (shouldn't allow ok if you don't have enough resources)
11. DONE - Clicking "no thanks" on domestic trade doesn't end the trade  
12. DONE - Can't choose white, even if nobody is white  (done or at least can't replicate)
13. DONE - Maritime trade doesn't remove cards.  
14. DONE - Can't click on DevCards when no available dev cards to play 
15. DONE - Issue playing second road on road building (because it's not attached to your roads, first road isn't actually being placed)
16. DONE - Need to disable dev card button when bank is out of dev cards  
17. DONE - domestic trade resource distribution in backwards
18. DONE - Can play a dev card when its not your turn (fixed by disabling view of devcards when its not your turn, probably still an error, but its minor)


Phase 4: