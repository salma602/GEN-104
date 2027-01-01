# The Lost Relics

A 2D game written in C++ with SFML, built for a graphics course.

## What it is

The game runs from a menu, loads its assets at start-up, tracks progress in a save file, and keeps a history of runs. Rendered at 60 FPS with SFML's graphics and audio modules.

## Stack

C++ with SFML (`sfml-graphics`, `sfml-window`, `sfml-audio`, `sfml-network`) and OpenAL for audio.

## Layout

```
The Lost Relics 60-FPS/
  The Lost Relics.cpp   main game source
  Menu.cpp, Menu.h      menu and navigation
  assets/               sprites, fonts, audio
  data.txt              game data
  history.txt           run history
  savevariable.txt      saved state
```

## Running it

Open the project in Visual Studio, make sure the SFML DLLs sit next to the executable, and build. A prebuilt `The Lost Relics.exe` is included.
