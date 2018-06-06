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

