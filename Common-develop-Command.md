## Modify npm

If you use npm install in some subfolder, you need to return to the root of overleaf project to update lock file.
```bash
npm install --package-lock-only --ignore-scripts
```