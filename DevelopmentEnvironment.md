# Development environment

## Cloud based (Github Codespaces)

The easiest way to setup your own development environment to make changes and build the firmware images is to use Github Codespaces to set up the environment in the cloud.

this can be down with just two clicks if you have a github account (please note Github offers limited free usage, if you exceed this limit you will not be able to use codespaces until your limit refreshes, or you pay for additional usage.)

![codespaces](codespaces.png) 

this will then open an instance of VSCode in your browser where it is possible edit the code and invoke the build process.

![VSCode](vscode.png)

To invoke the build process press `Ctrl+Shift+B` this will then prompt for the device name you wish to build the firmware for, press enter to accept the default or change the device to the one you require.

![Device Prompt](deviceprompt.png)

The build task will then execute the build process, progress can be monitored in the vscode terminal window. Please note the first time you execute the build process it will take some additional time to download the required container image, subsequent invocations will not need to repeat this step.

Once the build process finishes the `.pof` and `.rpd` files can be found in the `Quartus/output_files_10MxxSCU169C8G` folder where xx is substituted for your selected device.
You can then simply right click and download the files you need to program your device.

![alt text](image.png)

## Local

### Prereqs

#### Windows

- [Git for Windows](https://git-scm.com/download/win)
- [VSCode](https://code.visualstudio.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### Setup Steps

1. **Install Prerequisites**: Download and install Git, VSCode, and Docker Desktop using the links above.

2. **Clone the Repository**:

   ```bash
   git clone https://github.com/mbtaylor1982/ReSDMAC.git
   cd ReSDMAC
   ```

3. **Open in VSCode**: Open the cloned folder in VSCode.

4. **Start Docker Desktop**: Ensure Docker Desktop is running before attempting to build.

5. **Build the Firmware**: Press `Ctrl+Shift+B` to invoke the build process. Select the target device when prompted.

6. **Output Files**: Once complete, the `.pof` and `.rpd` files will be in the `Quartus/output_files_10MxxSCU169C8G` folder.

> [!NOTE]
> The first build will download the required container image, which may take some time. Subsequent builds will be faster.
