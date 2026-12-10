# Browser Workflow Checklist

A small, dependency-light browser app used to validate the repository's Codespaces environment.

## Run

```powershell
npm install
npm run start
```

Open the forwarded port 4173 in the Codespaces Ports panel.

## Features

- Add checklist items.
- Mark items complete.
- Remove items.
- Persist the list in browser local storage.

## Development environment

The repository-level `.devcontainer/devcontainer.json` configures a Node.js development container, VS Code extensions, format-on-save, and port 4173 forwarding.
