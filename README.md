# Frost Loom

Guide three frost tips across a frozen lake. Find room for every amber crystal in eight small puzzles.

[Open Frost Loom](https://winterlabs.srv1165436.hstgr.cloud/frost-loom/) · [Watch the 32-second film](https://winterlabs.srv1165436.hstgr.cloud/frost-loom/watch.html) · [Read the project notes](projects/frost-loom/README.md)

[![Frost Loom film poster](projects/frost-loom/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/frost-loom/watch.html)

Built for [Devs That Jam 36-hour Challenge #33](https://itch.io/jam/dtj36-33). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/frost-loom/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/frost-loom/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py frost-loom
```

To test the hosted app and film playback, run `python test/flows.py frost-loom --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/frost-loom/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/2eba6f24bcf22264663f15d44e192f63d85e12bf/projects/frost-loom/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/2eba6f24bcf22264663f15d44e192f63d85e12bf/motion/frost-loom) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/frost-loom.mp4). The film’s SHA-256 digest is `242a66f559807e85aed2d6ec228b02f54188dbaa63f11ec8457385fb88470455`.
