Next Best Move Overlay (OpenCV + Stockfish)

A real-time computer vision overlay for Windows that reads the chessboard from the screen, calculates the best move using the Stockfish engine, and draws a transparent, click-through arrow directly over the board.
⚠️ IMPORTANT DISCLAIMER:
This software was developed exclusively for educational purposes, computer vision study, and local testing against bots. Using real-time engine assistance in online matches violates the Fair Play policies of Chess.com and Lichess.org and will result in a permanent account ban. The author is not responsible for any misuse of this tool.

✨ Features

• Real-Time Screen Recognition: Uses OpenCV edge detection and color filtering to read board states without injecting code into the browser.
• Automatic Side & Turn Detection: Works seamlessly playing as White or Black, tracking turn alternation, castling rights, and new games automatically.
• Click-Through Transparent UI: Built with PyQt5 so mouse clicks pass right through the arrow overlay.
• Auto-Hide: Automatically hides the arrow if you switch tabs, minimize the browser, or leave the board page.

📦 Downloads

Go to the Releases page to download the standalone Windows executables:
• next_best_move_chess.com-windows-x86-64.zip — Calibrated for Chess.com (maximized browser window, 100% zoom, default theme).
• next_best_move_lichess.org-windows-x86-64.zip — Calibrated for Lichess.org (maximized browser window, 100% zoom, default brown theme).

🖥️ Requirements & Usage

1. Open a match against a bot in a maximized browser window (do not use F11 fullscreen mode) with zoom set to 100%.
2. Extract the .zip file and run the .exe.
3. To close the program, hover over its icon on the Windows Taskbar and click the X on the preview window.

🙏 Credits & License

• Powered by the open-source Stockfish Chess Engine (licensed under GPLv3).
