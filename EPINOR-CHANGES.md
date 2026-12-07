# EPINOR customization — v0.9.0

Based on the supplied ps5-webkit-autoloader-main.zip (v0.9.0).

Previously approved appearance:
- EPINOR labels in page titles, generated title strings, manifest comment and installer startup message.
- Same supplied 1280x720 WebP background embedded as Base64, without an external image request.
- Console and progress occupy 50% of viewport width and height together at bottom left, with 3% edge spacing.
- Translucent panels, readable console typography, medium blue accents (#3478C7).
- Removed extra footer copy and source link; retained functional status/error messages and repair controls.

Preserved from the NEW v0.9.0 sources:
- Relapse-only orchestrator and upstream removal of the Poops build/dispatch path.
- Updated dependency declarations, version header, runtime script sources and order.
- Latest progress parser, payloads, cache/repair logic and build files.
- Firmware HUD and optional grouped payload-log styles.
- LICENSE, credits and original dependency URLs.

Verification:
- Autoload, installer and selection-flow checks passed on both the original and modified versions.
- JavaScript/Python syntax and exact change-scope checks passed.
- elfldr check fails in both versions: src/standalone.js is absent.
- Modular-build check fails in both versions: Wobkot submodule is not initialized.
- No full build or PS5 hardware test was performed.
- No visual browser check was performed; the customized CSS is byte-identical to the previous customization.
- Separate previews use sample logs and do not load or run an exploit.

This ZIP contains modified source, not a compiled installer ELF or host executable.
