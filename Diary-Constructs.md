
These are constructs that you may find useful.

## Prompt for a String and Check

```
read "X?Text (empty to return to menu): "
    if [[ -z "$X" ]]; then
      return
    fi

    # ... continue to work with X it is not empty
```

## Get Seconds Since Epoch

The version of date on a Mac is different from some other Linux varients.

```
    NOW=$(date +%s)
```

## Read from a Comma Separated File

```
    while IFS=, read -r id text; do 
        if [[ -n "$id" ]]  && [[ -n "$text" ]] ; then 
            # process good record here
        else
            # bad
        fi
    done < $dataFile
```

## Read User Input into an Array

May be useful if we want to prompt for a list of arbitrary length

```
   # user prompted to enter Action and Id
   read -A "inArray?Action Id: "
   # add validation
   ACTION="$inArray[1]"
   ID="$inArray[2]"

```

## Interpret User Command

Variable substitution **${ACTION:u}** gives values forced to upper case.

Case matches abbreviations or full name. Could be clever with regex here.

```
        case "${ACTION:u}" in
            M|MEMOS)
                showMemos "$ID"
                ;;
            A|ADD)              
                addMemo "$ID"
                ;;
            N|NEXT|\+)
                # etc
```
