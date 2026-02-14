# Installation

This guide covers installing Lync on Windows, macOS, and Linux.

## Windows (Pre-built Binary)

The easiest way to install Lync on Windows is using the pre-built release.

### Steps

1. **Download the latest release** from the [[releases page](https://github.com/TheHeliPilot/lync/releases)](https://github.com/TheHeliPilot/lync/releases)
2. **Extract the archive** to your desired location
3. **Run `install.bat` as Administrator** to add Lync to your PATH
4. **Verify installation:**
   ```cmd
   lync --version
   ```

### Optional: VS Code Extension

For syntax highlighting in Visual Studio Code:

1. Download `lync-language-0.3.2.vsix` from the release
2. Open VS Code
3. Press `Ctrl+Shift+P` and select "Extensions: Install from VSIX..."
4. Select the downloaded `.vsix` file

## Build from Source

Building from source works on all platforms and gives you the latest development version.

### Requirements

- **CMake 3.29** or higher
- **C Compiler**: GCC, Clang, or MSVC
- **Git** (to clone the repository)

### Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/TheHeliPilot/lync.git
   cd lync
   ```

2. **Configure with CMake:**
   ```bash
   cmake -B build
   ```

3. **Build:**
   ```bash
   cmake --build build
   ```

4. **Install (optional):**
   ```bash
   # On Unix-like systems
   sudo cmake --install build
   
   # On Windows (run as Administrator)
   cmake --install build
   ```

### Platform-Specific Notes

#### Linux
```bash
# Install dependencies (Debian/Ubuntu)
sudo apt install build-essential cmake git

# Install dependencies (Fedora)
sudo dnf install gcc cmake git

# Build
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

#### macOS
```bash
# Install Xcode Command Line Tools
xcode-select --install

# Or use Homebrew
brew install cmake

# Build
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

#### Windows with MSVC
```cmd
:: Open "Developer Command Prompt for VS"
cmake -B build -G "Visual Studio 17 2022"
cmake --build build --config Release
```

## Verifying Installation

After installation, verify Lync is working:

```bash
# Check version
lync --version

# Compile a test program
echo 'def main(): int { print("It works!"); return 0; }' > test.lync
lync test.lync
./test
```

You should see:
```
It works!
```

## Setting Up Your Editor

### VS Code

1. Install the Lync extension (see Windows section above)
2. File associations are handled automatically for `.lync` files

### Vim/Neovim

Add to your `.vimrc` or `init.vim`:
```vim
autocmd BufRead,BufNewFile *.lync set filetype=c
```

### Sublime Text

Add to your user settings:
```json
{
    "file_patterns": ["*.lync"]
}
```

## Troubleshooting

### Command not found after installation

**Linux/macOS:**
- Add the install directory to your PATH in `~/.bashrc` or `~/.zshrc`:
  ```bash
  export PATH="$PATH:/path/to/lync/bin"
  ```

**Windows:**
- Ensure `install.bat` ran successfully
- Manually add to PATH via System Properties → Environment Variables

### CMake version too old

Download the latest CMake from [[cmake.org](https://cmake.org/download/)](https://cmake.org/download/)

### Compiler errors during build

Ensure you have a C23-compatible compiler:
- GCC 13+
- Clang 16+
- MSVC 2022+

## Next Steps

- [[Quick Start]] - Write your first Lync program
- [[CLI Usage]] - Learn compiler commands
- [[Your First Program]] - Detailed tutorial