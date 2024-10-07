### ISSUES FIXED:

- [ ] Exec_exit must print exit 
```
minishell$ exit
> exit
```
 - On this example, it wont print exit and wont exit
```      
minishell$ cat | cat | ls | exit
>
>
```

🍄 DONE

- [x] Ctrl^C en descuadre de intro interactive y heredoc. [#1](https://github.com/Aryalexa/42-minishell/issues/1)

  - INTERACTIVE
       ```bash
       minishell> ^C
       
       minishell> 
       ```

   - HEREDOC
       ```bash
       minishell> << a cat
       > ^C
       minishell> 
       minishell> 
       ```

- [x] arreglar comprobacion delimitador del heredoc: [#2](https://github.com/Aryalexa/42-minishell/issues/2)

        minishell> << hola
        > ho
        minishell>

- [x] error en codigo error con exit en linea: [#3](https://github.com/Aryalexa/42-minishell/issues/3)

        minishell> cat | cat | ls | exit
        minishell> echo $?
        0

 (en bash: cat | cat | ls | exit te devuelve el exit status de la anterior instruccion)

- [x] ejecutar scripts (./minishell) [#4](https://github.com/Aryalexa/42-minishell/issues/4)

- si nuestro export es asi:
        
        declare -x a
        declare -x b=""
        declare -x c="C"

- al ejecutar ./minishell dentro de minishell deberá quedar así:

        declare -x b=""
        declare -x c="C"

- [x] gestionar segmentation al eliminar $PATH [#6](https://github.com/Aryalexa/42-minishell/issues/6)

- [x] #1: error parseo del $

        > echo  "asas$USER er"
  
    - sale: asasDOLLAR
    - correcto: asasDOLLAR er

- [x] #2: error parseo del $: ignora USER en la siguiente linea

        minishell> echo $""USER" abcdefghijklmn"

- [x] error export - invalid values
- [x] leaks con $?