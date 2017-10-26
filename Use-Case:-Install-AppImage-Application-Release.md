## Data
* Application Release Id
* Application Release File Path
* Installation Progress Total
* Installation Progress Current

## Main scenario
1. The user request to install an application release by it's id.
1. The system check if it's registered as installed.
1. The system notify that the application is being installed.
1. The system check if it's registered as downloaded.
1. The system notify the begin of the installation process.
1. The system links the Application Release File from "$HOME/.bin/" and set it as executable.
1. The system extracts the Application Icon in "$HOME/.local/share/icons/".
1. The system extracts the Application Desktop file in "$HOME/.local/share/applications/".
1. The system sets exec path in the Application Desktop file.
1. The system registers the link, desktop file and icon paths.
1. The system registers the release as installed.
1. The system notify the end of the installation process.

## 1. Release installed
1. The system notify that the release is already installed

## 2. Release not downloaded
1. [Use Case: Download AppImage Application Release](https://github.com/nomad-desktop/nx-software-center/wiki/Use-Case:-Download-AppImage-Application-Release)

## 4.  Installation error
1. The system notifies that there was an error with creation of the required files.
