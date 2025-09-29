# Desktop-Music-Player
A GUI written in C / C++ for a desktop music player application including features such as drop-downs with plausible menu options, mechanisms for playing, pausing, and skip to next / previous songs, and responsive display. The drop-down menus currently just open up to generic message boxes. This was built using the [raylib](https://www.raylib.com/) / [raygui](https://github.com/raysan5/raygui) libraries!


NOTE: this is not an actual functional desktop app, just the GUI for one.


You can just download the `.exe` file in this repository and open it on your computer to preview and interact with this GUI.

## To run this on your local machine
1. Install gcc, g++, and other related tools on your machine if it's not already installed; for my Windows machine, I followed this tutorial: https://code.visualstudio.com/docs/cpp/config-mingw
2. For setting up the raylib / raygui environment I had pretty good success with this video: https://www.youtube.com/watch?v=c7FAQYImXMk
3. After the environment is set up, download the files in this repository and save them to the same folder.
4. You can make changes and generate a new .exe file by running the following command after cd-ing into the folder with these files: `g++ -o music.exe musicApp.cpp -I"<Path to your raylib src folder" -lraylib -lgdi32 -lwinmm`
