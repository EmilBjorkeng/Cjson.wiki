## Setup
```
if (!fileExsit("data.json") || jsonEmpty("data.json"))              // Check if the json already exsists
{
    wjsonClear("data.json");                                        // Creates a Json file (will clear it if it already exsists)
    wJsonAppend("data.json", "Data 1", "0");                        // Appends "Data 1" with the value "0"
    wJsonAppend("data.json", "Data 2", "true");                     // Appends "Data 2" with the value "true"
}
char ***json = rJson("data.json");                                  // Puts the Json and puts it into ***json for use later
```

## Read
```
if (json[0][1] == 0)                                                // Read from the ***json variable we made json[Data 1 or 2..][Name or Value]
{
    do.something()
}
```
## Edit
```
if (condition)
{
    wJsonEdit("data.json", rJsonFindInd("data.json", "Data 1"), "1");     // Change the "Data 1"s value to be "1"
}
```