__Python3 is required to run the bot__

## Windows

1. Download the opus audio codec from the official page: __opusfile__ https://www.opus-codec.org/downloads/
2. Create a new directory under your __C__ drive called __opus__
3. Copy the __libopus-0.dll__ from the zip archive into the __C:\opus__ directory
4. Rename the __libopus-0.dll__ to __opus.dll__
5. Go to https://ffmpeg.org/download.html and download the latest Windows build
6. Create a new directory under your __C__ drive called __ffmpeg__
7. Copy the content of the ffmpeg folder from inside the zip archive into __C:\ffmpeg__
8. Add the __C:\ffmpeg\bin__ directory to the __PATH__ variable fo Windows
9. Add the __C:\opus__ directory to the __PATH__ variable of Windows
10. Clone this repo with the submodules into a directory of your choice
```text
git clone --recurse-submodules https://github.com/Peter-Morawski/MumbleRoni.git
```
11. Install __pip install__ the requirements for the repo
```text
pip install -r requirements.txt
```
12. Configure the settings.yml to your server (for an example look into the *settings.yml.example*)
13. Run the run.py

## Linux
1.  Install ffmpeg
```text
sudo apt-get install libav-tools
```
2. Install the opus audio codec
```text
sudo apt-get install opus-tools
```