# Ghoul Valley Desktop — Windows build

This project wraps the official https://ghoulvalley.com/ website in an Electron desktop window.

## Build the EXE using a hosted Windows runner

1. Sign in to https://github.com/ and create a **new empty repository**.
2. Upload all files from this folder to the repository's `main` branch. Include the hidden `.github` folder and its `workflows` subfolder.
3. Open the repository's **Actions** tab.
4. Select **Build Ghoul Valley Windows installer** and click **Run workflow** (or wait for the push-triggered build).
5. Open the completed workflow run. Under **Artifacts**, download `Ghoul-Valley-Windows-Installer`.
6. Extract the downloaded artifact. It contains `Ghoul Valley Setup 1.0.0.exe`.

## Build locally

On Windows with Node.js installed, open Command Prompt here and run:
`npm install`
`npm start`
`npm run dist`

The installer is created in `dist`.

This is a web wrapper, not a modification of the game. Internet access is required.
