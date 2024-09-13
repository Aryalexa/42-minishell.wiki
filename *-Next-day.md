
🌸 TO-DO
- [x] env: duplicar env
- [x] documentacion de built-ins
- [x] estructuras con listas... malloc o tamaño fijo?? 100 para todo!!
   - argumentos? numero de args fijo + los argumentos pueden ser tan largos como quieran
- [x] parsing! - juntas
  - elegir la gramática, sacar los tokens
  - lexer, parser!

- [x] juntar prompt con el parser
- [x] casos extremos del parser
- [x] juntar programa con exec
- [x] leaks I
- [x] pipes
  - [x] modificar el pipex
    - [x] recibe struct, puede recibir uno o más comandos (antes era dos mínimo), modificar nombre general 
  - [x] funcion: procesar inputs (< y <<) y outputs (> y >>) y crear el struct que recibe el pipex - dividir en subtareas!
  - [x] 1 nodo - solo un comando
  - [x] 1 nodo - infiles y outfiles (< << > >>)
  - [x] mas de un nodo
  - [x] ejecucion de rutas abs y diferencias built-ins.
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
  - [ ] Los procesos de los pipes se jecutan en paralelo
- [x] exit status ($?)
  - [x] SEARCH: que devuelve si hay pipes? 1st? last? any?? --> el ultimo!
  - [x] guardar el status en el struct
  - [x] en el expand buscar el valor en el struct
  - [x] 1 node builtin
  - [x] status code for all builtins
  - [x] status code for command not found
- [x] Los dolares se expandedn hasta encontrar un caracter alfanumerico ($USER. -> macastro.)
- [x] heredoc - review
  - [x] prioridad del heredoc
  - [x] el contenido debe expandirse ($)
  - [ ] `<< a | cat` funciona?
  - cat << 'EOF'
- [ ] signals
- [ ] Todos los archivos fuente que necesitas para compilar tu proyecto deben estar nom-
brados explícitamente en tu Makefile.
- [ ] bonus - wildcard?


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
- [x] leak con $?

- tests with 🌼 --> manual test

- [x] expand - en comando y en heredoc
```
dkfgh$USER.
dkfg$
dkhf $"USER
kdjfhg $"USER"
jdfgh $ fg
dfg $$
df $
"$ "
```
  - [x] bash: `echo "$ "`
- [ ] comprobar leaks de check_infiles (parser)