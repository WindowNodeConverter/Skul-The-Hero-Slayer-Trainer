# Skul-The-Hero-Slayer-Trainer
**Author:** WindowNodeConverter

## Overview
Skul-The-Hero-Slayer-Trainer is an open‑source companion for *Skul: The Hero Slayer*. It provides players with convenient ways to modify save data, adjust in‑game parameters, and automate repetitive actions, enhancing the overall gameplay experience while keeping everything transparent and community‑driven.

## Features

- **Save file editor** – View and edit character stats, inventory, and progression data.
- **Parameter tweaks** – Adjust difficulty settings, enemy spawn rates, and other gameplay variables on the fly.
- **Automation helpers** – Scripts to automate grinding tasks such as repetitive runs or resource collection.
- **Cross‑platform** – Works on Windows and Linux (requires .NET 6.0 or later).
- **Open source** – Fully licensed under the MIT License; contributions are welcome.

## Getting Started

### Prerequisites

1. [.NET 6.0 Runtime](https://dotnet.microsoft.com/download) (or newer) installed on your system.
2. A legitimate copy of *Skul: The Hero Slayer* installed.

### Installation

1. Download the latest release from the button below.
2. Extract the archive to a folder of your choice.
3. Run `SkulTrainer.exe` (or `SkulTrainer.dll` with `dotnet run` on Linux).

### Basic Usage

| Step | Action |
|------|--------|
| 1 | Launch the program and click **Load Save** to open your current save file. |
| 2 | Navigate the tabs to edit stats, items, or game settings. |
| 3 | Click **Apply Changes** to write the modifications back to the save file. |
| 4 | Use the **Automation** tab to select a script and press **Start** to run it. |
| 5 | Save the file again before launching the game. |

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Make your changes and ensure they pass the existing tests (`dotnet test`).
4. Open a Pull Request with a clear description of your changes.

See `CONTRIBUTING.md` for detailed guidelines.

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

## Download / Get Started

<a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

---

*Enjoy a smoother adventure in Skul: The Hero Slayer!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```