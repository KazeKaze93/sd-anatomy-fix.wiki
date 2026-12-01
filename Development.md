# Development

Developer documentation lives in the repository; this page only points to it.

- [docs/ARCHITECTURE.md](https://github.com/KazeKaze93/sd-anatomy-fix/blob/main/docs/ARCHITECTURE.md): layers (core, server side, A1111-family host, ComfyUI host, editor), the core modules, how a job goes from marks to variants, the editor-host messages, and where state lives.
- [docs/DEVELOPMENT.md](https://github.com/KazeKaze93/sd-anatomy-fix/blob/main/docs/DEVELOPMENT.md): running the tests, building the editor, trying the editor without a host, checking in reForge and ComfyUI, adding a node input.
- [ROADMAP.md](https://github.com/KazeKaze93/sd-anatomy-fix/blob/main/ROADMAP.md): stages and the status of each tool and preset.

In short:

- The core is Python 3.9+ with numpy, OpenCV and Pillow, and imports no host module.
- Tests run without a host and without a GPU: `python -m unittest discover -s tests -v`.
- The editor is React + TypeScript + Tailwind + shadcn/ui. `ui/dist` is committed, so a change to `ui/src` needs `npm ci` and `npm run build` in `ui/` (Node 20.19+) before committing.
- In the ComfyUI node, new inputs go at the end of `optional`, before `layout`, which stays last.

License: [AGPL-3.0](https://github.com/KazeKaze93/sd-anatomy-fix/blob/main/LICENSE).
