# Installation

__Python3 is required to run the bot__

## Windows

1. Download the opus audio codec from the official page: __opusfile__ https://www.opus-codec.org/downloads/
2. Create a new directory under your __C__ drive called __opus__
3. Copy the __libopus-0.dll__ from the zip archive into the C:\opus directory
4. Rename the __libopus-0.dll__ to __opus.dll__
5. Add the __C:\opus__ directory to the __PATH__ variable in windows
6. Clone this repo with the submodules into a directory of your choice
```text
git clone --recurse-submodules https://github.com/Peter-Morawski/MumbleRoni.git
```
7. Install __pip install__ the requirements for the repo
```text
pip install -r requirements.txt
```
8. Configure the settings.yml to your server (for examples look into the *settings.yml.example*)
9. Run the run.py

## Linux