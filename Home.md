# Welcome to the e6asm wiki!
## Syntax
In e6 assembly language, register names are prefixed with the percent symbol (`%`). So to move a value into the register `rax`
```
    mov %rax, 19    ; Move the value 19 into the rax register
```
Note that comments begin with a semi colon (`;`) and go on till the end of the line.  
The equals sign (=) also assembles into the `mov` instruction. so the above example can be rewritten as
```
    %rax = 19    ; This is exactly the same as saying mov %rax, 19
```
Variable names that represent memory locations are prefixed with the dollar ($) sign. E.g
```
    $hello-world: db "Hello, World!"
```
And that can also be rewritten as
```
    byte $hello-world = "Hello, World!"
```