Certain characters need to be escaped in different consoles
#All Consoles
Quotes `"` need to be escaped. Type `\"` to pass quotes

Ex: `join -c This is \"quoted text\"`
#Vim
Bangs `!` need to be escaped. Type `\!` to pass bangs

Ex: `:!join -c Here is a bang\!`
#Powershell
Quotes don't work. At all. Powershell just gets rid of them. Don't use Powershell if you need to push quotes.
#Linux
Since `join` is already the name of a program, you need to type `join.py` to call JoinPython. On Windows it is possible to just type `join`.