# SVC-V3 Recursive Descent Parser

## Overview

This project implements a recursive-descent parser in Java for the SVC-V3 assembly language. The parser reads an input program, validates its syntax according to the language grammar, and outputs a detailed parsing trace indicating whether the program is syntactically correct.

The project was developed as part of a compiler/parser programming assignment.

---

## Features

- Recursive-descent parsing
- Syntax validation of SVC-V3 assembly programs
- Supports instructions including:
  - MOVZ
  - ADD
  - SUB
  - ADDI
  - SUBI
- Reports parsing success or failure
- Generates detailed parser execution logs

---

## Project Structure

```
.
├── ParserPB.java          # Main parser implementation
├── prog4.txt              # Input assembly program
├── prog3PBout.txt         # Parser output log
├── README.md
```

---

## How It Works

1. Reads an assembly program from the input file.
2. Processes each instruction using recursive-descent parsing functions.
3. Validates that each instruction matches the expected grammar.
4. Produces a trace showing each parsing function entered and exited.
5. Reports whether the program is syntactically correct.

Example output:

```
Entering function: START
Entering function: COMMANDS
...
Parsing completed successfully.
```

or

```
Parsing failed.
File is NOT a legal SVC-V3 program.
```

---

## Technologies

- Java
- Recursive Descent Parsing
- Compiler Design Concepts
- File I/O

---

## Learning Objectives

This project demonstrates:

- Context-free grammar implementation
- Recursive-descent parser design
- Token processing
- Syntax validation
- Compiler construction fundamentals

---

## Author

Philo Bassous
Computer Science | Cybersecurity
