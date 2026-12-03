Stockfish is optional. To bundle it, run from the project folder:

  cd web
  npm install stockfish
  node tools/add-stockfish.js

This copies the single-threaded "lite" build here and writes engine.json.
Without it the app uses its built-in engine. See README.md for the GPL licence note.
