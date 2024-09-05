

🌸 Empezado
- [x] env: duplicar env
- [ ] documentacion de built-ins - WIP
- [x] estructuras con listas... malloc o tamaño fijo?? 100 para todo!! - 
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
- [ ] heredoc
  - el contenido debe expandirse ($)
- [ ] built-ins (+env)
  - [x] echo
  - [x] pwd
  - [x] exit
  - [x] env
  - [x] cd
  - [x] export
  - [ ] unset
  - [ ] que los builtins puedan conectarse con pipes

- [ ] signals


🌵 Next day
- [x] error dollar 
```
> echo  "asas$USER er"
  
sale: asasDOLLAR
correcto: asasDOLLAR er
```

- [ ] error dollar2: ignora USER en la siguiente linea
```
minishell> echo $""USER" abcdefghijklmn"
```
- [x] error export - invalid values