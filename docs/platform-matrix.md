# Platform support

Paste Image Next uses the VS Code paste provider and `workspace.fs`. The destination must be writable. Read-only virtual filesystems are rejected before reading image bytes or offering an edit.

| Environment | Requirements and limits |
| --- | --- |
| Windows, macOS and Linux | The editor and operating system must expose image data to the paste provider. |
| Web and writable virtual workspaces | The browser must allow image paste and the filesystem provider must support creating the asset. |
| WSL, Remote SSH, Dev Containers and Codespaces | The extension writes through the workspace provider. Clipboard access depends on the client. |
| Restricted Mode | The extension does not execute workspace code or start native helpers. |
