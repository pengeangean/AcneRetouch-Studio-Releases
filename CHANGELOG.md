# Changelog

## Version 1.2.0 - 2026-12-25

### Face (new Face button in the icon bar, under Retouch)

- Face-aware liquify: Eyes (size, height, width, tilt and distance, left and right), Nose (height, width), Mouth (smile, upper lip, lower lip, width, height) and Face shape (forehead, chin height, jawline, face width).
- It uses the face model the program already has. With two or more faces in a photo, choose which faces change under Faces to change.

### AI enhance and AI upscale

- New AI enhance section at the top of the Retouch page: one AI enhance slider improves light, colour, contrast, detail and noise, guided by the faces so skin tones stay natural. Fine-tune it with Light, Colour, Detail and Noise reduction.
- AI upscale (Off / 2x / 4x) in the AI enhance section: the exported copy is enlarged with the Real-ESRGAN model (BSD 3-Clause), on your computer. The preview keeps its normal size. The Export dialog can also set one size for all photos of an export.

### Clothes (new Clothes button in the icon bar)

- Remove wrinkles, Fold size and Keep fabric texture smooth the wrinkles of clothes; from about 60, Remove wrinkles also fills deep, sharp creases. Seams, stripes, checks, text and prints are kept.
- The clothes are found automatically. The new Clothes mask of the Mask brush adds areas or keeps them as they are.

### Sky (new Sky button in the icon bar)

- Replace the sky with one of six skies (Clear blue, Soft clouds, Golden hour, Sunset, Dusk, Dramatic clouds) or with a sky photo of your own.
- Replace sky, Sky brightness, Sky position, Edge softness and Match lighting. Hair, leaves and branches stay in front of the new sky. The new Sky mask of the Mask brush adds or keeps areas.

### Skin tone (new section on the Retouch page, under Skin Retouching)

- Auto evens the face, neck and body skin to the face's own healthy colour. Manual gives them the colour you choose: six skin colours, Choose colour... or the eyedropper (click the skin colour you want in the photo).
- Skin tone slider from 0 to 100 %. Shading, pores and texture stay; eyes, brows, lips and hair do not change.

### General

- Everything is done on your computer; nothing is uploaded. Original photos are never changed.
- All new texts are in English, Vietnamese and Khmer.
- Settings and presets from earlier versions open exactly as before: every new tool starts switched off.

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
