## Welcome to the Cjson wiki! 

Here you will find info about my header file Cjson

- Cjson is a header file I made to give C/C++ functionality to read and write JSON files.
- I made it so I would have an easier way to store data while making games.
- It has easy to use commands like edit, append, insert, read, etc.

## How the commands are set up
- I made the commands with either "w", "r" or no prefix.
- The "w" prefix is on every command that writes to the json.
- The "r" prefix is on every command that reads from the json.
- The commands with no prefix is for everything that does not fall into read or write.
- I made the command names easy to understand, but if you still struggle you can always go to the cheatsheet.

## Other things to know
- The path is represented as a string in this format: "folder/file.json"
- wjsonClear will create the file if it doesn't exist
- rJsonFindInd is made so you can use the name instead of manually finding the index when using for example wJsonEdit or wJsonDelete
- jsonEmpty determents if the json is empty by looking for the " character
- jsonLength is based on the : character separating the name from the value