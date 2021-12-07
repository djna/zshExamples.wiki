

```
    X=( one two three)
    Y=(two four)
    echo ${X:|Y}
    echo ${X:*Y}
    echo ${X:|Y} ${Y:|X} ${X:*Y}
    print -l $X $Y | sort | uniq
```