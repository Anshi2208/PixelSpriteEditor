# PixelSpriteEditor

A Qt-based sprite editor for drawing pixel art and previewing it as an animation, built with an MVC architecture.

Built as a group project for CS 3505 at the University of Utah.

> This repository is a project showcase and does not contain the source code.

### 📸 Sprite Editor UI

<img width="1919" height="1006" alt="Sprite editor with a smiley face on the canvas, color choices on the left and animation frames on the right" src="https://github.com/user-attachments/assets/c3f27f81-5fc7-4ffc-8fe3-26891a4fa2a5" />

## ✨ Features

**Drawing**
- Pixel-by-pixel drawing with a brush and eraser
- Color palette and custom color picker
- Grid-based canvas with adjustable size
- Undo and redo

**Animation**
- Add and delete frames
- Playback preview with adjustable frames per second
- Onion skin overlay for lining up one frame with the next

**Files**
- Save and load sprites as JSON

## 📁 Project structure

```text
/src
    main.cpp
    canvas.cpp / .h
    canvasmodel.cpp / .h
    pixeleditor.cpp / .h
    tools.cpp / .h
/resources
    icons, colors, UI files
```

## 🧪 Tests

Unit tests cover:
- Canvas behavior
- Drawing operations
- Undo and redo
- Color selection

## 🛠️ Built with

C++ and Qt
