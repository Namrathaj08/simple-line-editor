
# Simple Line Editor - Help

## Commands

| Command | Description | Example |
|---|---|---|
| i | Insert a line | i, then enter line number and text |
| d | Delete a line | d, then enter line number |
| p | Display all lines | p |
| s | Save document | s, then enter filename |
| l | Load document | l, then enter filename |
| f | Search for a word | f, then enter word |
| q | Exit editor | q |

## How to Compile

gcc line_editor.c -o editor

## How to Run

.\editor.exe

## Data Structure

The editor uses an array of character pointers to store document lines. Dynamic memory allocation is used to allocate memory for each line.
