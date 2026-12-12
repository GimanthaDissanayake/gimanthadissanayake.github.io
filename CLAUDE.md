# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A single static contact card for Gimantha Dissanayake, hosted on GitHub Pages (`gimanthadissanayake.github.io`). There is no build step, package manager, bundler, JavaScript, or test suite. Files are served as-is.

## Development workflow

- Serve the directory with `python3 -m http.server 8000` and open http://localhost:8000.
- Pushing `master` deploys automatically via GitHub Pages. There is no separate deploy step.

## Architecture

- **`index.html`**: the whole site. Inline `<style>`, inline SVG icons, SEO tags (canonical, Open Graph, JSON-LD Person). Keep it dependency-free and JS-free.
- **`sitemap.xml`**: update `lastmod` when the page changes.
- **`google91f2259391f6d791.html`**: Google Search Console verification file; must keep its exact filename and content.
- **`favicon.ico`**: site icon.

## Writing style

- Never use an em dash (—) in prose, commit messages, or documentation written for this repo. Use a comma, colon, semicolon, or a separate sentence instead.

## Notes

- Don't introduce libraries, a build step, or a package manager unless explicitly asked.
