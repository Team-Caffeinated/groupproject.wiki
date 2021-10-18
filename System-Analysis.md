Starting game use case

| Actions performed by the actor | Responses from the system                                                  |
|--------------------------------|----------------------------------------------------------------------------|
| Players start game             | Prompt players to draw a tile                                              |
| Both players draw a tile       | Prompt players to place tile                                               |
| They each place their tile     | Computes how close each tile is to 1A                                      |
|                                | System informs players who is first and prompts that player to draw a tile |
| Player draws tile              |                                                                            |

![Starting game](https://imgur.com/a/UheMfx2)

Player turn
| Actions performed by the actor | Responses from the system        |
|--------------------------------|----------------------------------|
| Player places tile on board    | Show the tile on the board       |
| Player buys stocks             | Calls buy stock function         |
| Player draws new tile          | Inform user their turn has ended |

Founding a corporation
| Actions performed by the actor           | Responses from the system                                                                                                               |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Tile is placed                       | Checks to see if corporation is going to be founded, if yes display corporation options and got to step 3, if no, return to player turn |
| Choose what corporation they're starting | Gives player one free stock of that corporation                            
                                                          

Expanding corporations
| Actions performed by the actor | Responses from the system                                                                 |
|--------------------------------|-------------------------------------------------------------------------------------------|
| Tile is placed                 | If it is next to a corporation,  the number of tiles in that corporation increases by one |

Merging Corporations
| Actions performed by the actor | Responses from the system                                                                                                                                                                                                                      |
|--------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Tile is placed                 | If a tile touches two corporations, the larger one absorbs the smaller one. If they are the same size, system prompts the player to choose which corporation absorbs the other. If a corporation is larger than 11 tiles it can't be absorbed. |
|                                | Player is given option to hold, sell, or trade their stock in the company that was absorbed                                                                                                                                                    |

Bonus
| Actions performed by the actor | Responses from the system                                                                                                                                                                                                                |
|--------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                | Stock market draws a tile                                                                                                                                                                                                                |
|                                | Stock market has the same amount of stocks that is displayed by the tile                                                                                                                                                                 |
|                                | When a corporation is absorbed, that corporation pays a majority stock ownership amount and a minority stock ownership to the person with the most stock in that company and second most stock respectively, including the  stock market |
|                                | System displays this information                                                                                                                                                                                                         |

Buying stocks
| Actions performed by the actor | Responses from the system  |
|--------------------------------|----------------------------|
| Player chooses to buy stock    | Displays available options |
| Player chooses option          | System handles transaction |

Ending game
| Actions performed by the actor | Responses from the system                               |
|--------------------------------|---------------------------------------------------------|
|                                | If a corporation reaches 41 tiles, game ends            |
|                                | Players get bonuses for their stocks                    |
| Players sell stocks            | Calculates which player wins, displays this information |

