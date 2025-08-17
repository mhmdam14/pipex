# Pipex

Pipex is a 42 project where I implemented shell-like pipelines in C.  
It executes multiple commands connected by pipes, handling input/output redirection and process management.  
This project strengthened my understanding of UNIX system calls, process creation, and inter-process communication.

---

## 🛠️ Features

- Execute commands in sequence using pipes  
- Handle input (`<`) and output (`>`) redirection  
- Support multiple commands connected with pipes  
- Manage child processes using `fork` and `execve`  
- Error handling for invalid commands or files  

---

## ⚡ Usage

Compile the program:

```bash
git clone https://github.com/mhmdam14/pipex.git
cd pipex
make
./pipex file1 "cmd1" "cmd2" file2
