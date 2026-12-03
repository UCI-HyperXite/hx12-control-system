# hx12-control-system

## Running the GUI

### Prerequisites

- **Node.js** (includes `npm`). Download and install it from https://nodejs.org.
- Make sure Node.js is **added to your PATH**. The installer has an option for this, and it's usually on by default. To check, open a new terminal and run:
  ```
  node -v
  npm -v
  ```
  Both commands should print a version number.

### Setup (first time only)

1. Open a terminal and navigate to the GUI project folder:
   ```
   cd gui/gui
   ```
2. Install the dependencies:
   ```
   npm install
   ```
3. Close and reopen PowerShell and VS Code. Already-open terminals won't see the new PATH. This is if you have PowerShell and/or VSCode open before running the command above.

### Start the GUI

From the `gui/gui` folder, run:

```
npm run dev
```

The terminal will print a local URL (usually something like `http://localhost:5173`). Open it in your browser to see the GUI. Press `Ctrl+C` in the terminal to stop it.

### Troubleshooting

- **`'npm' is not recognized` / `command not found`:** Node.js isn't on your PATH. Reinstall Node.js or add it to PATH, then open a new terminal.
- **Errors about missing modules:** Run `npm install` again in `gui/gui`.