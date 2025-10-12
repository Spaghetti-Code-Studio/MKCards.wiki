# Architecture Implementation

This page describes details about the game engine itself. This page does not delve into details about the web application as a whole, only the game-making part of it.

## Structure

* ```MKCards.Game``` contains basic interfaces, utility and generic classes.
* ```MKCards.Server```, referencing ```MKCards.Game```, has class ```GameService```, which contains a database connection and all ```GameHub``` methods for game state communication, such as StartGame etc.
* ```MKCards.[game name]``` references ```MKCards.Game``` and contains the implementation of basic interfaces by a game developer.

Program.cs then registers another singleton ```IGameService```, which needs to be aware of the concrete game implementation.

## Game Entities

* ```ICard``` has two properties ```FrontFace``` and ```BackFace``` representing its SVG graphics.
* ```IDeck``` is a group of cards. ```IDeck``` can grow in the game.
* ```IActor```
* ```ISlot``` keeps a data structure of actors and a data structure of associated cards. All actors have access to the cards in the slot in which they belong to and can make a move above them. Also, each slot can be chosen not to be rendered by a boolean property ```Hidden``` (imagine, for example discarded cards pile). Note that cards are therefore always visible/existing; the only exception is when the slot is hidden, or when a special ```ISlotConfiguration``` is applied.
* ```ISlotConfiguration``` affects how actors can manipulate cards in the slot and how cards are rendered: which cards (and which faces) are visible to whom. For instance, ```Pile``` is implemented using a stack, which means that actors in the slot are capable of choosing only the one uppermost card, and also only the uppermost card is rendered. The default orientation for a single actor slot is ```Fan```, where there is only one actor per slot, and the rendering/facing policy is set so that only actors from the slot can see the front face.

It has also ```Geometry``` property, which sets how it is positioned in the visualizer itself (to be discussed, not that crucial now).

Possible implementation:
```
interface ISlotConfiguration
{
    bool CanActorSeeCardFrontFace(IActor viewer, ISlot slot, ICard card);
    bool CanActorManipulateCard(IActor actor, ISlot, ICard card);
}

class HiddenHandConfiguration : ISlotConfiguration
{
    public bool CanActorSeeCardFrontFace(IActor viewer, ISlot slot, IPlayingCard card)
        => slot.Actors.Contains(viewer);

    public bool CanActorManipulateCard(IActor actor, ISlot slot, IPlayingCard card)
        => slot.Actors.Contains(actor);
}

class PublicPileConfiguration : ISlotConfiguration
{
    public bool CanActorSeeCardFrontFace(IActor viewer, ISlot slot, IPlayingCard card)
        => card == slot.Cards.Last(); // only top card is visible

    public bool CanActorManipulateCard(IActor actor, ISlot slot, IPlayingCard card)
        => false;
}
```

### Additonal information

* If you want to have discarded cards, you have a slot with an empty actors list. Or you can allocate one NPC actor, which takes care of discarded cards (shuffling them, for example).

## Game

1. Firstly, all initial cards are created and stored in the deck object.
2. Secondly, all players object are created. They can be based on the AspNetUser object - meaning that when an user is logged in, we can fill some properties of an IActor with the data from the database. Also, NPCs are created here - it is up to the game developer.
3. Now, the slots have to be created, utilising a binding between an actor, his cards, board etc. There will be some basic implementation as ```RandomDivide``` class, which takes available cards from the deck and randomly and uniformly divides them between remaining actors.
4. At this moment, we have an initial game state. The initial state is sent to clients to be rendered by a visualizer. However, we need an Guid for starting players. The game developers should have a free choice of choosing it. We can already have a method, for example, to take a card from a pile and its biggest value starts. Either way, we sent Guid of starting a player to a server, and the game begins.
5. The method ```MakeMove``` takes the current player, slots and does the game logic inside. It must return changed slots and Guid of the next player to play (it means that game developer can internally keep a list of players to give order or whatever system he decided to use).
6. We can have also ```MakeSubMove``` which does not dictate the end of round, but just that we want to send some information to server and then other clients (in this logic we can have also some statistics or special awards, for example player takes a card 7H which means some achievement and we want to render he heas achieved this also to others as e.g. text toast message).

## Example: Mau-Mau

1. Create the deck.  
   Use the `GermanPack` utility to generate a standard 32-card Mau-Mau deck. All cards are initially placed into a deck.

2. Create actors (players).  
   Instantiate actor objects for each player. This example assumes no login system, so all actors are local.

3. Initialize slots.  
   - Create a pile slot, assigned to all actors, and set its configuration to `PublicPileConfiguration`.
   - Call `RandomPick(deck, actor, slot, CardsCount(7))` for each player to draw 7 random cards from the deck.
   - Each player's hand is placed in a separate slot with configuration `HiddenHandConfiguration`, visible only to the owning actor.
   - The remaining cards are left in `DrawPileSlot`.

4. Choose the first player.  
   Use the `PickRandomActor(actors)` method to randomly select a starting player. Send the selected `Guid` to the server.

5. Start the game.  
   The server sends the initial game state to all clients:
   - Each client renders:
     - Their own cards (visible via `CanSeeCardFace(...)`).
     - The shared `DrawPileSlot` (rendered using `PublicPileConfiguration`).
     - The number of cards in each opponent’s hand (but not their contents).
   - The client of the selected player invokes `MakeMove(...)`.

6. Gameplay loop.  
   - Inside `MakeMove(...)`, the game logic is executed:
     - The player may place a matching card on the pile or draw from the draw pile.
     - Slot configurations determine what actions are allowed.
     - The server returns the updated slot states and the `Guid` of the next player.
   - The updated game state is sent to all clients.
   - The new current player's client continues with the next `MakeMove(...)` call.

   Optionally, during play:
   - Use `MakeSubMove(...)` to send achievements (e.g., "Player dropped last card!").
   - Track when a player wins and end the game accordingly.
