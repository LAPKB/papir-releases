# Vial Releases

This repository hosts the auto-update manifest (`latest.json`) for [Vial](https://github.com/LAPKB/vial).

## Setup

This repo is configured with GitHub Pages to serve the `latest.json` file that the Vial app checks for updates.

**Update endpoint:** `https://lapkb.github.io/vial-releases/latest.json`

## How it works

1. When a new Vial release is published, the CI/CD workflow pushes the updated `latest.json` here
2. The Vial app checks this endpoint for new versions
3. If an update is available, users can download and install it

## Manual update

If needed, you can manually update `latest.json` with the release information from GitHub Releases.
