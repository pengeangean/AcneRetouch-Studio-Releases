# Changelog

## Version 1.1.0 - 2026-12-20

### Body reshape (new section on the Body page of the icon bar)

- AI reshape, Slim body, Heighten, Reduce head size, Slim neck, Neck length, Swan neck (left / right), Square shoulders (left / right), Enhance collarbones, Slim arms, Enhance bust, Slim waist, Slim belly, Enhance buttocks, Slim legs and Lengthen legs. Linked left / right sliders move together.
- People and their body points are found on the computer with the MediaPipe pose models (OpenCV Zoo, Apache-2.0). Nothing is uploaded.
- Smooth warps that keep long straight background lines straight; the preview and the exported photo get exactly the same reshape.
- Heighten and Lengthen legs change everyone in the photo at once and need some space above the heads or below the feet.

### Layout

- The icon bar of the Edit photos page moved to the right edge of the window, next to the panel it switches: Retouch, Body, Mask brush and Presets on top, then Show detections and Process all, and Settings at the bottom. Slightly larger icons. The Export button left the icon bar: export with EXPORT in the top bar or Ctrl+E, as before.
- New Body button in the icon bar (under Retouch): it shows Body Retouching and Body reshape; Retouch shows the face, skin and eye sections. All settings, presets, undo and Sync adjustments work as before.
- Edit page laid out like the reference screenshots: a bar above the photos with Mask brush (left) and Preset (right); the Original and Retouched labels sit on the photos next to the gap between them; larger filmstrip thumbnails; a wider right-hand panel.
- Right-hand panel: grey section headers with white titles; the reset arrow of a section appears once something in it was changed; the value is shown right of its slider; notes in a dark box; Left / Right pairs show the link button right of both sliders. All switches, reset buttons and value boxes are still there.
- The Fit button below the photo is wide enough for its Vietnamese and Khmer text.
- 18 messages and notes that were still in English are now translated into Vietnamese and Khmer (for example the Presets panel hint).

### Updates

- Manual Only: the program no longer looks for updates by itself. There is no check at start-up, no background check and no automatic download. Click Check for Updates in Settings > General or About & Support.
- Before anything is downloaded, the Update Center shows the release name, date, features and bug fixes, which are signed as part of the update information. Update Now approves the download and the installation; Not Now only closes the window and does not skip or postpone the version.
- The setting "Check for updates when the program starts" and the Remind Me Later and Skip This Version buttons were removed.

### Licence and support

- The licence agreement is complete: personal, non-commercial use on one computer per product key, the price (USD $25, one-time payment, no subscription or automatic billing), the refund policy, free replacement keys for a new computer, and the governing law (Kingdom of Cambodia).
- Support is available 24 hours a day, 7 days a week. Publisher: Pengeang Ean, Phnom Penh, Cambodia.

## Version 1.0.0 - 2026-12-11 - first public release

### Retouching

- Automatic acne and blemish detection with the on-device YuNet face detector; a skin-colour fallback is used when no face model is available.
- Acne removal with Natural, Balanced and Strong modes and an intensity slider; texture-preserving healing.
- Tools: pimples, facial blemishes, blackheads, whiteheads, facial spots, dark spots, shine, freckles, moles (off by default), skin smoothness, texture preservation, tone, brightness, clarity, uneven texture, dark circles, eye bags, eye wrinkles, smile lines, body blemishes and neck wrinkles.
- Mask brush (B): paint where a photo needs something different. Five masks: keep original, heal, smooth skin, even tone and add to skin; with brush size, edge softness, strength, eraser and undo.
- Contour-aware retouching: shadows along the jaw, fingers, ears and hair line are not mistaken for acne, and smoothing keeps contours sharp.
- Presets (built-in and your own), undo / redo, reset, sync adjustments to selected photos.

### Viewing

- Before / after: side by side, split view with a draggable divider, and hold \ to peek at the original.
- Show detections overlay (D), zoom, fit, 100 % view and full screen.

### Batch and export

- Photo library with thumbnails, multi-selection and drag-and-drop import of files and folders (JPG, JPEG, PNG, WEBP, TIFF).
- Batch processing in the background with an export queue: progress, pause, cancel and per-image status.
- Export to JPG, PNG, WEBP, TIFF or the original format; quality, resizing, file naming, 16-bit output and metadata options. Original photos are never overwritten.

### Application

- Dark interface with orange accents; English, Vietnamese and Khmer.
- Adjustable font, icon and slider size (Settings > Appearance), applied without a restart.
- Free 7-day trial, then a product key for each computer. Keys are checked on the computer itself, without an internet connection.
- Update Center: finds new versions, downloads them from GitHub, checks that they are genuine and installs them when you agree. The automatic check can be switched off in Settings > General.
- About & Support dialog, splash screen, user manual (F1).
- Settings in %APPDATA%\AcneRetouch Studio, logs and temporary files in %LOCALAPPDATA%\AcneRetouch Studio. Settings and presets from the pre-release name "Batch-Acne-Removal" are imported automatically.
- Clear messages for unsupported, damaged or very large image files and for a missing face model or missing program components.
- Windows installer (x64) with Start menu and optional desktop shortcut, and a portable single-file version.
