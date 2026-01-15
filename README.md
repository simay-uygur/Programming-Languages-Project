# Programming Languages Project

A course project at Bilkent University (CS315) focused on defining the syntax and semantics of a custom programming language using Lex and Yacc.

## 📋 Project Overview

This repository contains two main projects:

### Project 1: Lexical Analyzer
- **Directory**: `CS315Team17Project1/`
- **Purpose**: Lexical analysis using Flex/Lex
- **Files**: 
  - `noscript.l` - Lex specification file
  - Test files: `pseudo1.txt`, `pseudo2.txt`, `test1.txt`, `test2.txt`, `test3.txt`

### Project 2: Syntax Analyzer (Parser)
- **Directory**: `CS315_S25_Team_17 Project 2/`
- **Purpose**: Syntax analysis using Yacc/Bison
- **Files**:
  - `CS315_S25_Team17.l` - Lex specification file
  - `CS315_S25_Team17.y` - Yacc grammar specification file
  - Test programs with valid and syntax error examples

## 🛠️ Building the Project

### Project 2 (Parser)
Navigate to the Project 2 directory and run:

```bash
cd "CS315_S25_Team_17 Project 2"
make
```

This will:
1. Generate the parser from Yacc specification
2. Generate the lexer from Lex specification
3. Compile and link everything into a `parser` executable

### Clean Build Files
```bash
make clean
```

## 🚀 Running Tests

### Project 2 Test Programs

Run the parser with test programs:

```bash
# Valid programs
./parser < CS315_S25_Team17_1.txt
./parser < CS315_S25_Team17_2.txt
./parser < CS315_S25_Team17_3.txt
./parser < CS315_S25_Team17_4.txt
./parser < CS315_S25_Team17_5.txt

# Programs with syntax errors
./parser < CS315_S25_Team17_1_syntax_error.txt
./parser < CS315_S25_Team17_2_syntax_error.txt
./parser < CS315_S25_Team17_3_syntax_error.txt
./parser < CS315_S25_Team17_4_syntax_error.txt
./parser < CS315_S25_Team17_5_syntax_error.txt
```

## 📝 Language Features

The custom language supports:
- **Data Types**: `int`, `float`, `bool`
- **Control Structures**: `if-else`, `while`, `for`
- **Functions**: Function declarations with `void` return type
- **Operators**: 
  - Arithmetic: `+`, `-`, `*`, `/`, `%`, `^` (exponentiation)
  - Relational: `<`, `>`, `<=`, `>=`, `==`, `!=`
  - Logical: `and`, `or`, `not`
- **I/O Operations**: `display`, `read`
- **Comments**: Single-line and block comments
- **Arrays**: Support with `new` operator
- **Special Values**: `null`

## 🏗️ Project Structure

```
.
├── README.md
├── .gitignore
├── CS315Team17Project1/          # Lexical Analyzer
│   ├── Makefile
│   ├── noscript.l
│   └── test*.txt
└── CS315_S25_Team_17 Project 2/  # Syntax Analyzer
    ├── CS315_S25_Team17.l        # Lexer specification
    ├── CS315_S25_Team17.y        # Parser specification
    ├── Makefile
    ├── readme.txt
    └── CS315_S25_Team17_*.txt    # Test programs
```

## 👥 Team

**Team 17** - CS315 Spring 2025

## 📚 Requirements

- GCC (C compiler)
- Lex/Flex (Lexical analyzer generator)
- Yacc/Bison (Parser generator)
- Make (Build automation tool)

## 📄 License

This is an academic project for CS315 - Programming Languages course at Bilkent University.
