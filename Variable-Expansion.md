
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
    X=( one two three four)
    print -l ${#X}
    print -l ${X}
    print -l ${X[1]}
    print -l ${X[-1]}
    print -l ${X[-2,-1]}

    print ${X[(r)t*]}
    print ${X[(i)t*]}
    print ${X[(R)t*]}
    print ${X[(I)t*]}

    print ${(o)X}

    Y=(two four)
    print -l ${Y}  
    echo ${X:|Y}
    echo ${X:*Y}
    echo ${X:|Y} ${Y:|X} ${X:*Y}
    print -l $X $Y | sort | uniq
```

ex06 

## Associative Arrays

    typeset -A aaa  
    aaa=( michael "FQS" floyd "DSOM" as "YOTC" )
    aaa[fairport]=LAL
    echo $aaa
        YOTC FQS DSOM LAL
    echo ${(k)aaa}
        as michael floyd fairport
    echo ${aaa[floyd]}
        DSOM
    echo ${(kv)aaa}
        as YOTC michael FQS floyd DSOM fairport LAL

    for i in ${(k)aaa}
    for> do
    for> echo $aaa[$i]
    for> done
