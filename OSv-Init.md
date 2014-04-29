# OSv System Init
A host perform a few task when booting.
The tasks falls into the following categories:

1. Network configuration - static/dhcp, dns etc.
2. Environment variable
3. File and directory handling - directory creation and file deletion.
4. Running the application - Running the actual application with its command line argument

## System init stages
1. Reading the local init file
2. Downloading a remote cloud init file
3. Start the API for external usage
4. Run the applications


## OSV Init
The OSV init responsible for the init tasks on the system boot. It reads the init file and starts additional applications.

It also responsible for opening the API for external usage.

## Init file 
The init file is a Yaml formatted file with instruction to the the OSv Init. Among the command in the file could be read a remote init file, which is a command to OSv Init itself.


## Cloud init
Cloud init is a file that can be downloaded from a designated IP address. Cloud init in general can support multiple formats.
OSv-Init will support Yaml format.

## Configuration example
