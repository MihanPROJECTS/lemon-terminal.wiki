
# Lemon Terminal - Installation and Launch

## System Requirements
- **OS:** Linux (tested on Ubuntu, Fedora, Arch)
- **Python:** version 3.8 or higher (check with `python3 --version`)

---

## Dependencies
Before running from source, install the required Python packages:

```
customtkinter
psutil
```

Install them with:
```bash
pip install customtkinter psutil
```

> **Note:** Pillow is imported but not required. You can safely remove `from PIL import Image` from the code.

---

## Download
**Main repository:** [github.com/MihanPROJECTS/lemon-terminal](https://github.com/MihanPROJECTS/lemon-terminal)

**Releases page:** [github.com/MihanPROJECTS/lemon-terminal/releases](https://github.com/MihanPROJECTS/lemon-terminal/releases)

---

## Installation Methods

### Method 1: .deb Package (Recommended for Debian/Ubuntu)
1. Download `LemonTerminal_Linux_amd64.deb` from the [releases page](https://github.com/MihanPROJECTS/lemon-terminal/releases)
2. Double-click the `.deb` file to install via your Software Center, or run:
   ```bash
   sudo apt install ./LemonTerminal_Linux_amd64.deb
   ```
3. Open your application menu, search for "Lemon Terminal", and click the icon to launch

---

### Method 2: Binary File (All Linux Distributions)
1. Download the standalone `LemonTerminal` file or the `.tar.gz` archive from the [releases page](https://github.com/MihanPROJECTS/lemon-terminal/releases)
2. If you downloaded the archive, extract it:
   ```bash
   tar -xzf LemonTerminal.tar.gz
   ```
3. Make the file executable:
   ```bash
   chmod +x LemonTerminal
   ```
4. Run the terminal:
   ```bash
   ./LemonTerminal
   ```

---

### Method 3: Run from Source (For Developers)
1. Clone the repository:
   ```bash
   git clone https://github.com/MihanPROJECTS/lemon-terminal.git
   cd lemon-terminal/scr
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   Or manually:
   ```bash
   pip install customtkinter psutil
   ```
3. Run the terminal:
   ```bash
   python3 lemon.py
   ```

---

## First Launch
- Type `help` to see the full list of available commands
- Type `help <category>` for specific help (e.g., `help files`)
- Type `exit` to close the terminal

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Unknown file type" warning | This is normal for beta versions. Make the file executable (see Method 2, step 3) |
| `python3: command not found` | Install Python: `sudo apt install python3` (Ubuntu/Debian) |
| `ModuleNotFoundError: No module named 'customtkinter'` | Run: `pip install customtkinter` |
| `ModuleNotFoundError: No module named 'psutil'` | Run: `pip install psutil` |
| Terminal does not start | Ensure the file has execute permissions: `chmod +x LemonTerminal` |