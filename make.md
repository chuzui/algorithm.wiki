## Introduction

```
target...: prerequisites...
    recipe
```

**tab** before recipe

## 3.Writing Makefiles

contain

+ explicit rule
+ implicit rule
+ variable definition
+ directive
+ # starts a comment

splitting long lines by backslash ```\```

include other Makefiles

```
include filenames...
```

## 4.Writing Rules

Occasionally, however, you have a situation where you want to impose a specific ordering on the rules to be invoked without forcing the target to be updated if one of those rules is executed. In that case, you want to define order-only prerequisites.

```
targets : normal-prerequisites | order-only-prerequisites 
```


### wildcard

```
objects := $(wildcard *.o) 

// change the list of C source files into a list of object files by replacing the ‘.c’ suffix with ‘.o’ in the result
objects := $(patsubst %.c,%.o,$(wildcard *.c)) 
```

