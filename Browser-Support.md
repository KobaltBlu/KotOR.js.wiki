# Browser Support

This app requires a modern browser with support for the following features:

Major browser features required for 100% support:
- File System Access API
- Native folder picker support
- WebGL Canvas
- CSS3
- Web Audio API
- Web Workers
- IndexedDB
- Gamepad API
- Pointer Lock API
- BroadcastChannel API
- ResizeObserver API
- IntersectionObserver API
- Clipboard API
- localStorage API
- Fetch API

If your browser is missing any of these features, the app will not work correctly.

| Browser | Support Status | Notes |
| --- | --- | --- |
| <img src="https://cdn.simpleicons.org/googlechrome/4285F4" alt="Chrome" width="16" height="16" /> Chrome | Supported | Native support. |
| <img src="https://cdn.simpleicons.org/googlechrome/0078D7" alt="Edge" width="16" height="16" /> Edge | Supported | Native support. |
| <img src="https://cdn.simpleicons.org/brave/FB542B" alt="Brave" width="16" height="16" /> Brave | Conditional | Supported when the File System Access API flag is enabled. <a href="%5BGuide%5D-Enable-File-System-Access-API-in-Brave">[Guide Here]</a> |
| <img src="https://cdn.simpleicons.org/firefoxbrowser/FF7139" alt="Firefox" width="16" height="16" /> Firefox | Not supported | Low or missing File System Access API support. |
| <img src="https://cdn.simpleicons.org/safari/0FB5EE" alt="Safari" width="16" height="16" /> Safari | Not supported | Low or missing File System Access API support. |

## Notes
The File System Access API is a critical feature because it enables direct read/write access to local files and folders, which this app relies on for opening, editing, and saving game assets without extra upload/download steps. It also mirrors the original game's direct file system access model, keeping the workflow and file layout aligned with how KotOR expects assets to be structured.
