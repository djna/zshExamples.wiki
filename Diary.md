This exercise is to create simple text-based note-keeping user interface.

Implementing this will require you to combine Zsh variables, functions and control flow with command line utilities to manipulate the content of text files.

# Specification

The objective is to allow the user to maintain a list of tasks or diary items, and to associate accumulating set of notes with these tasks. Tasks and notes will each be single lines of text, these lines can be designated as excluding punctuation characters such as commas or colons if that simplifies the implementation.

You can employ a simple text-based User Interface and store data in text files.

## Example User Journey

The user launches the application and the system displays a prompt for actions from the Main Menu

```
    diaryApp actions: List, Add, Quit
    Action: 
```

The user enters Add, and the system prompts for a text string of a new diary entry

```
    Action Add
    Diary Entry Text:
```

The user enters a text string, the system saves the data and returns to the Main Menu. 
After adding a few more entries the user chooses the List option and the system display the items in the order they were added.
Where the list is large the system may present a subset of items and a capability to page through them.

```
    diaryApp actions: List, Add, Quit
    Action Add
    Diary Entry Text: Tidy garden gnomes
    diaryApp actions: List, Add, Quit
    Action list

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

     Action ID  memos 3
         Memos for Paint Front Door  (record created Mon  6 Dec 2021 16:37:03 GMT Paint Front Door )
         sanded and filled
         undercoat
```

# Implementation

# Example Constructs

Visit this [Reference Page][Diary Constructs] for examples of code snippets that could be relevant.

# Starting Point

In the zshExamples git project, checkout the branch **Diary**.

Run the program and note that it does very little other than prompt for a Quit option and terminate.





