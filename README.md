# 🎵 C++ Music Player (Terminal-Based)

Welcome to **C++ Music Player**, a sleek and interactive command-line application built using **pure C++**, leveraging **struct-based DSA (Doubly Linked List)**. Designed to simulate a music player, it supports **MP3, MP4, WAV, and more** with a cool animated UI — all running inside your terminal! 😎🎶

---

## ✨ Features

- 🎶 Add songs to your playlist dynamically
- 📃 View a playlist
- ▶️ Play the current song
- ⏭️ Move and Play the next song
- ⏮️ Play the previous song
- 🔁 Autoplay all songs in sequence
- 🧠 File type recognition (audio/video)
- 🖥️ Stylish, colorful terminal UI (cross-platform safe)
- ♻️ Clean memory management with destructor
- ⚙️ Powered by **Doubly Linked List** (no class, just `struct`!)

---

## 🛠️ How It Works

- Every song is stored as a `struct Song` node with:
- `title`, `filepath`, `next`, `prev`, and `sound`.
- The app tracks a `head` and `current` pointer for the playlist.

---

### 🔧 Requirements:

- chcp 65001  -> Run in the terminal to set the code page to UTF-8.
- Updated version of g++ compiler (MinGW / CodeBlocks / VSCode setup)
- CMake (v4.5.0)
- Some media files like(MP3, MP4, WAV)

---

### 📁 Project Structure

```bash
music-player/
├── CMakeLists.txt         # CMakeLists file to compile code
├── external
│   └── miniaudio
│       ├── miniaudio.c    # miniaudio lib implementation
│       └── miniaudio.h    # miniaudio lib header
├── README.md              # You’re reading it 🙂
└── src
    ├── functions.h        # Core functionalities (add/play/next/etc.)
    ├── main.cpp           # Entry point with menu logic
    └── menu-ui.h          # UI elements (colors, header, menu)
```

---

### 🛠 Steps to Run

**Download & Install**

```bash
git clone https://github.com/fahadkhan008/Music-Player
cd Music-Player/
mkdir build/                # create a build directory
cmake -S . -B build         # build the project
cmake --build build         # compile the code
./build/melodify.exe        # run the project (Windows)
./build/melodify            # run the project (Linux)
```

**Path format**

```bash
C:\\Users\\YourName\\Music\\song1.mp3   # Windows path format
/home/YourName/Music/song1.mp3          # Linux path format
```
