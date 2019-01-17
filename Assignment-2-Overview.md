In this assignment, you will start to realize the project. The goal is to have a somewhat playable version of the game at the end of this assignment.

# Task 1 - Planning
Estimate the time for the assignment completion in your time log. I.e. read the assignment, break it down into chunks and estimate the time for these chunks. Remember to track the actual time as you progress.

# Task 2 - Requirements
Introduction
It is important to get a feeling for what needs to be done at some level of detail before deciding on how to do it. To aid in this we collect requirements in different forms. In this project, Use Cases will be the primary artifact for dealing with.

In UML the Use Case diagram is used to get an overview of the Use Cases and the Actors (Primary and Supporting). This diagram can help us get a visualization on what our system is supposed to do, who use the system (primary actors) and what our system relies on upon (secondary actors).

The Use Cases themselves are text describing the flow of events in the form of scenarios. In some cases, the level of detail can be very high (fully dressed style) in others a sentence or two may suffice (casual style) or maybe even just the name says all (named style). Usually, there are a bunch of use cases in the project at different levels of detail, some will remain at the named or casual level others will need to get fully dressed.

## Rules for writing good scenarios

Separate the actor and system behavior. A good rule of thumb is to have one step actor and one step system.

Avoid specifying how things are done focus on what. Too much how makes the requirement fragile and hard to read.
* Avoid exact user interface constructs (avoid words like clicks, list, table, form etc), instead, focus on what the user can do and see (not how this is presented or interacted with).
* Avoid specifying technical details (avoid words like database, xml, json), instead, focus on the desired behavior.

## Example
In the basic Hangman project, there are only one actor (Gamer) and three use cases (Start, Play and Quit Game). The Start Game and Quit Game use cases are really mostly out of necessity (often called sub-function level), and Play Game is what the Gamer actually wants to do (often called user goal level). While both Start and Quit are quite self-explanatory in themselves they will be used as simple examples of fully dressed use cases.

### UC 1 Start Game

Precondition: none.

Postcondition: the game menu is shown.

**Main scenario**
1. Starts when the user wants to begin a session of the hangman game.
2. The system presents the main menu with a title, the option to play and quit the game.
3. The Gamer makes the choice to start the game.
4. The system starts the game (see Use Case 2).

_Repeat from step 2_

**Alternative scenarios**

3.1 The Gamer makes the choice to quit the game.
  1. The system quits the game (see Use Case 2)

4.1 Invalid menu choice
  1. The system presents an error message.
  2. Goto 2

### UC 3 Quit Game

Precondition: The game is started.

Postcondition: The game is terminated.

**Main scenario**
1. Starts when the user wants to quit the game.
2. The system prompts for confirmation.
3. The user confirms.
4. The system terminates.

**Alternative scenarios**

3.1. The user does not confirm
  1. The system returns to its previous state

## Task - Expand the use case model
Add any other Actors and/or Use Cases based on your vision to the Use Case Diagram. Note that this does not mean that you "promise" to fulfill these but rather that you are thinking about them in your future project.

## Task - Fully Dressed use case
Write a fully dressed use case for requirement UC 2 Play Game. Note that there should be an option to quit the game directly when playing.


