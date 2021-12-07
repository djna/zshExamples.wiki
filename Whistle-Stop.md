
A "do it together" Whistle Stop tour of zsh.

* Variables, Environment, Processes, Functions
* Command Line Utilities, Pipelines and Redirections
* Globbing
* Associative Arrays
* Conditionals and Flow Control

# Variables, Environment, Processes, Functions
## Permissions, parent/child variables

Show process id
/bin/ps has setuid
${$}
$(ps -ef | grep $$)
child process 
env
child separate scope

```
print $$
   97  print ${$}
   98  ps -ef 
  101  ps -ef | grep $$
  102  which ps
  103  ls -l $(which ps)
  104  zsh
  105  ps -ef | grep $$
  106  X=mystring
  107  print $X
  108  print ${X}
  109  print ${X:u}
  110  ls
  111  zsh
  112  history
  113  print $X
  114  history
```

## Functions scope

show function changes parent variable
```
  148  chmod u+x ./ex01-function
  149  ./ex01-function
```
Then add local

## fpath

# Files, Directories, Globbing 
# Variable Substitution, Associative Arrays
# Conditionals and Flow Control