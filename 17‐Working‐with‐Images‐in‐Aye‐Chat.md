Aye Chat supports attaching images to your AI prompts so multimodal models can see and analyze visual content alongside your code.

There are two ways to attach images:

1. **`@filename`** — attach an image file from your project.
2. **`paste-image`** — attach an image from your system clipboard. (NOT RELEASED YET)

---

## Supported Image Formats

| Extension | MIME Type | Notes |
|-----------|-----------|-------|
| `.png` | `image/png` | Recommended |
| `.jpg` `.jpeg` | `image/jpeg` | |
| `.webp` | `image/webp` | |
| `.gif` | `image/gif` | First frame only for most models |

Extension detection is case-insensitive: `Screenshot.PNG` works the same as `screenshot.png`.

---

## Method 1: Attach Image Files with `@`

Use the existing `@filename` syntax to attach image files from your project.

### Basic usage

```text
describe @screenshot.png
```

Output:

```text
📎 attached: screenshot.png (image/png, 142 KB)
```

The model receives the image and responds based on its contents.

### Multiple images

```text
compare these two designs @mockup-v1.png @mockup-v2.png
```

Each image prints its own attachment summary. The model receives all attached images.

### Images from subdirectories

```text
describe @design/mockup.png
describe @screenshots/photo.jpg
```

Paths are relative to the project root.

### Mixed source files and images

```text
review @src/ui.py against this mockup @design/mockup.png
```

Behavior:

- `src/ui.py` is included as source text.
- `design/mockup.png` is attached as an image.
- Automatic source/RAG search is skipped because an explicit source file was referenced.
- The model sees both the code and the image.

### Image-only prompts keep normal source search

When only images are referenced (no source files), RAG/automatic source search remains active:

```text
using this screenshot, explain what part of the code might render this @screenshot.png
```

Behavior:

- The image is attached.
- Automatic source search still runs to find relevant code.
- The image reference does not suppress source search.

### Image-targeted globs

Glob patterns that resolve exclusively to image extensions attach images:

```text
describe all screenshots @screenshots/*.jpg
```

Behavior:

- All matching `.jpg` files under `screenshots/` are attached.
- Attachment summaries are printed for each.

### Directory and generic globs exclude images

Directory references and generic globs do not accidentally attach images:

```text
explain @src/
summarize @src/*.*
```

Behavior:

- Text/source files are included.
- Image files in the same directory are not attached.
- To explicitly attach an image that would otherwise be excluded, reference it directly:

```text
describe @src/icon.webp
```

---

## Method 2: Paste from Clipboard with `paste-image`

The `paste-image` command reads an image from your system clipboard and stages it for the next AI prompt.

### Basic usage

```text
paste-image
```

Output:

```text
📎 attached: clipboard-20250118-153045.png (image/png, 142 KB)
Attached clipboard image to the next AI prompt.
```

Then type your prompt:

```text
describe this screenshot
```

The staged clipboard image is sent with the prompt.

### Multiple clipboard images

Multiple `paste-image` calls accumulate:

```text
paste-image
paste-image
compare these two screenshots
```

Both staged images are sent with the prompt.

### Clipboard images combined with `@` references

```text
paste-image
review @src/ui.py against the screenshot I just pasted
```

Behavior:

- The clipboard image and the source file are both included.
- Automatic source search is skipped because an explicit source file was referenced.

### When the clipboard image is sent

- Staged clipboard images are sent with the **next normal AI prompt** only.
- After a successful send, staged images are cleared.
- If the LLM call fails (network error, timeout), staged images are kept for retry.
- If the selected model does not support images, the prompt is rejected but staged images are kept so you can switch models.

### Clearing staged images

Staged clipboard images are cleared automatically after a successful prompt. If you want to clear them manually:

```text
clear-attachments
```

### Clipboard errors

No image in clipboard:

```text
No image found in clipboard. Copy an image to the clipboard and try `paste-image` again.
```

Clipboard not available (e.g. headless server):

```text
Clipboard image paste is not available on this system.
```

On Linux, the error may suggest installing a clipboard tool:

```text
Clipboard image paste is not available. On Linux, install wl-paste (Wayland) or xclip (X11).
```

Oversized image:

```text
Clipboard image exceeds the image size limit. Copy a smaller image to the clipboard and try again.
```

### Platform notes

| Platform | Clipboard Method |
|----------|------------------|
| macOS | Pillow (`PIL.ImageGrab`) |
| Windows | Pillow (`PIL.ImageGrab`) |
| Linux (Wayland) | `wl-paste --type image/png` |
| Linux (X11) | `xclip -selection clipboard -t image/png -o` |

Pillow is a required dependency. On Linux, `wl-paste` or `xclip` must be installed separately.

### SSH sessions

