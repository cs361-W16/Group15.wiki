User Stories for Group 15

Nic
CARD: As a user, I want to see the cards in four columns so that I know what move to make next.
CONVERSATION: When I hit the draw button to begin the game, I want to see one card in each of the 4 columns. Then I will be able to discern whether or not there are moves available. If I have no remaining moves, which I will be able to tell by looking at the game board, then I will draw a new set of 4 cards.
CONFIRMATION: Each time the game board is modified, the card numbers and suits will be displayed in the four columns.

Daniel
CARD: As a user, I want to be able to deal four cards at once, one to each column.
CONVERSATION: Need the controller to deal 4 card objects, when the cards are dealt they need to each be unique.
The 4 cards should be different every time, dealing the first 4 cards in game two shouldn't 
give me the same cards it did in game one.
CONFIRMATION: Each time a card is dealt, it is unique, and dealing 4 cards in a row deals four unique cards.  

Alec
CARD: As a user, I want to move the top card in a pile to an empty row if there is one so that I can progress in the game.
CONVERSATION: Need the controller to know when a row is empty,
CONFIRMATION:

Daniel
CARD: As a user, I want to be able to view my score so that I can keep track of my progress.
CONVERSATION: The score that is kept is simply the number of cards that you have drawn from the deck. The fewer the cards you have left at the end (the more cards that have been dealt), the better. In order to win the game, you must reach a score of 48 meaning all cards have been drawn and only aces remain.
CONFIRMATION: Starting with a full deck of 52 cards, the initial score should be zero because no cards have been drawn. After drawing the first card, the score should be one since one card was drawn. Following this format, drawing n cards from the deck should increase the score by n. The score at any point in the game should be the starting size of the deck minus the current size of deck.

Alec
CARD: As a player, I want to be able click a button and reset the game at any point so that I can try again.
CONVERSATION: We can implament a button that just refreshes the page, since the game is stateless and uses AJAX.
CONFIRMATION: Created an HTML button the uses the Javascript 'history.go(0)' function. Passes test.

Alec
CARD: As a player, I want the board to reflect the current state of the game so that I can figure out my next move.
CONVERSATION: We can implament this by having a JSON file that holds information about the current state of the game, using POST and GET methods in the controller to update and retrieve the information.
CONFIRMATION: