Certain characters need to be escaped in different consoles
# All Consoles
Quotes `"` need to be escaped. Type `\"` to pass quotes  
Ex: `join -c This is \"quoted text\"`
# Vim
Bangs `!` need to be escaped. Type `\!` to pass bangs  
Ex: `:!join -c Here is a bang\!`  
Parenthesis `()` cannot be sent through vim.
# Powershell
Quotes `"` cannot be sent through powershell.  
Parenthesis `()` cannot be sent through bash.
# Linux 
(Bash on Ubuntu on Windows was used for testing. Your mileage may vary)  
Since `join` is already the name of a program, you need to type `join.py` to call JoinPython. On Windows it is possible to just type `join`.  
Parenthesis `()` cannot be sent through bash.