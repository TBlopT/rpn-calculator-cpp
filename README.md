# RPN Calculator (C++)

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Data structures](https://img.shields.io/badge/data_structures-stack_%7C_queue_%7C_list-4FD1C5?style=flat-square)

A calculator that evaluates expressions written in **Reverse Polish Notation** (postfix), built on generic, template-based data structures.

```
4 2 5 * + 1 3 2 * + /    →    2
```

## Features

- Generic `rpn_t<Stack>` evaluator: works with any stack type that exposes `push / pop / top / empty`
- Doubly linked list, stack and queue implemented from scratch as C++ templates
- Binary operators: `+  -  *  /  ^` (power)
- Unary operators: `r` (square root), `l` (log₂), `c` (square)
- Step-by-step trace of every push / pop, useful for learning how the stack evolves
- Error handling for missing operands

## Build & run

```bash
g++ main_rpn_t.cc -o rpn
./rpn < data_rpn_t_1.txt
```

## Structure

| File | Purpose |
|------|---------|
| `dll_node_t.h`, `dll_t.h` | generic doubly linked list |
| `stack_l_t.h` | stack built on the linked list |
| `queue_l_t.h` | queue built on the linked list |
| `rpn_t.h` | RPN evaluator |
| `main_rpn_t.cc` | reads an expression from stdin and evaluates it |
| `data_rpn_t_*.txt` | sample expressions |
| `refman.pdf` | Doxygen reference manual |

## Context

Lab assignment for *Algoritmos y Estructuras de Datos* (B.Sc. Computer Engineering, Universidad de La Laguna). The list, stack and queue templates follow the course's base code; I extended the evaluator with the power, square root, log₂ and square operators.
