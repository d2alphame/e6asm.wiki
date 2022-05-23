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
```