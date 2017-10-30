### Data
* search string
* application id
* application latest release name
* application latest release description
* application latest release icon link
* application latest release screenshot links
* application latest release version
* application latest release download size
* application latest release download state


### Main scenario

1. The user request a list of the applications available matching a given text string.
1. The system get the available applications from the repositories.
1. The system filter the available applications with name or description matching the given string.
1. The system outputs the a list of the filtered applications containing the id and the information of the latest release.

### 1. Empty search string
1. The system outputs the a list of all the applications, containing the name, icon link, latest version and size of every application. 
### 2. No applications matching the search string
1. The system shows a message about it.