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

Introduce arrays

```
  506  myarray=(x y z)
  507  print $#myarray
  508  print $myarray[0]
  509  print $myarray[1]
  510  for i in $myarray\ndo\necho $i\ndone
  511  print -l $myarray
  512  print -l "$myarray"
  513  print -l $@myarray
```

examine ex02, fpath array

expansion qualifiers in more detail

```
    echo *q*
    echo *q*(N)
    echo **/*(.N)
    echo **/*(/N)
    echo **/*(.N:P)
    echo **/*(.N:t)
    mylist=(**/*(.N:P))
    print -l $mylist
```

examine ex03

```
   spec="**/*"
   print -l $~spec(.:P)  | xargs -I % wc -l % 
```









