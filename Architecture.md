Electron launches the [main process](src/main.ts), which sets up a window and launches the [renderer process](<(src/renderer.tsx)>).
The renderer process is separated in a backend and frontend.

- The [backend](src/backend/Backend.ts) has access to the database, and provides functions for the frontend to interact with it (like endpoints in an API).
- The [frontend](src/frontend/App.tsx) fetches data from the backend based on the actions of the user, and stores this in the application state.

More detailed information can be found in the documentation of individual files and in the readme files of subfolders.

## Libraries and frameworks

| Name                                                                        | Function            | Description                                                                                                                                                                                                                                 |
| --------------------------------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Electron](https://electronjs.org/docs/tutorial/quick-start)                | Application runtime | Makes it possible to run a website as a desktop application.                                                                                                                                                                                |
| [ReactJS](https://reactjs.org/docs/getting-started.html)                    | UI library          | Makes it painless to create interactive UIs. Design simple views for each state in your application, and React will efficiently update and render just the right components when your data changes.                                         |
| [MobX](https://mobx.js.org/getting-started.html)                            | State management    | This is where the application state is managed. Entities fetched from the backend are stored here, actions are used to update them and they are observable so that the UI can update accordingly.                                           |
| [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) | Database            | IndexedDB is built-in to browsers so this was the easiest to configure. A downside is that is only works in the renderer process of Electron. A strong alternative would be SQLite3.      