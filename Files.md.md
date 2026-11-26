# Files: import and export

The **Files** tab moves files between your computer and the environment.

## Import (computer to environment)

- **Drag and drop** files or folders onto the drop area, or use **Browse files...** / **Browse folder...**.
- **Into subfolder** puts them in a subfolder of the workspace (blank for the workspace itself).
- **Persistent environments**: files are copied into the environment's workspace folder on its drive. It is also the
  folder shown as `/workspace` inside the container.
- **One-time environments**: files are copied straight into the running container (`/workspace`), since there is no host folder.

The tree below shows the workspace contents; double-click opens a file on your computer.

## Export (environment to computer)

1. Choose the file or folder inside the environment with **Browse environment...** (typically from `/workspace/dist`).
2. Choose a destination folder on your computer with **Browse...**.
3. Press **Export**.

Export works for persistent and one-time environments and is how you keep results from a one-time environment before it
is discarded. The Build tab can pre-fill the export path with your output folder.

## Tips

- A one-time environment is discarded when it stops. The Files tab reminds you to export first.
- A persistent environment's workspace is also an ordinary folder on its drive; you can open it in your file manager
  (**Workspace folder** on the Environments tab).
- Files you import are **copied**, not linked. Changes inside the environment do not change your originals.