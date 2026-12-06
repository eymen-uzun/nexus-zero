# Nexus;Zero — Alpha 1.0 (GitHub Pages)

This is a static Godot Web export. `index.html` is at the archive root. The Web runtime uses HTML, CSS, JavaScript, and WebAssembly; all game scripts, story data, character images and expressions, backgrounds, music, sound effects, fonts, and other runtime resources are bundled in `index.pck`. Keep the export files together and preserve their exact, case-sensitive names.

## Deploy

1. Extract the ZIP and confirm that `index.html` is in the extracted folder's root.
2. Upload the extracted files to the root of a GitHub repository, or to its `docs/` folder.
3. In the repository's **Settings → Pages**, select **Deploy from a branch**, choose the branch and the matching root or `/docs` folder, then save.
4. Open the GitHub Pages URL. No server-side code, backend, or build step is needed. The export uses relative paths and was tested under a project-site subpath as well as at the root.

Keep `THIRD_PARTY_NOTICES.txt` and `open-source-licenses.html` with the export.
