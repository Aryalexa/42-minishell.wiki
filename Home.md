Welcome to the 42-minishell wiki!

The goal of this project is for you to create a simple shell. We will learn a lot about processes and file descriptors.

## Minishell - Project Requirements
Our shell must:
- Show a prompt that waits for a new command.
- Have a functional history of commands.
- Search and execute the correct program (using the PATH variable, or relative or absolute paths)
- Avoid using more than one global variable to manage the reception of a signal. (This way your signal manager does not need to access to your main data structures)
- Not interpret unclosed double quotes nor special characters not asked like `\` (backslash) or `;` (semicolon).
- Handle single quotes `'` so that the shell does not interpret metacharacters enclosed in them.
- Handle double quotes `"` so that the shell does not interpret metacharacters enclosed in them, except `$` (dollar sign).
- Implement redirections:
  - `<` must redirect input
  - `>` must redirect output
  - `<<` must receive a delimiter and then read from the current source input until a line only containing the delimiter is encountered. It's not required to update the history.
  - `>>` must redirect output in _append_ mode.
- Implement pipes (`|`). The output of each command in the pipeline is connected via a pipe to the input of the next command.
- Manage environment variables (`$` followed by characters ) that expand to their values.
- Manage `$?`, it should expand to the exit status of the most recently executed pipeline.
- Manage `ctrl-C` `ctrl-D` `ctrl-\`, same behavior as in bash. When interactive:
  - `ctrl-C` print a new prompt on a newline
  - `ctrl-D` exit the shell.
  - `ctrl-\` does nothing.
- Implement the builtin shell functions:
  - `echo` with the option -n
  - `cd` with only a relative or absolute path
  - `pwd` with no options
  - `export` with no options
  - `unset` with no options
  - `env` with no options or arguments
  - `exit` with no options