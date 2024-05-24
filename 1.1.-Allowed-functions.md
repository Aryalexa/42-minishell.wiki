`readline`, `rl_clear_history`, `rl_on_new_line`,
`rl_replace_line`, `rl_redisplay`, 
`add_history`,
`printf`, 
`malloc`, `free`, 
`write`, `access`, `open`, `read`,`close`, 
`fork`, `wait`, `waitpid`, `wait3`, `wait4`, 
`signal`, `sigaction`, `kill`, 
`exit`, `getcwd`, `chdir`, `stat`,
`lstat`, `fstat`, `unlink`, 
`execve`, `dup`, `dup2`, `pipe`,
`opendir`, `readdir`, `closedir`, 
`strerror`, `perror`,
`isatty`, `ttyname`, `ttyslot`, 
`ioctl`, `getenv`, 
`tcsetattr`,
`tcgetattr`, 
`tgetent`, `tgetflag`, `tgetnum`, `tgetstr`,
`tgoto`, `tputs`

----

🔹`readline`
```c
char *readline (const char *prompt);
```
It will read a line from the terminal and return it, using `prompt` as a prompt.  
- If prompt is NULL or the empty string, no prompt is issued.
- The line returned is allocated with malloc(3); the caller must free it when finished.
- The line returned has the final newline removed, so only the text of the line remains.
- A blank line returns the empty string. If EOF is encountered while reading a line, and the line is empty, NULL is returned. If an EOF is read with a non-empty line, it is treated as a newline.
- you may need to link against the readline library explicitly. You can do this by adding the -lreadline flag to your gcc command. 
  - ``gcc src/main.c -o minishell -lreadline``

`rl_clear_history`, `rl_on_new_line`,
`rl_replace_line`, `rl_redisplay`, 
`add_history`,
`printf`, 
`malloc`, `free`, 
`write`, `access`, `open`, `read`,`close`, 
`fork`, `wait`, `waitpid`, `wait3`, `wait4`, 
`signal`, `sigaction`, `kill`, 
`exit`, `getcwd`, `chdir`, `stat`,
`lstat`, `fstat`, `unlink`, 
`execve`, `dup`, `dup2`, `pipe`,
`opendir`, `readdir`, `closedir`, 
`strerror`, `perror`,
`isatty`, `ttyname`, `ttyslot`, 
`ioctl`, `getenv`, 
`tcsetattr`,
`tcgetattr`, 
`tgetent`, `tgetflag`, `tgetnum`, `tgetstr`,
`tgoto`, `tputs`