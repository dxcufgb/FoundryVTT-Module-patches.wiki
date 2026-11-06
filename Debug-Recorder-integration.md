# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. It holds only patch keys, counts and true/false values. It never includes names, window titles, copied text or positions.

**Snapshot**

- `patches`: each patch key's status (`off`, `targetInactive`, `applied` or `failed`)
- `runtimeErrors`: errors each patch caught after the world loaded
- `targets`: whether `popout` and `monks-tokenbar` are active
- `wrappers`: whether each patched method is still this module's version (`processKeyboardContext`, `handleChildDialog`, `contextMenuFixedPosition`), to spot another module replacing it
- `popout`: the number of popped-out windows
- `tokenBar`: `rendered`, `minimized`, `positionPatched`, `hasSavedPosition`, `dragging`, `fadeFixed`

**Breadcrumbs:** `patch.apply`, `patch.error`, `popoutCopy.passThrough`, `popoutRollDialogs.keepInMain`, `popoutContextMenus.move`, `tokenbarPosition.patchInstance`, `tokenbarPosition.save`, `tokenbarPosition.lockSnapBack`, `tokenbarPosition.reset`, `tokenbarFade.fix`, `rulerMove.move`, `rulerMove.paused`
