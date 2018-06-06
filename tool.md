## awk

```
awk -F: // specify separator

echo "Hello tom" | awk '{$2="adam"; print $0}'
hello adam
```

