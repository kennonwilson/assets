# Assets Repository Standards

## Overview
This repository contains token information and logos used by Trust Wallet and other projects.

## Tech Stack
- **Language**: TypeScript
- **Automation**: GitHub Actions
- **Testing**: Jest

## Key Commands
- `npm run check`: Run validation scripts on all assets.
- `npm run fix`: Attempt to automatically fix common issues.
- `npm test`: Run unit tests for scripts.
- `npm run lint`: Run static code analysis.

## Structure
- `blockchains/<chain>/assets/<address>/`: Directory for each token.
- Each token folder must contain `logo.png` and `info.json`.
- `logo.png`: 256x256px to 512x512px, < 100kB, PNG.

## Coding Style
- Scripts should be written in clean, modular TypeScript.
- Follow the contribution guidelines in `CONTRIBUTING.md`.
