

examine ex03

```
   spec="**/*"
   print -l $~spec(.:P)  | xargs -I % wc -l % 
```

Pipelines

`
wc -c /Users/davidartus/repos/zshExamples/README.md | sed 's/^ *//' | cut -d " " -f 1
` 

ex04-Pipes shows use of $? and $()