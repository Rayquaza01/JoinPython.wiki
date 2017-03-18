Certain characters need to be escaped in different consoles
# All Consoles
Quotes `"` need to be escaped with `\`.
# Vim
Bangs `!` need to be escaped with `\`.  
Other special characters, like parenthesis `()`, need to be escaped with `^`.

Vim syntax can be `:!join.py -c Hello world`. This creates a popup window that must be manually closed.  
`:!start cmd /c (join.py -c Hello world)` can be used to avoid the popup window, though the command is bulkier. (Windows only)    
A plugin like AsyncRun streamlines the process making it `:AsyncRun join.py -c Hello world`.
# Powershell
Quotes `"` cannot be sent through powershell.  
Parenthesis `()` cannot be sent through powershell.
# Linux 
(Bash on Ubuntu on Windows was used for testing. Your mileage may vary)  
Since `join` is already the name of a program, you need to type `join.py` to call JoinPython. On Windows it is possible to just type `join`.  
Parenthesis `()` need to be escaped with `\`.