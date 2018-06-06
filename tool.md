## awk

```
awk -F: // specify separator

echo "Hello tom" | awk '{$2="adam"; print $0}'
hello adam

```

### pre and pro process

```
awk 'BEGIN {print "hello world"}'
awk 'END {print "hello world"}'
```

### Variables

RS     Specifies the record separator.
FS     Specifies the field separator.
OFS  Specifies the Output separator.
ORS  Specifies the Output separator.
NF     Fields count of the line being processed.
NR    Retrieves total count of processed records.


```
1235.96521
awk 'BEGIN{FIELDWIDTHS="3 4 3"}{print $1,$2,$3}'
123 5.96 532
```

