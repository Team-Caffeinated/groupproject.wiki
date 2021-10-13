# Acceptance Tests

## Starting Game Acceptance Tests  
-GIVEN: Players start  
-WHEN: Players 1 and 2 draw a tile  
-AND: Players 1 and 2 each place a tile  
-AND: Player 1’s tile is closest to block 1A  
-THEN: Player 1 goes first  

-GIVEN: Players start  
-WHEN: Players 1 and 2 draw a tile  
-AND: Players 1 and 2 each place a tile  
-AND: Player 2’s tile is closest to block 1A  
-THEN: Player 1 goes first  

## Player turn  
-GIVEN: Player Starts Turn  
-WHEN: Player Puts down a tile  
-AND: Player wants to buy one stock  
-THEN: System calls buy stock method  
-AND: System requests player draw tile  

-GIVEN: Player Starts Turn  
-WHEN: Player Puts down a tile  
-AND: Player wants to buy two stocks  
-THEN: System calls buy stock method twice  
-AND: System requests player draw tile  

-GIVEN: Player Starts Turn  
-WHEN: Player Puts down a tile  
-AND: Player wants to buy three stocks  
-THEN: System calls buy stock method three times  
-AND: System requests player draw tile  

-GIVEN: Player Starts Turn  
-WHEN: Player Puts down a tile  
-AND: Player wants to buy no stocks  
-THEN: System requests player draw tile  

## Founding a corporation  
-GIVEN: Tile is placed  
-WHEN: Tile is placed next to another, single tile  
-AND: Player chooses corporation, Sackson  
-THEN: Set tiles to Sackson Corporation  
-AND: System give player stock of Sackson  

-GIVEN: Tile is placed  
-WHEN: Tile is placed next to another, single tile  
-AND: Player chooses corporation, Continental  
-THEN: Set tiles to Continental Corporation  
-AND: System give player stock of Continental  

-GIVEN: Tile is placed  
-WHEN: Tile is placed next to another, single tile  
-AND: Player chooses corporation, Tower  
-THEN: Set tiles to Tower Corporation  
-AND: System give player stock of Tower  

-GIVEN: Tile is placed  
-WHEN: Tile is placed next to another, single tile  
-AND: Player chooses corporation, American  
-THEN: Set tiles to American Corporation  
-AND: System give player stock of American  

-GIVEN: Tile is placed  
-WHEN: Tile is placed next to another, single tile  
-AND: Player chooses corporation, Imperial  
-THEN: Set tiles to Imperial Corporation  
-AND: System give player stock of Imperial  

-GIVEN: Tile is placed  
-WHEN: Tile is placed next to another, single tile  
-AND: Player chooses corporation, Festival  
-THEN: Set tiles to Festival Corporation  
-AND: System give player stock of Festival  

-GIVEN: Tile is placed  
-WHEN: Tile is placed next to another, single tile  
-AND: Player chooses corporation, Worldwide  
-THEN: Set tiles to Worldwide Corporation  
-AND: System give player stock of Worldwide  

## Expanding corporations  
-GIVEN: Tile is placed  
-WHEN: Tile is placed next to Tower tile  
-THEN: Tower grows larger by one  

-GIVEN: Tile is placed  
-WHEN: Tile is placed next to Continental tile  
-THEN: Continental grows larger by one  

-GIVEN: Tile is placed  
-WHEN: Tile is placed next to American tile  
-THEN: American grows larger by one  

## Merging Corporations  
-GIVEN: Tile is placed  
-WHEN: Tile is placed next to Continental and Tower  
-AND: Tower has more tiles  
-THEN: Continental is absorbed by Tower  
-AND: Player is given option to hold, sell, or trade Continental stock  

-GIVEN: Tile is placed  
-WHEN: Tile is placed next to Continental and Tower  
-AND: Tower and Continental has the same amount of tiles  
-THEN: Player chooses Tower   
-AND: Continental is absorbed by Tower  
-AND: Player is given option to hold, sell, or trade Continental stock  

-GIVEN: Tile is placed  
-WHEN: Tile is placed next to Continental and Tower  
-AND: Tower and Continental both have 11 tiles  
-THEN: Tile is removed from the board  

## Buy Stocks  
-GIVEN: Player just placed a tile  
-WHEN: Player wants to buy Continental Stock  
-THEN: System handles transaction and player receives Continental stock  

-GIVEN: Player just placed a tile  
-WHEN: Player wants to buy Tower Stock  
-THEN: System handles transaction and player receives Tower stock  

## Bonus  
-GIVEN: Continental is absorbed  
-WHEN: Stock Market draws a tile  
-AND: Player 1 has more stocks than the number on Stock Market’s tile  
-AND: Player 2 has less stock than Stock Market but less than Player 1.  
-THEN: Majority bonus money goes to player 1.  

-GIVEN: Continental is absorbed  
-WHEN: Stock Market draws a tile  
-AND: Player 1 has less stocks than the number on Stock Market’s tile  
-AND: Player 2 has more stock than Stock Market   
-THEN: Majority bonus money goes to player 2  

-GIVEN: Continental is absorbed  
-WHEN: Stock Market draws a tile  
-AND: Player 1 has less stocks than the number on Stock Market’s tile  
-AND: Player 2 has less stock than player 1  
-THEN: Minority bonus money goes to player 2  

-GIVEN: Continental is absorbed  
-WHEN: Stock Market draws a tile  
-AND: Player 1 has more stocks than the number on Stock Market’s tile  
-AND: Player 2 has more stock than Stock Market but less than player 1  
-THEN: Majority bonus money goes to player 1  
-AND: Minority bonus money goes to player 2  

## Ending Game  
-GIVEN: Continental reaches 41 tiles  
-WHEN: Players get bonuses for their holdings  
-AND: Players sell their stocks  
-AND: Player 1 has the most money  
-THEN: System declares player 1 wins  

-GIVEN: Continental reaches 41 tiles  
-WHEN: Players get bonuses for their holdings  
-AND: Players sell their stocks  
-AND: Player 2 has the most money  
-THEN: System declares player 2 wins  

-GIVEN: Continental reaches 41 tiles  
-WHEN: Players get bonuses for their holdings  
-AND: Players sell their stocks  
-AND: Players have the same amount of money  
-THEN: System declares players tie  






