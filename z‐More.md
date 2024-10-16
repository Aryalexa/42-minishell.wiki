Some bash control operators:

- `&` means execute the preceding statement in the background.
- `;` means execute the preceding statement and, after it completes, proceed to the next statement.
- `|` means execute the preceding statement and connect its stdout the to stdin of the statement which follows.
- `&&` means execute the statement which follows _only if_ the preceding statement executed successfully (returned exit code zero).
- `||` means execute the statement which follows _only if_ the preceding statement failed (returned a non-zero exit code).



#### Extra:
Number of days that we have made commits into the project
```
git log | grep Date | awk '{print $2 " " $3 " " $4}' | sort -u | wc -l
```