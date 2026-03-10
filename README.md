# 🎹 Virtual Piano

A **Python-based Virtual Piano** that allows users to play piano notes using their computer keyboard. The system reads MIDI files, converts them into a readable format, and maps them to keyboard inputs so users can trigger notes through global hotkeys.

---

## 🚀 Features
- Play piano notes using your **computer keyboard**
- **Global hotkey support** for triggering notes
- **MIDI file parsing** and conversion
- Simple **command-line interface**
- Lightweight and runs locally

---

## 🛠️ Tech Stack

| Component | Technology | Role |
|-----------|------------|------|
| **Frontend** | Python CLI, `pynput` | User interaction and global keyboard hotkey detection |
| **Backend** | Python 3.x | Handles MIDI parsing and binary-to-text conversion |
| **Database** | Local File System (`.mid`, `.txt`) | Stores songs, mapped sheets, and logs |
| **Integrations** | `pynput` | Connects the application with the OS keyboard buffer |

---

## 📂 Project Structure

```
virtual-piano/
│
├── songs/              # MIDI files
├── sheets/             # Converted text sheet music
├── logs/               # Execution logs
├── main.py             # Main application script
├── midi_parser.py      # MIDI to text conversion logic
├── key_mapper.py       # Keyboard mapping logic
└── README.md
```

---

## ⚙️ Installation

1. Clone the repository

```bash
git clone https://github.com/yourusername/virtual-piano.git
cd virtual-piano
```

2. Install dependencies

```bash
pip install pynput
```

3. Run the program

```bash
python main.py
```

---

## 🎼 How It Works

1. The program loads a **MIDI file**.
2. MIDI data is converted into **text-based note instructions**.
3. Notes are mapped to **keyboard keys**.
4. Users trigger notes using **global hotkeys**.

---

## 📌 Future Improvements
- GUI version of the piano
- Real-time MIDI playback
- Support for multiple instruments
- Custom key mapping

---

## 👨‍💻 Author
Developed as a Python project for learning **keyboard input handling and MIDI processing**.
