# Installing `kion-auth`

## Before You Start

It is _highly_ recommended that you install this in a virtual machine that is permanently connected to zscaler. That way your local machine can stay unencumberd from the zscaler instability. The only downside to this recommendation is that you would then have to access the AWS console from your virtual machine (as zscaler is required to access the AWS console via the web).

Additionally, you would want to have your AWS config directory on your physical machine as a shared directory with the virtual machine, and configure this program to write to the credentials file in the shared AWS directory.

Users of macOS can build a macOS virtual machine using the UTM app (available for free) or VirtualBox. Users of Windows or Linux can build a VM of their preferred OS using VirtualBox or their preferred virtualization software.

## General Directions

 1. Download the [latest release](https://github.com/hmrd-forpeople/kion-auth/releases) for your platform.
 1. Create a [configuration file](https://github.com/hmrd-forpeople/kion-auth/blob/main/example.ini).
 1. (Linux and macOS) mark the binary as executable: `chmod +x kion-auth`.

## macOS Post-install Directions

The first time you try to run `kion-auth` on macOS, you'll hit some roadblocks with code signing due to how `pyinstaller` creates code signatures. It may seem scary, but you'll need to go through these steps to get `kion-auth` to work.

 1. After downloading, open a terminal and try to run `kion-auth` from the CLI. You will get a popup saying it couldn't be scanned for malicious code. Click "Done" on that popup.
<img width="571" alt="Screenshot 2025-05-21 at 12 44 46" src="https://github.com/user-attachments/assets/3c8d41a9-a580-435c-b92d-6f0dcdbae423" />

 2. Open System Settings, select Privacy & Security, and click "Allow Anyway" next to the item that says `kion-auth` "was blocked to protect your Mac.
<img width="827" alt="Screenshot 2025-05-21 at 12 45 14" src="https://github.com/user-attachments/assets/ae3cb4ce-6919-4ab0-ab36-574dfef2af8f" />

 3. Go back to your terminal, and run `kion-auth` from the CLI one more time. You'll get another popup asking if you want to open `kion-auth`. Click "Open Anyway".
<img width="571" alt="Screenshot 2025-05-21 at 12 45 34" src="https://github.com/user-attachments/assets/974ac7c2-cb4d-44bc-aeba-eb440c61e28a" />
