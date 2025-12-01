# Commander Keen Web Player

## Files
- `keen/CKeen1/`: Contains the unzipped game files (as requested).
- `game.zip`: A bundle of the game files + configuration for the web player.
- `index.html`: The web player interface.

## How to Play
Due to browser security restrictions (CORS), you cannot simply double-click `index.html` to run the game. You must serve it via a local web server.

### Option 1: Using Python
If you have Python installed, run this command in this directory:
```bash
python3 -m http.server
```
Then open your browser to `http://localhost:8000`.

### Option 2: VS Code
If you use VS Code, you can use the "Live Server" extension.

## Controls Fix
The `index.html` file includes a script that captures keyboard events (Arrow keys, Space, Ctrl, Alt) to prevent the browser from scrolling or performing default actions. This fixes issues with Bluetooth keyboards on mobile devices.
