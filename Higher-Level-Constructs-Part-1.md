# Higher Level Constructs Part 1
E6asm has higher level assembler constructs.
## if
This can be used to conditionally execute a block of code. Some of the ways 'if' can be used are
### Execute code based on flag
```
    ; Execute code if carry flag is set
    if carry
        mov %rax, 5
    end

    ; The above example checks the carry flag and only executes the block if the flag is set.
    ; It assembles into something similar to this:
    jnc .endif
        mov %rax, 5
    .endif
```
### Execute code based on register
```
    ; Execute code if value in register is non-zero
    if %rax
        add %rsp, 4
        call .random_label
    end

    ; That should assemble into something that looks like this
    cmp %rax, 0
    jnz .endif
        add %rsp, 4
        call .random_label
    .endif
```

### Execute code based on memory value
```
    ; Execute code based on value in memory address. Execute code if
    ; Value at memory address is non-zero
    if $some_val
        dec %rcx
    end

    ; Assembles into something similar to
    cmp byte [$some_val], 0
    jnz .endif
        dec %rcx
    end
```
## unless
This is the opposite of if.
```
    ; Execute code if zero flag, for example, is clear
    unless zero
        jmp .zero_flag_clear
    end

    ; Execute code if value in register is zero
    unless %rbp
        call .invalid
    end
```
'unless' does the opposite of 'if'. Where 'if' executes some code if a flag is set, unless would execute if the flag is clear.  Also, where if executes where a value is non-zero, 'unless would do it where the value is zero

## Negation '!'
The assembler also provides the negation '!' which reverses the behaviours of 'if' and 'unless'. So to use 'if' to execute code if a flag is cleared use the following
```
    if !carry
        ; do some stuff
    end
```