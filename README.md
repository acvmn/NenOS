## NenOS
NenOS is an operating system written in assembly language. It runs in real mode (x16) using BIOS interrupts. It has a simple file system and a built‑in assembler.

## Commands
- BUILD &lt;code.asm&gt; &lt;build.bin&gt; - compile file to binary.
- CALC &lt;10 * 10&gt; - calculate sample.
- CLS - clear the screen.
- COPY &lt;first.txt&gt; &lt;second.txt&gt; - copy the document.
- CREATE &lt;new.txt&gt; - create the document.
- DELETE &lt;old.txt&gt; - delete the document.
- DIR - show directory.
- HELP - displaying available commands.
- MEM - displaying available memory.
- READ &lt;info.txt&gt; - read the document.
- REBOOT - reboot the computer.
- RUN &lt;build.bin&gt; - run binary.
- TIME - launches the watch app.
- WRITE &lt;info.txt&gt; - write the document.

## Assembler
The built‑in NenOS assembler currently supports the:
 - MOV
 - all 8/16 bit registers and memory
 - INT
 - all interrupts
 - JMP
 - labels
 - CMP
 - all flags
 - INC
 - DEC
 - CALL
 - RET
 - DB
 - DW
 - AND
 - OR
 - ADD
 - SUB
 - XOR
 - CLC
 - STC
 - PUSH
 - POP
 - MUL
 - DIV
 - SHL
 - SHR
 - and the entire syntax of a standard assembler...

This allows you to write simple programs using the WRITE command, compile them using the BUILD command, and run them using the RUN command.

## Code examples
```
db 0xb0, 0x21, 0xb4, 0x0e, 0xcd, 0c10
```
```
mov al, "0"

loop:
    mov ah, 0x0e
    int 0x10
    inc al
    cmp al, "9"
    ja done
    jmp loop

done:
```
```
mov si, text
call print
ret

print:
    mov al, [si]
    inc si
    cmp al, 0
    je done
    mov ah, 0x0e
    int 0x10
    jmp print

done:
    ret

text: db "Hello, World!", 0
```

## Screenshots
![alt Preview](preview.png)
