Electron launches the [main process](src/main.ts), which sets up a window and launches the [renderer process](<(src/renderer.tsx)>).
The renderer process is separated in a backend and frontend.

- The [backend](src/backend/Backend.ts) has access to the database, and provides functions for the frontend to interact with it (like endpoints in an API).
- The [frontend](src/frontend/App.tsx) fetches data from the backend based on the actions of the user, and stores this in the application state.

More detailed information can be found in the documentation of individual files and in the readme files of subfolders.