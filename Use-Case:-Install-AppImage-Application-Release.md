## Data
* Application Release Id
* Installation Progress Total
* Installation Progress Current
* Download link

## Main scenario
1. The user request to install an application release by it's id.
1. The system check if it's registered as installed.
1. The system notify that the application is being installed.
1. The system check if it's registered as downloaded.
1. The system notify the begin of the installation process.
1. The system links the downloaded file from "$HOME/.bin/" and set it as executable
1. The system extracts the application icon in "$HOME/.local/share/icons/".
1. The system creates the application desktop file in "$HOME/.local/share/applications/".
1. The system registers the link, desktop file and icon paths.
1. The system registers the release as installed.
1. The system notify the end of the installation process.

## 1. Release installed
1. The system notify that the release is already installed

## 2. Release not downloaded
1. Then systems search the download link
1. Then systems downloads it to "$HOME/.local/appimages/".
1. The system notify the download progress.
1. Then register the release as downloaded.

## 3. Download error
1. The system notifies that there was an error with the download.

## 4..  Installation error
1. The system notifies that there was an error with creation of the required files.
