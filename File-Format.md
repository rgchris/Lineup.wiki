I think there are essentially two file formats required:

1. A **squad** file,

2. A **lineup** file

A **lineup** file references a **squad** file and uses numbers to reference players. A **squad** file might look like:

```rebol
Red [
    Title: "My Team"
    Date: 21-Apr-2018
    Type: 'squad
]

Shirt: Gold Number: Blue

1 "Fred"
2 "Dave"
3 "Alice"
...
```

Then an associated **lineup** file might look like:

```rebol
Red [
    Title: "Lineup vs. Reds"
    Date: 28-Apr-2018
    Type: 'lineup
]

Squad: %my-team.red

1 GK 40x40
2 LB 10x70
3 CB 30x70
...
```