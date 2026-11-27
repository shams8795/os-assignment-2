# OS Assignment 2: Basic Forks and C Style Development

## Description
This project contains the code examples from Lab 5 (Process Management) of the Operating Systems course (CSE233). It shows how to create processes using `fork()`, how to start, stop, pause and resume processes from the terminal, and the role of the linker and the loader.

## Project Files
| File | Description |
|------|-------------|
| `process_creation.c` | Creates a child process using `fork()` and prints the PID of the parent and the child |
| `file1.c` | Defines the function `hello()` |
| `file2.c` | Calls `hello()` from `file1.c` to show the role of the linker |
| `simple_program.c` | A simple program used with `ldd` to show the role of the loader |
| `Makefile` | Compiles and runs all the programs |
| `answers.txt` | Explanation of each example and the answers to the questions |

## Installation
You need a Linux system with `gcc` and `make` installed:

~~~bash
sudo apt install gcc make
~~~

Clone the repository:

~~~bash
git clone https://github.com/shams8795/os-assignment-2.git
cd os-assignment-2
~~~

## Usage
Compile all programs:

~~~bash
make
~~~

Run all programs:

~~~bash
make run
~~~

Delete the compiled programs:

~~~bash
make clean
~~~

Show the shared libraries used by a program:

~~~bash
ldd simple_program
~~~

## Support
If you have any questions, please open an issue in this repository.

## Authors and acknowledgment
Operating Systems course (CSE233), Alamein International University.

## License
This project is licensed under the MIT License. See the `LICENSE` file for details.

## Project status
Completed.
