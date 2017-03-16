# Method 1
1. Go to [Google Contacts](https://www.google.com/contacts/u/0/?cplus=0#contacts) (Old view is needed. Preview doesn't support exporting)
2. Click more
3. Click export
4. Make sure Google CSV is selected and download the CSV file
5. Place google.csv in join.py's directory and run `joinsetup.py -c`
6. contacts.json should be created. You can delete google.csv
# Method 2
Requires Tasker, AutoTools, and AutoContacts  
1. Add `ContactsGenerator.tsk.xml` to Tasker
 * Use `join -d DEVICENAME -f https://raw.githubusercontent.com/Rayquaza01/JoinPython/master/ContactsGenerator.tsk.xml` to quickly get the file to your phone
2. Run the task
3. Move `contacts.json` to join.py's directory. (A share dialog will appear to send the file)

