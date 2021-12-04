
Exercises exploring Zsh features for composing more complex processing puipelines from simple command line utilities.

# Setup

Clone the project and checkout branch **Gutenberg**

You will see this directory structure

```
├── animals
├── stopwords
└── texts
    ├── Carroll
    │   ├── Glass.txt
    │   └── Wonder.txt
    └── McGowan
        └── Violists.txt

```

* texts is a directory tree containing the texts of some books from project Gutenberg
* stopwords is a list of common words found in many texts, one word per line
* animals is a list of animals, one word per line

The texts were obtained by using curl commands of this form

```
curl -sL "https://www.gutenberg.org/files/11/11-0.txt"
```

# Tasks

Your goal is to create a script that will list the usage count of the most used words in a given text. 
That list should exclude the mundane words listed in the file *stopwords* 

You should implement this by composing a pipeline using various command line utilities. 
We suggest breaking the task down into the following steps.

## Step 1 - Script Working With A Specified File

Write a script that prints the first argument it receives.

Extend the script to treat that argument as a filename, displaying information about the file.

## Step 2 - Investigate Commands

Ensure that you understand the behaviour of each of the following commands. 
Some may already be obvious to you, otherwise read the man page for the command and experiment by varying the options.


## Step 3 - Compose the Pipeline

