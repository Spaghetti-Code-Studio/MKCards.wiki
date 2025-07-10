# Generic card game architecture

The interface for MKCards needs to support at least the following abstractions:


## Card

A card is collection of arbitrary attributes (rank, suit, backside color), It is required that each card is orderable as larger, smaller or equal to every other possible card (note that this allows even cards with different attributes to be considered equal).
- the game creator is free to specify any attributes of the cards based on its specific rules
- every game must define all attributes of the cards
- two cards are duplicate if and only if all their attributes are equal
- the amount of attributes should be minimal (cards should not contain redundant information)


## Deck (a collection of cards)
A deck of a card game is such a collection such that only cards from the deck may appear in that game, but it does not have to.
- every game must define its deck which cannot remain empty (so a game may only start or end with an empty deck)
- the amount of cards in the deck might change during the game
- there may be duplicate cards in the deck

The deck is meant to represent the combination of all cards that are, were or will be a part of a game. Depending on the game, they might contain the combination of all cards placed/discarded on the table, held by player, or available to be drawn.


## Board (a collection of cards, a subset of the deck)

A game board is a collection of all the cards shared between the players. This does not require the player to have access or know all the details of a card, all players just have to be somehow aware of all the cards on the board.

- a board is optional, a game does not require a board
- if a board changes, this change may be propagated to all other players 
- the board might not provide the same data to all players, so different players may "see" different things

The board, if used in a specific game, is meant to represent its state which is expected to change. The state of the game does not have to be uniquely represented by the board alone, but a state of the board is the only subset of the state which is expected to be shared to players.


### Common structures of the board
- pile (collection of cards with the properties of a stack)
- group (a collection of cards where every member may be accessible)
- grid (an abstract structure defining a coordinate system for the positions of cards shown to players)


## Player
A player is the sole actor and the originator of every event in the game. A player can have any arbitrary attributes (collection of their cards, team, health). Those attributes may or may not be visible to other players. A player may influence the board only on their turn, where every turn of a player is defined by its action order.

### Round action order
The actions of player can be separated into rounds, during each round, a player has a specific sequence of predicate-action pair they have to go through before their turn ends. This sequence must be know before every round but may change during the game progression (game phases). The predicate-action pare might result in a internal change (cannot be observed by other player) or an external one, or both.

Examples of a predicate-action pair: 
- if player has at least one card then player can discard this card (external)
- if player has drawn a card X larger then card Y then their score attribute is incremented (internal)

Finally:
- every game requires at least one player (and might impose a strict limit on the maximum number of players)
- a game may use players which are not in control of any actual human player (for example for the purpose of a NPC "game-master")
- it is expected but not required that only one player is performing their turn at a time
