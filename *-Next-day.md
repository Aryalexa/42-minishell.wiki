

🌸 Empezado
- [x] env: duplicar env
- [x] documentacion de built-ins
- [x] estructuras con listas... malloc o tamaño fijo?? 100 para todo!!
   - argumentos? numero de args fijo + los argumentos pueden ser tan largos como quieran
- [x] pipex para luego: ejecucion de rutas abs y diferencias built-ins.
- [x] parsing! - juntas
  - elegir la gramática, sacar los tokens
  - lexer, parser!
pipe
- [x] 1 nodo - solo un comando
- [x] 1 nodo - infiles y outfiles (< << > >>)
- [x] mas de un nodo



🌸 TO-DO
- [x] juntar prompt con el parser
- [x] casos extremos del parser
- [x] juntar programa con exec
- [x] leaks I
- [x] pipes
- [x] leaks II
- [x] expand
- [x] built-ins (+env)
  - [x] echo
  - [x] pwd
  - [x] exit
  - [x] env
  - [x] cd
  - [x] export
  - [x] unset
- [x] que los builtins puedan conectarse con pipes
- [x] check pipes - ver link
  - `cat | cat | ls`
- [x] exit status ($?)
  - [x] SEARCH: que devuelve si hay pipes? 1st? last? any?? --> el ultimo!
  - [x] guardar el status en el struct
  - [x] en el expand buscar el valor en el struct
  - [x] 1 node builtin
  - [x] status code for all builtins
  - [x] status code for command not found
- [ ] heredoc - review
  - [x] prioridad del heredoc
  - [ ] el contenido debe expandirse ($)
  - cat << 'EOF'
- [ ] signals
- [ ] Todos los archivos fuente que necesitas para compilar tu proyecto deben estar nom-
brados explícitamente en tu Makefile.
- [ ] Los dolares se expandedn hasta encontrar un caracter alfanumerico ($USER. -> macastro.)


🌵 Notas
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
- [ ] instrucciones con # al principio
- [x] leak con $?
- [ ] tests with 🌼 --> manual test


- [ ] export AA=$HOME$HOME
- [ ] echo $USER.$HOMEhddfdf5.$HOME
- [x] ls | cat << a | echo hola | <<  a | << h cat > out | exit