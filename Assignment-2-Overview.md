In this assignment, you will start to realize the project. The goal is to have a somewhat playable version of the game at the end of this assignment.

Your repository for this assignment should contain a README.md with either the result for a task directly in the text or with a link to a file in your own repository. I.e. you can choose to link to a pdf or something similar.

# Task 1 - Planning
Read the assignment, break it down into tasks and estimate the time for these tasks. Remember to track the actual time as you progress. If you estimate a task to be bigger than you can manage in one "session" ie 4-6h you should consider breaking it down into smaller tasks. Try to have some easy to evaluate criteria to know if your task is done.

This assignment has some optional parts if you are aiming for a higher grade. When planning structure you plan in two iterations, one for the passing grade and one for the higher grade. If you (after completing the passing grade tasks) go for the higher grade you create a new plan for this iteration with tasks for completing the higher grades.

# Task 2 - Requirements
It is important to get a feeling for what needs to be done at some level of detail before deciding on when and how to do it. To aid in this we collect requirements in different forms. In this assignment, Use Cases will be the primary artifact for dealing with requirements.

In UML the Use Case diagram is used to get an overview of the Use Cases and the Actors (Primary and Supporting). This diagram can help us get a visualization over what our system is supposed to do, who uses the system (primary actors) and what our system relies on upon (supporting actors).

The Use Cases themselves are text describing the flow of events in the form of scenarios. In some cases, the level of detail can be very high (fully dressed style) in others a sentence or two may suffice (casual style) or maybe even just the name says all (named style). Usually, there are a bunch of use cases in the project at different levels of detail, some will remain at the named or casual level others will need to get fully dressed.

All artifacts (text, diagrams, pictures, etc.) used to capture requirements are collectively called the Use Case Model.

## Guidelines for writing good use case and scenarios

Use Cases should primarily focus on actor goals, and be named as an _active verb phrase_. Use cases should simply be something that the actor "wants" to do. Lower level use cases can be a part of use case modeling but this should not be the primary activity.

It is tricky to get the right level of the use cases, but there are three rules of thumb to help.
* The _Boss Test_ would your boss be happy if you performed the use case 100 times in your working day? E.g. "I have _logged in_ 100 times today." is probably not something that would make your boss happy, it is too low level. To move from a low level you can ask the question _why_. Why have you logged in? -So that I can handle the product returns. It is then likely that "Handle Product Return" is a more appropriate use case level.

* The _Essential Business Process (EBP) Test_, is the use case performed by one person during "one" time and does it leave the system in "one" well-defined state? E.g. "A return item use case involves the customer, a delivery company, a technician evaluating the item, and finally issuing a refund". While this can be an interesting flow of events from a business perspective (i.e. what is our process for handling returns) but it is a too high level for a use case. To move from a high level use case you can ask the question _how_. How does the customer return an item? - First the customer issues a request to return the item. "Request Return" is then likely an appropriate level use case.

* The size test; is the size of the main scenario in the use case too small (e.g. less than 3 steps) then it is probably a secondary scenario in some other use case. Is it too big (e.g. > 15 steps) then it should probably be divided.
 
Separate the actor and system behavior. A good rule of thumb is to have one step actor and one-step system.

Avoid specifying _how_ things are done focus on _what_ is done and _what_ information is needed (input) and what information is presented (output). Too much "how" makes the requirement fragile (prone to change), hard to read and can hinder from using technical opportunities that become available as the project progress (premature decisions).
* Avoid exact user interface constructs (avoid words like clicks, list, table, form, etc), instead, focus on what the user can do and see (not how this is presented or interacted with). This is called _essential style_.
* Avoid specifying technical details (avoid words like database, xml, json), instead, focus on the desired behavior. The system is a black box.
* In general, keep it short and focused, avoid extra words.

