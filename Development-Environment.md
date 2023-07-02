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

## Local Development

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

When in doubt, go with the default options set.

#### Post-Install

Open the `Git Bash` command line, and set your name and email: 

```sh
git config --global user.name "John Doe"
git config --global user.email "it@simitclub.github.io"
```

The convention is to use your real name for the `user.name` config.

## Windows Subsystem for Linux
