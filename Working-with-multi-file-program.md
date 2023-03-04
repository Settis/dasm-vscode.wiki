What if your program has a variable definition in one source file, but usage in another file? 
And on top of that, both usage and definition are included in another main source.

**definition.asm**
```
THE_VAR = 1
```

**usage.asm**
```
    LDA #THE_VAR
```

**main.asm**
```
    include definition.asm
    include usage.asm
```

And when you compile it via `dasm main.asm` everything is good. 
But when you open the "usage.asm" file you can see the "Label is not defined" error.

The thing is the plugin tries to analyze the "usage.asm" file alone, without the proper context.
When you have the "main.asm" file opened in the background, the correct include tree will be populated.
And now the "usage.asm" file will be analyzed as a part of the whole "main" program.

So the general rule: keep your main file open to avoid those false errors.