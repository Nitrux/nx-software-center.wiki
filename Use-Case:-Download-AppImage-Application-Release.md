## Data
* Application Release Id
* Application Release Download link
* Progress Total
* Progress Current
* Progress String
* Download link

## Main scenario
1. The system check if was downloaded previously
1. The system request to the download manager to download the Application Release Download link into "/tmp/"
1. The system notify the download progress.
1. The system move the downloaded file from "/tmp/" to "$HOME/.local/bin/" with the name "${app_id}-${release_version}-${release_id}-${release_arch}.AppImage".
1. The system register the the download path.
1. The system register the release as downloaded
1. The system notifies that the download has finished.

## 1. The release file was already downloaded
1. The system notifies that the download has finished.

## 1. Invalid Application Release Id
1. The system notifies that the release wasn't found.

## 1. Download error
1. The system notifies that there was an error with the download.