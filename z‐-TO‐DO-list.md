
🌸 TO-DO
- [x] TESTING
- [-] bonus - not done

🌱 DONE
- [x] env: duplicate env
- [x] built-ins documentation
- [x] structures con lists... malloc or fixed size?? 100 for everything!!
   - arguments? fixed number of args + args can be as long as they want
- [x] parsing! - together
  - choose the grammar, define tokens!
  - lexer & parser!

- [x] merge prompt and parser
- [x] check extreme cases in the parser
- [x] merge with exec
- [x] leaks I
- [x] pipes
  - update pipes processing
    - [x] receive struct, e can receive one or more commands (og: only 2)
  - [x] process inputs (< y <<) and outputs (> y >>)
  - [x] 1 node - just the command
  - [x] 1 node - with infiles and outfiles (< << > >>)
  - [x] 1+ nodes
  - [x] executing abs routes, and check for built-ins cases.
- [x] expand ($)
- [x] built-ins (+env)
  - built-ins can be used with pipes
  - [x] echo
  - [x] pwd
  - [x] exit
  - [x] env
  - [x] cd
  - [x] export
  - [x] unset
- [x] check pipes
  - `cat | cat | ls`
  - [x] pipes processes are executed in parallel
- [x] exit status (`$?`)
  - save the status in the struct
  - [x] SEARCH: when pipes, what to return? 1st? last? any?? --> the LAST!
  - [x] expand searches for exit status in the struct
  - [x] status code for all built-ins
  - [x] status code for command not found
  - [x] status code for signals
- [x] Los dolares se expanden hasta encontrar un caracter alfanumerico ($USER. -> macastro.)
- [x] heredoc - review
  - [x] priority for heredoc
  - [x] heredoc content must be expandable ($)
  - [x] test `<< a | cat`
  - [x] test `cat << 'EOF'`
- [x] signals implementation
- [x] all src files written in the Makefile.

🌵 NOTES

- tests with 🌼 --> need manual test
- check leaks in check_infiles (parser)