
🌸 TO-DO
- [ ] TESTING
- [ ] Todos los archivos fuente que necesitas para compilar tu proyecto deben estar nom-
brados explícitamente en tu Makefile.
- [ ] bonus - wildcard?

🌱 DONE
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
  - modificar el pipex
    - [x] recibe struct, puede recibir uno o más comandos (antes era dos mínimo), modificar nombre general 
  - [x] procesar inputs (< y <<) y outputs (> y >>)
  - [x] 1 nodo - solo un comando
  - [x] 1 nodo - infiles y outfiles (< << > >>)
  - [x] mas de un nodo
  - [x] ejecucion de rutas abs y diferencias built-ins.
- [x] expand
- [x] built-ins (+env)
  - los builtins puedan conectarse con pipes
  - [x] echo
  - [x] pwd
  - [x] exit
  - [x] env
  - [x] cd
  - [x] export
  - [x] unset
- [x] check pipes - ver link
  - `cat | cat | ls`
  - [x] Los procesos de los pipes se jecutan en paralelo
- [x] exit status ($?)
  - guardar el status en el struct
  - [x] SEARCH: que devuelve si hay pipes? 1st? last? any?? --> el ULTIMO!
  - [x] en el expand buscar el valor en el struct
  - [x] status code for all builtins
  - [x] status code for command not found
  - [x] status code for signals
- [x] Los dolares se expanden hasta encontrar un caracter alfanumerico ($USER. -> macastro.)
- [x] heredoc - review
  - [x] prioridad del heredoc
  - [x] el contenido debe expandirse ($)
  - [x] `<< a | cat` funciona?
  - cat << 'EOF'
- [x] signals implementadas

🌵 NOTES

- tests with 🌼 --> manual test
- comprobar leaks de check_infiles (parser)