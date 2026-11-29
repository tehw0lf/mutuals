# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A static single-page app hosted on GitHub Pages that finds GitHub mutual followers between one or more users via the GitHub REST API (unauthenticated, public endpoints only).

No build step, no dependencies, no package manager — just `index.html` + `app.js`.

## Architecture

**Single user mode** (one username entered): Fetches that user's followers and following, then intersects them to show mutual followers.

**Multi-user comparison mode** (comma-separated usernames): Fetches followers and following lists for all users in parallel, then intersects across all lists to show users who follow all of them ("Mutual Followers") and users whom all of them follow ("Mutual Following").

### Key functions in [app.js](app.js)

- `fetchGitHubData(endpoint)` — paginated GitHub API fetch, follows `Link` headers for `rel="next"`
- `getMutualUsers(lists)` — reduces an array of user arrays to the intersection by `login`
- `findMutualFollowers(usernames)` — main entry point dispatching to single vs. multi-user logic
- `displaySection(title, data)` / `displayResults(message, data)` — DOM rendering helpers

### Theme

Dark/light toggle via `body.dark` CSS class. Also responds to `postMessage` events with `{ type: "theme", theme: "dark"|"light" }` for iframe embedding.

### Rate limiting

When the GitHub API returns 403 (rate limit exceeded) the page shows an error message. It never shows placeholder users.

## Development

Open `index.html` directly in a browser — no server required. For live reload during development, any static file server works (e.g. `python3 -m http.server`).

GitHub API rate limit for unauthenticated requests is 60 requests/hour per IP. Each username lookup requires 2+ requests (followers + following, each potentially paginated).
