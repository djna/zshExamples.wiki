This exercise is to create simple text-based note-keeping user interface.

Implementing this will require you to combine Zsh variables, functions and control flow with command line utilities to manipulate the content of text files.

# Specification

The objective is to allow the user to maintain a list of tasks or diary items, and to associate accumulating sets of notes with these tasks. Tasks and notes will each be single lines of text, these lines can be designated as excluding punctuation characters such as commas or colons if that simplifies the implementation.

You can employ a simple text-based User Interface and store data in text files.

## Example User Journey

The user launches the application and the system displays a prompt for actions from the Main Menu

```
    diaryApp actions: List, Add, Quit
    Action: 
```

The user enters Add, and the system prompts for a text string of a new diary entry

```
    Action: Add
    Diary Entry Text:
```

The user enters a text string, the system saves the data and returns to the Main Menu. 
After adding a few more entries the user chooses the List option and the system display the items in the order they were added.
Where the list is large the system may present a subset of items and a capability to page through them.

```
    diaryApp actions: List, Add, Quit
    Action: Add
    Diary Entry Text: Tidy garden gnomes
    diaryApp actions: List, Add, Quit
    Action: list

        1 Make Cake 
        2 Clean Car 
        3 Paint Front Door 

     Displaying 1 to 3 of 5, discarding 0 records

```

The system now prompts for actions relating to the items in the list. 

The user may add Memo items to any entry and list all the memos for any one item 

```   
     Action ID: add 3
         Memo for: Paint Front Door  (record created Mon  6 Dec 2021 16:37:03 GMT)
         Memo Text: Sanded and filled

     Action ID: add 3
         Memo for Paint Front Door  (record created Mon  6 Dec 2021 16:37:03 GMT)
         Memo Text: sanded and filled

     Action ID add 3
         Memo for to Paint Front Door  (record created Mon  6 Dec 2021 16:37:03 GMT)
         Memo Text: undercoat

     Action ID:  memos 3
         Memos for Paint Front Door  (record created Mon  6 Dec 2021 16:37:03 GMT Paint Front Door )
         sanded and filled
         undercoat
```

# Implementation

## Data Store

Each diary item must have a unique identifier, you can assume that this is a single user, singe machine, 
command line driven system and so the seconds since epoch gives us a sufficiently unique id. 

Any approach that would allow you to easily add memos and remove individual memos and also remove (or archive) 
complete diary entries is sufficient.

One of the learning points of the exercise is to deal with manipulating both individual text files 
and also lines of text within a single file. 
Hence we suggest keeping each diary entry in its own file and perhaps accumulating 
the set of memos for each diary entry in the same file.
 
## Program Structure

Your application should be decomposed into functions, it is less clear whether it is beneficial to move those
functions into separate sources. Use local variable declarations to get some isolation between parts of your application
but remember that "local" does not give you JavaScript-style lexical scoping; child functions can change their parent's variables.

## Usability

Try to give your user guidance about what commands are valid at any given point and feedback when the system has acted on the commands.
The screen shots above are minimalistic, you can do better.

# Example Constructs

Visit this [Reference Page](Diary%20Constructs) for examples of code snippets that could be relevant.

# Starting Point

In the zshExamples git project, checkout the branch **Diary**.

Run the program and note that it does very little other than prompt for a Quit option and terminate.
However this should give you a starting point for adding your own commands.





