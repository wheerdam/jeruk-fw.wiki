The terminal input processor resides in *main.c* and *wio.c* and is comprised of three parts:
  * the line buffering loop
  * the line processor
  * and the command parser

## Line Buffering

```
while(1) {
    wio_readline();
    process_input();
}
```

The terminal is an infinite while loop that waits for an input from UART1 (blocking read). The `wio_readline` routine from `wio.c` is used. The terminal has an 80 character buffer (`wio_line.data`) and an input index (`wio_line.size`) defined in `wio.h`. Whenever the terminal receives a character other than carriage return (`0x0d`), it will store this character in the buffer, echo the character back, and increment the input index. The terminal will call the line processor when either the line buffer is full or the carriage return character is encountered (`0x0d`). `wio_line.data` array and `wio_line.size` are part of the line buffer struct `wio_line_buf wio_line`. This instance of the struct is *global* in `wio.h` and should not be written to by any other part of the firmware other than the `wio_readline` and virtual terminals (`vt.c`) routines! You can provide your own buffer, pointer index, and a different character limit by using the `readline` function. You will have to write your parser if this is the case.

## Line Processor

The line processor routine '`process_input()`' in `main.c` is where all supported terminal commands are checked against the latest input line. The routine calls the command parser for every possible terminal command, and if there is a match between the input from user and the supported command, it will then hand off control to the command routine. For example, the following is a snippet of the line processor where it handles either the '`rbyte`' or the '`range`' commands.

```
    else if(parse("rbyte",  OPR_HEX32))  cmd_rbyte();
    else if(parse("range",  OPR_RANGE))  cmd_range();
```

If the input line from the user matches '`rbyte`' and its 32-bit ASCII hex operand, the `cmd_rbyte()` routine will be called and the line processor will return. *To support new commands for the terminal*, add another '`else if`' entry, call the parser and pass it the command token that you want to match and the type of operand that it takes, and call your external routine. The next section describes the operand types that are supported by the parser.

```
    // example for adding a command
    else if(parse("gobble", OPR_HEX32))  gobble();
```

To extract the value of the operand for your routine to use, use the operand return variables. The `parse()` function populates either `wio_opr_int1`, `wio_opr_int2`, or `wio_opr_char` depending on the operand type if parsing was successful. These three variables are declared in `wio.h`. For example, to retrieve the operand of the command above, do the following:

```
 int val = wio_opr_int1;
```

## Command Parser

The command parser of the terminal is the '`parse()`' routine in `wio.c`. It takes a command literal to match and the operand it expects. `parse()` uses `wio_line` from `wio.h`. The command and its operand (if there is one) must be separated by a single space. The parser returns 1 and populate the operand return variables (if necessary) if, and only if: the command literal matches, the length of the input is correct, and the operand is valid. The parser will return 0 otherwise. The following is a table of operand types that the command parser supports:

Operand Code | Description | Return Type |
------------ | ----------- | ----------- |
OPR_NONE | No operand, the parser only expects the command literal to match | - |
OPR_HEX32 | 32-bit operand in 8-digit hex ASCII, all lowercase (e.g. 'a0004000') | int |
OPR_HEX8 | 8-bit operand in 2-digit hex ASCII, all lowercase (e.g. '7f') | char |
OPR_DEC6 | 6-digit decimal (e.g. '115200' or '009600') | int |
OPR_RANGE | Two 32-bit operands in 8-digit hex ASCII, all lowercase, separated by a space (e.g. 'a0004000 a0004200')| int int |
OPR_ADVAL | 32-bit address and 8-bit value pair, 8- and 2-digit hex ASCII, all lowercase, separated by a space (e.g. 'a0004000 7f') | int char |
OPR_ADBIT | 32-bit address and 8-bit value pair, 8-digit hex ASCII and 8-bit binary ASCII, separate by a space (e.g. 'a0004020 00110101') | int int |
OPR_BIN | 1-bit operand in binary ASCII (e.g. '0' or '1') | char |
OPR_BIN8 | 8-bit operand in binary ASCII (e.g. '00001101') | char |

## Using `wio_readline()` and `parse()` to create your own terminal

To create a sub-terminal, you can include `wio.h` and implement a line-oriented terminal like the one in `main.c`. Here's an example code:

```
#include "wio.h"

void myterminal() {
   unsigned int operand;
   char stop = 0;

   while(!stop) {
      print("myterm> ");
      wio_readline();

      if parse("quit", OPR_NONE) {
         stop = 1;                                   // quit this terminal
      } else if parse("work", OPR_HEX32) {
         operand = parse_ascii_hex_32(wio_line.data, 5);
         work(operand);
      } else {
         print("Invalid command");                   // no match
      }
      pnewl();
   }
}
```