Clipboard image paste does not work over SSH because the clipboard lives on your local machine while `aye chat` runs on the remote host. The two clipboards are not connected.

Over SSH, copy the image file to the remote machine and use `@filename` instead:

```bash
# From your local machine
scp screenshot.png remote-host:~/project/screenshot.png

# In your remote aye chat session
describe @screenshot.png
```

---

## Model Requirements

Image attachments require a **multimodal model** — one that supports image input.

If the selected model does not support images, the prompt is rejected before any API request is made:

```text
Error: The selected model 'model-name' does not support image input.
Choose a multimodal model or remove the image reference.
```

To check or change models:

```text
model
```

Models with image support are indicated in the model list.

### Local and offline models

Local and offline model plugins do not support image attachments. If you attempt to attach an image while using a local or offline model, you will see a clear error:

```text
The configured local LLM endpoint does not support image attachments in this client.
Switch to a multimodal cloud model or remove the image reference and try again.
```

or for offline models:

```text
Offline models do not support image attachments.
Switch to a multimodal model or remove the image reference and try again.
```

---

## Image Size Limits

Images are validated against a client-side size limit before being sent. If the image exceeds the limit, it is rejected:

```text
Image too large: screenshot.png is 3.2 MB, limit is 2.0 MB.
```

The image is not silently dropped or resized. Reduce the image size before attaching.

---

## Ignore Rules

Images respect the same ignore rules as source files:

- `.gitignore` patterns
- `.ayeignore` patterns

Ignored images are not loaded or sent, whether referenced directly or through globs:

```text
# If ignored/ is in .gitignore:
describe @ignored/secret.png     # not attached
describe @**/*.png               # ignored images are excluded
```

---

## The `with` Command and Images

The `with` command does **not** support image files:

```text
with screenshot.png: describe this
```

Output:

```text
The 'with' command does not support image files yet. Use @screenshot.png in your prompt instead.
```

Use `@filename` syntax for images:

```text
describe @screenshot.png
```

The `with` command continues to work normally for text/source files:

```text
with src/main.py: explain this function
```

---

## Known Limitations (v1)

### `paste-image` and `with` / `blog`

Staged clipboard images are only consumed by normal AI prompts. If you run `paste-image` and then use a `with` or `blog` command, the staged image is **not** sent with that command. It remains staged for the
next normal prompt.

### No image generation

Aye Chat supports image **input** only. It does not generate images.

### No image resizing or conversion

Images are sent as-is. There is no client-side resizing, compression, or format conversion.

### No image URLs

Pasting an image URL does not download or attach the image. Use `@filename` after saving the image locally, or copy the image to the clipboard and use `paste-image`.

---

## Privacy and Security

### What is sent

- Image bytes are base64-encoded and sent to the backend as part of the `attachments` field.
- Only the backend and the selected model provider see the image content.

### What is never logged or stored locally

- Image bytes and base64 data are **never** printed in debug output, verbose output, error messages, telemetry, or feedback.
- Debug mode shows only safe metadata: file name, MIME type, byte size.
- Telemetry records only a coarse event name (e.g. `LLM clipboard` or `LLM @ attachment`) without any image metadata.

### Clipboard images

- Clipboard images are held in memory only.
- They are not written to `.aye/`, temp files, or any disk location.
- They are cleared from memory after a successful send or when you exit the session.

---

## Quick Reference

| Action | Command |
|--------|---------|
| Attach image file | `describe @screenshot.png` |
| Attach multiple images | `compare @a.png @b.png` |
| Attach images from a folder | `describe @screenshots/*.jpg` |
| Mix source + image | `review @src/ui.py against @mockup.png` |
| Paste from clipboard | `paste-image` then type your prompt |
| Clear staged clipboard images | `clear-attachments` |
| Check/change model | `model` |
| Undo AI changes | `restore` or `undo` |

---

## Troubleshooting

### "does not support image input"

The selected model is not multimodal. Run `model` and select one that supports images.

### "Image too large"

Reduce the image file size below the configured limit before attaching.

### "No image found in clipboard"

Make sure you copied an image (not text or a file path) to the clipboard before running `paste-image`.

### "Clipboard image paste is not available"

- On Linux: install `wl-paste` (Wayland) or `xclip` (X11).
- Over SSH: clipboard paste does not work. Use `@filename` after copying the file to the remote machine.

### Image attached but model ignores it

Some models may not describe images in detail unless asked specifically. Try a more explicit prompt:

```text
describe every element visible in this screenshot @screenshot.png
```

### `with` rejects my image

Use `@filename` instead of `with`:

```text
# Does not work:
with screenshot.png: describe this

# Works:
describe @screenshot.png
```

### Staged clipboard image not sent with `with` or `blog`

This is a known v1 limitation. Staged clipboard images only attach to normal AI prompts. The staged image remains available for the next normal prompt.