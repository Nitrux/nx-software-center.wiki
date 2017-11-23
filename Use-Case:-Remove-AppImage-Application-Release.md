## Data
* Application Id
* Application Release Id
* Application Release File Path

## Main scenario
1. The system checks in the registry for the application release file path.
1. The system remove the desktop integration files (.desktop and icon). 
1. The system remove the file.
1. The system remove it from the registry.
1. The system notifies that has finished.

## 1. The release file was already removed
1. The system remove it from the registry.
1. The system notifies that has finished.

## 1. No Application Release File downloaded
1. The system notifies that has finished.

## 1. Remove file error
1. The system notifies that there was an error.