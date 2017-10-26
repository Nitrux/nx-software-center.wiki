## Data
* Application Release Id
* Progress Total
* Progress Current
* Progress String
* Download link

## Main scenario
1. The system check if it's registered as downloaded.
1. Then systems search the download link in the author download page.
1. Then systems downloads the appimage file to "$HOME/.local/appimages/" with the name "%app_id.app_release_id.AppImage".
1. The system notify the download progress.
1. The system register the the download path.
1. The system register the release as downloaded
1. The system notify that the download has finished.

## 1. Download error
1. The system notifies that there was an error with the download.