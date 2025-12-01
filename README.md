# Commander Keen Web Player

## Getting Started
1. **Unzip** `keen_player.zip` (if you haven't already).
2. You will see:
   - `index.html`: The game player.
   - `game.zip`: The game data.
   - `README.md`: This file.

## How to Play
Due to browser security restrictions (CORS), you cannot simply double-click `index.html` to run the game locally in some browsers. You must serve it via a local web server.

### Option 1: Using Python
If you have Python installed, open a terminal in this folder (`keen_player`) and run:
```bash
python3 -m http.server
```
Then open your browser to `http://localhost:8000`.

### Option 2: VS Code
If you use VS Code, open the `keen_player` folder and use the "Live Server" extension.

## Controls
- **Arrows**: Move
- **Ctrl**: Jump
- **Alt**: Pogo
- **Space**: Fire
- **Enter**: Status / Menu
- **Esc**: Menu

*Note for Mobile Users:* The player includes a fix for Bluetooth keyboards to prevent page scrolling when using Arrow keys.
