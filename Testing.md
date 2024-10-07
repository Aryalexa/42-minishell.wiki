



### FIX THIS ERRORS:
[ ] arreglar heredoc
[ ] error en codigo error con exit en linea:

        minishell> cat | cat | ls | exit
        minishell> echo $?
        0

 (en bash: cat | cat | ls | exit te devuelve el exit status de la anterior instruccion)

[ ] ejecutar scripts (./minishell)

- si nuestro export es asi:
        
        declare -x a
        declare -x b=""
        declare -x c="C"

- al ejecutar ./minishell dentro de minishell deberá quedar así:

        declare -x b=""
        declare -x c="C"

[ ] gestionar segmentation al eliminar $PATH