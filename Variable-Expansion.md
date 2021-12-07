
# Simple Arithmetic

```
   A=5
   B=7
   # spaces optional
   (( C = A + B ))
   print $C
   (( A++ ))
   print $A
```

# Comparison

In whistlestop

```
      if test -e ex01-function; then echo file exists; fi
      if [ -e ex01-function ]; then echo file exists; fi 
      if [[ -e ex01-function ]]; then echo file exists; fi
```

# Arithmetic

Note, not covering floating point here (declare fp variables before assignment)

```
    typeset -i xint
    xint=78
    typeset | grep xint
        integer xint=78
    xint=ten
    typeset | grep xint
        integer xint=0
    xint=(1 2 3)
    typeset | grep xint
        array xint=( 1 2 3 )
    xint=ten
    (( xint++ ))
    print $xint
```

### Arithmetic Expressions

```
    A=7
    B=2
    print "$A, $B"
    (( A += B ))
    print "$A, $B"    
```


Then ex05

## Arrays

```
    X=( one two three)
    print -l ${#X}
    print -l ${X}
    print -l ${X}
    Y=(two four)
    echo ${X:|Y}
    echo ${X:*Y}
    echo ${X:|Y} ${Y:|X} ${X:*Y}
    print -l $X $Y | sort | uniq
```

