## Data
* Application Id
* Application Release Id
* Application Release File Path

## Main scenario
1. The user request to run an given application release.
1. The system check if it is downloaded
1. The system executes the application release file in a separated process
1. The system notifies that has finished.

## 1. The release file wasn't downloaded
1. The system notifies that the release file wasn't downloaded.