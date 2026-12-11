# Ask Labby Integrated Button Fix

A targeted fix for the integrated Ask Labby button remaining visible in Pearson MyLab after disabling the Button toggle.

Based on AskLabby version 2.5.1.

## Why the original toggle could fail

The toggle saved the button preference correctly, but its visibility handler only searched the top-level document using `document.querySelectorAll(".smbLogo")`.

Pearson can display the button inside an iframe. Each iframe has its own document, and querySelectorAll does not search inside iframe documents.

The original visibility handler runs in a content script injected only into the top-level page, so it can miss buttons inside assignment frames.

It also only updates buttons present when the toggle is clicked. Buttons inserted or recreated afterward can appear again.

## What changed

Only one extension file was modified: `c7s4/c8fcc273.js`.

A small visibility handler was appended to the existing Pearson content script, which already runs in all matching frames.

The added code:

- Reads the saved `button` setting when each frame loads.
- Listens for changes through `chrome.storage.onChanged`.
- Applies `.smbLogo { display: none !important; }` when disabled.
- Removes the rule when the setting is enabled again.
- Keeps newly inserted buttons hidden while disabled.
- Prevents a stale startup read from overriding a newer setting change.

The CSS rule overrides the button's normal inline display styling without removing the element or its event handlers.

## Scope

The original bundled code was preserved, with the fix appended to one file. The other 429 extension files remain byte-for-byte unchanged.

The manifest, permissions, settings interface, branding, assets, and other features were not modified.

## Installation

1. Download this repository using Code → Download ZIP.
2. Extract the ZIP.
3. Open chrome://extensions.
4. Enable Developer mode.
5. Disable any other installed copy of AskLabby to avoid duplicate buttons.
6. Click Load unpacked.
7. Select the extracted folder containing manifest.json.
8. Refresh Pearson MyLab.

Use the Button toggle in AskLabby settings to hide or restore the integrated button.

## Validation

Focused checks passed for frame-scoped visibility, saved settings, repeated toggles, setting removal, unrelated storage changes, and stale startup reads.

All 17 JavaScript files passed syntax checks. File comparisons confirmed that only one extension file changed.

The checks used simulated documents and storage events. Live verification in Pearson MyLab is still needed.

## Project status

This is an unofficial modification of AskLabby 2.5.1, limited to integrated-button visibility.
