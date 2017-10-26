### Data
* search string
* application id
* application name
* application icon link
* application latest version id
* application download size


### Main scenario

1. The user request a list of the applications available matching a given text string.
1. The system get the available applications from the repositories.
1. The system filter the available applications with name or description matching the given string.
1. The system outputs the a list of the filtered applications containing the id, name, icon link, latest version id and size of every application.

### 1. Empty search string
1. The system outputs the a list of all the applications, containing the name, icon link, latest version and size of every application. 
### 2. No applications matching the search string
1. The system shows a message about it.