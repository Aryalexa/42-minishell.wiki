### FIX THIS ERRORS:
- [x] arreglar comprobacion delimitador del heredoc:

        minishell> << hola
        > ho
        minishell>

- [ ] error en codigo error con exit en linea:

        minishell> cat | cat | ls | exit
        minishell> echo $?
        0

 (en bash: cat | cat | ls | exit te devuelve el exit status de la anterior instruccion)

- [ ] ejecutar scripts (./minishell)

- si nuestro export es asi:
        
        declare -x a
        declare -x b=""
        declare -x c="C"

- al ejecutar ./minishell dentro de minishell deberá quedar así: [#4](https://github.com/Aryalexa/42-minishell/issues/4)

        declare -x b=""
        declare -x c="C"

- [ ] gestionar segmentation al eliminar $PATH


🍄 DONE
- [x] error dollar 
```
> echo  "asas$USER er"
  
sale: asasDOLLAR
correcto: asasDOLLAR er
```

- [x] error dollar2: ignora USER en la siguiente linea
```
minishell> echo $""USER" abcdefghijklmn"
```
- [x] error export - invalid values
- [x] leak con $?