Larman provides a [good and in-depth guidelines on actors, use cases and scenarios.](http://www.craiglarman.com/wiki/downloads/applying_uml/larman-ch6-applying-evolutionary-use-cases.pdf).

## Example
In the basic [Hangman Use Case Diagram](https://docs.google.com/drawings/d/1qA-v401mk8plPYP4ySIL6nLmPY9k3jFe7C7tpW_vVng/edit?usp=sharing), there is only one actor (Gamer) and three use cases (Start, Play and Quit Game). The Start Game and Quit Game use cases are really mostly out of necessity (often called sub-function level), and Play Game is what the Gamer actually wants to do (often called user goal level). While both Start and Quit are quite self-explanatory in themselves they will be used as simple examples of fully dressed use cases.

### UC 1 Start Game

Precondition: none.

Postcondition: the game menu is shown.

#### Main scenario
1. Starts when the user wants to begin a session of the hangman game.
2. The system presents the main menu with a title, the option to play and quit the game.
3. The Gamer makes the choice to start the game.
4. The system starts the game (see Use Case 2).

_Repeat from step 2_

#### Alternative scenarios
3.1 The Gamer makes the choice to quit the game.
  1. The system quits the game (see Use Case 3)

4.1 Invalid menu choice
  1. The system presents an error message.
  2. Goto 2

### UC 3 Quit Game
Precondition: The game is running.

Postcondition: The game is terminated.

#### Main scenario
1. Starts when the user wants to quit the game.
2. The system prompts for confirmation.
3. The user confirms.
4. The system terminates.

#### Alternative scenarios
3.1. The user does not confirm
  1. The system returns to its previous state

## Todo - Expand the use case model
Add any other Actors and/or Use Cases based on your vision to the Use Case Diagram. Note that this does not mean that you "promise" to fulfill these but rather that you are thinking about them in your future project.

Checklist:
* Have you named the use cases using an active verb phrase?
* Are the use cases on the correct level (user goal)?
* Is the diagram a correct Use Case diagram? The use case diagram is not a flow chart: if one use case references another use-case use the includes dependency, but in general this is done _after_ you have written the actual use case text.

### Higher Grade ###
For a _chanse_ to get a higher grade on this task, you must present significant additions to the basic use cases. Feel free to update your vision accordingly.

## Todo - Fully Dressed use case
Write a fully dressed use case for a _basic_ version of the requirement UC 2 Play Game. Note that there should be an option to quit the game (i.e. execute UC 3) and go back to the main menu when playing.

Checklist:
* Are the post and precondition specified (it is ok to specify none)?
* Do you start with a trigger?
* Do you use the essential style in each step?
* Do you have every other step actor - system?
* Can you simplify the text?
* Any technical words/decisions that are not needed (i.e. do you treat the system as a black box)?
* Do secondary scenarios hook into the main scenario correctly?
* Do you pass the size test?

## Higher grade
For a _chanse_ to get a higher grade on this task, you should also write a fully dressed use case for some other major feature of your game, this may be an extended version of "Play Game" if you have some ideas on enhanced gameplay. 

# Task 3 Modeling Behavior

There are several ways to model different aspects of software systems. This means that you have to think about what you want to model, why, and then select an appropriate modeling approach. This also means that it is unusual to model an entire system in detail, rather focus on either really detailed models for specific parts, and/or overview model that gives the broad idea/structure of the system.
Models can be used for different purposes, for example, they can provide a blueprint for future implementation, they can be used as a tool to understand implementation that is already there and they can be used to find weaknesses/flaws/missing aspects in the requirements.

In this task, we will model the behavior of the system using a UML state machine. A state machine is basically a graph of states and transitions between these states. Transitions are labeled with events that guide what transition should be used. The state machine approach of modeling is very useful to understand flaws (missing behavior) in the system behavior (i.e. what will happen if this event occurs in this state).

State machines are very useful and can be used to analyze requirements, do formal models and verification of behavior. If sufficiently detailed the code can be generated from state machines, so there may be a direct mapping of states and transitions in a state machine to an implementation. State machines are also related to [automata theory](https://en.wikipedia.org/wiki/Automata_theory) the foundational principles of computer science.

## Example
Based on the three use cases for the game a state machine will look something like the [Hangman State Chart ](https://docs.google.com/drawings/d/1-47K2AEEt0TmVNyNMp72s43qD3EbAUdcpxyTMwTPDqA/edit?usp=sharing). We can see that all use cases have been tied together in a model and that the events in this model are basically the user inputs. Note that a guard is needed in the Confirm Termination state to know if the "No" event should transition back to the "Main Menu" state or the "Play Game" state.

## Todo: Play Game State Machine
Create a state machine for playing the game (Play Game use case as described in the task above). Create this as a separate diagram, but remember that it must handle the "Terminate" event. This machine should show how the user guesses the characters in the word and wins or looses.

Checklist:
* Every state should have at least one outgoing transition (or the machine will get stuck)
* Every transition should be unique (event and possible guard) for a state (the machine must be deterministic i.e. behave exactly the same given the same sequence of events).
* Every state should wait for some event, and not "auto" transition to some other state, if you want to show what happens you can use an action.

## Higher grade
For a _chanse_ to get a higher grade on this task, you should extend the state machine with all other states and transitions according to your extended use case model. This should be done in a separate diagram.

# Task: 4 Implement
Using the knowledge of what the user wants to do (our use cases) and how the system should behave (our state machines) we can now make good implementation decisions. However, sometimes you also realize that you have missed something when diving into the details of implementation. In such cases, you go back and update the models so that requirements, behavior, and implementation are in synch. Remember that in real life other developers (e.g. testers) use the information in the models so if this is wrong they may make the wrong decisions.

## TODO: Coding
Implement the basic menu flow, you should now be able to navigate the menu and move according to the state machine. Remember to update previous models if appropriate.

## Higher grade
Implement a basic version of playing the game. Do **not** spend time on the drawing of the "hangman", instead just present the number of attempts left as a number. You can refine this at a later iteration. 

If time permits you may also start implementing some of the extended features you may have modeled.

Remember to update previous models if appropriate.

# Task 5 Modeling Structure
In software projects, it is important to divide the source code in some way. The basic way is to put related functionality in the same file. This makes it easier to divide work among several people as well as keeping things somewhat tidy. Depending on the paradigm used in the implementation you may have packages (directories), classes (files), modules (files) etc. As we are using a mix of paradigms in this course we will settle on the concept of a source code file as a common denominator.

While not fully standard we can use the UML class diagram to model the files and the dependencies between them. This will let us see the structure of the implementation and how it is divided. There are several relations in the UML class diagram, while not precise they may all be modeled by a dependency. You should then, of course, use the correct UML notation (ie. dashed line open arrowhead for dependency) or your diagram will mean something else.

[Example Class Diagram](https://docs.google.com/drawings/d/13sjzrNTBUGgx78f8yL57BOnl5wnA2QOvoDmhva49Ns4/edit?usp=sharing)

## Todo: Class Diagram
Create a class diagram from your implementation. Each class should represent one file in your source code, each function/method should be an operation in the class. If a file uses/calls/needs another file in your project add a dependency to it in the class diagram.

Checklist:
* One source code file is one class
* The Name of the class is the name of file without file extension (i.e. no .js or .java)
* Classes are connected using a dependency with correct UML notation. It would be unlikely that any class is not using or used by some other class.

## Higher Grades
Update the class diagram with the extended implementation.

# What to hand in
This should be present under in your repository in gitlab, follow the [instructions on how to submit the assignment](https://gitlab.lnu.se/instructions/get-started/blob/master/submit-an-assignment.md).
Note that there should not be any links to external tools etc. You need to save the end result of for example images in your repository.

This should all be neatly organized in common file formats that can be opened in a standard web-browser and **not** require any download of files and opening external programs (this includes the MS Office suite).

**OBS! Any required download of files means you have automatically failed the assignment.**

Your repository for this assignment should contain a README.md with either the result for a task directly in the text or with a link to a file in your own repository. I.e. you can choose to link to a pdf or something similar.

* Plan and Time Log
* Updated Use Case Diagram
* Fully Dressed Use Case for "Play Game" use case.
* Extended Use Case Model (for a higher grade).
* Machine Diagram(s) for "Play Game" and possibly higher grades
* Implementation
* Class diagram