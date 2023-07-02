This section covers the setup required for working on the current iteration of the website.

# Windows 10/11

There are two approaches you can take for setting up your environment:

1. [Local Development:](https://github.com/SIMITClub/simitclub.github.io/wiki/Development-Environment#local-development)
   Installations are performed directly on Windows.
 
2. [Windows Subsystem for Linux:](https://github.com/SIMITClub/simitclub.github.io/wiki/Development-Environment#windows-subsystem-for-linux)
   A Linux environment is set up for application dependencies.

## Software Update

Check if there's any pending updates on Windows, and restart your system after installing them:

![02_update_pre](https://github.com/SIMITClub/simitclub.github.io/assets/127940112/fe2f880e-8130-427c-aff7-3daaea99133d)

Verify that that your system is up to date:

![03_update_post](https://github.com/SIMITClub/simitclub.github.io/assets/127940112/ad84fc69-7511-4409-89de-6fb22da31667)

Great, we can start working on our dev environment!

<br />

## Local Development

### NVM for Windows

#### Download & Install

[Download the installer for NVM for Windows.](https://github.com/coreybutler/nvm-windows/releases/latest)

On the releases page, you should a see a drop down called **Assets**:

![1](https://github.com/SIMITClub/simitclub.github.io/assets/127940112/728adc3e-4661-4feb-8210-f12a320f138a)

Download `nvm-setup.exe` and run the file. The default options are sensible; click next until the setup is complete.

#### Post-Install

Run PowerShell as Administrator:

![2](https://github.com/SIMITClub/simitclub.github.io/assets/127940112/9cdc4c93-bf1a-4226-934a-8b761ac9e6b0)

Install the latest version of Node:

![3](https://github.com/SIMITClub/simitclub.github.io/assets/127940112/281fc3b4-a97f-4acd-b251-42b8453a4950)

The commands entered above are as follows:

```powershell
nvm ls
nvm install latest
nvm use # your_version_of_node
nvm ls
npm
```

<br />

### Git for Windows

#### Download

[Download the installer for Git for Windows.](https://github.com/git-for-windows/git/releases/latest)

On the releases page, you should a see a drop down called **Assets**. The recommended file to download is as follows:

```
Git-VERSION_NUMBER-64-bit.exe
```

Where `VERSION_NUMBER` would be a number like `2.41.0` (as of 2 June, 2023).

#### Install

Start the `.exe` and select your options for the setup wizard:

![04_install_gfw](https://github.com/SIMITClub/simitclub.github.io/assets/127940112/61e5cde2-c0a9-48d1-aa7e-33e93572ea35)

In the second screen (above):

> * [x] Windows Explorer integratation
>     * [x] Git Bash Here
> * [x] Associate .sh files to be run with Bash
> * [x] (NEW!) Add a Git Bash Profile to Windows Terminal

Be sure to tick those options. Aside from that, go with the default options set when in doubt.

#### Post-Install

Open the `Git Bash` command line, and set your name and email: 

```sh
git config --global user.name "John Doe"
git config --global user.email "it@simitclub.github.io"
```

The convention is to use your real name for the `user.name` config.

### Visual Studio Code

#### Download

Select the *System Installer* option from [the download page:](https://code.visualstudio.com/download)

![04_vscode](https://github.com/SIMITClub/simitclub.github.io/assets/127940112/2c417e45-f1a8-426c-bd5c-46c4ee8a6018)

The file `VSCodeSetup-x64-VERSION_NUMBER.exe` should download automatically.

#### Install

Go with the default options:

![0](https://github.com/SIMITClub/simitclub.github.io/assets/127940112/14f334ef-15fa-47c9-8ac4-f63aff118819)


## Windows Subsystem for Linux
