## Data
* Application Id
* Application Release Id
* Application Release File Path
* Installation Progress Total
* Installation Progress Current

## Main scenario
1. The user request to install an application release specifying the application id and release id.
1. The system check if it's registered as installed.
1. The system notify that the application is being installed.
1. The system check if it's registered as downloaded.
1. The system gets the release file path from the registry.
1. The system notify the begin of the installation process.
1. The system extracts the Application Icon in "$HOME/.local/share/icons/".
1. The system extracts the Application Desktop file in "$HOME/.local/share/applications/".
1. The system sets exec path in the Application Desktop file.
1. The system registers the desktop file and icon paths.
1. The system registers the release as installed.
1. The system notify the end of the installation process.

## 1. Release installed
1. The system notify that the release is already installed

## 2. Release not downloaded
1. Notify that the release wasn't downloaded yet.

## 4.  Installation error
1. The system notifies that there was an error with creation of the required files.
