
A "do it together" Whistle Stop tour of zsh.

Permissions, parent/child variables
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


