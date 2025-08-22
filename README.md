## Pastel Glass Chess

A single-file, modern-styled chess game built in plain HTML/CSS/JS with a glassmorphism aesthetic. Two players can play locally on the same device. All logic (UI, rules, and interactions) is contained in one `index.html` file.

### Features
- Responsive 8x8 chessboard with alternating light/dark pastel squares
- Unicode chess pieces placed in standard initial positions
- Legal moves for pawn, rook, knight, bishop, queen, king
- Turn switching with current player indicator
- Check detection and simplified checkmate/stalemate detection
- Move highlights (green dots for legal moves, red outline for captures)
- Move history panel (last 5 moves)
- Restart Game button
- Subtle animations and hover effects, modern fonts

Notes/limitations:
- Castling and en passant are not implemented
- Pawn promotion is automatic to a queen

### How to Run
This is a static web page — no build step or server is required.

- Option 1 (double-click):
  - Navigate to the project folder and double-click `index.html` to open it in your default browser.

- Option 2 (command line):
  - Windows PowerShell:
    - `start index.html`
  - macOS Terminal:
    - `open index.html`
  - Linux:
    - `xdg-open index.html`

- Option 3 (local server, optional):
  - Using Python 3: `python -m http.server 8000` then visit `http://localhost:8000/index.html`
  - Using Node (serve): `npx serve` then open the provided local URL

### How to Play
- Click a piece you own (White moves first), then click a highlighted destination square
- Green dots indicate legal non-capturing moves; red outline indicates a legal capture
- The status panel shows the current turn and recent moves
- Use the Restart Game button to reset the board

### Project Structure
- `index.html` — the entire app (HTML, CSS, JavaScript) in a single file
- `README.md` — this file

### Browser Support
Tested on current versions of Chrome and Edge. Any modern browser that supports ES6 and CSS grid should work.
