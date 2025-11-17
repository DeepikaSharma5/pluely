# Windows Focus Fix - WS_EX_NOACTIVATE Implementation

## Problem
On Windows, when the Pluely overlay window appears, it steals focus from the background application. This causes the background app to show "Focus: blurred" instead of "Focus: focused", making it obvious that Pluely is active.

## Solution
Applied the `WS_EX_NOACTIVATE` extended window style to the main window on Windows, matching the macOS implementation which uses `NSWindowStyleMaskNonActivatingPanel`.

## Technical Details

### Windows API Approach
- **Extended Style**: `WS_EX_NOACTIVATE` (0x08000000)
- **API Function**: `SetWindowLongPtrW` with `GWL_EXSTYLE`
- **Access Method**: `raw-window-handle` crate to get HWND from Tauri WebviewWindow

### Files Modified

#### 1. `src-tauri/Cargo.toml`
Added Windows-specific dependencies:
```toml
[target.'cfg(target_os = "windows")'.dependencies]
wasapi = "0.19.0"
raw-window-handle = "0.6"

[target.'cfg(target_os = "windows")'.dependencies.windows]
version = "0.57.0"
features = [
    "Win32_Foundation",
    "Win32_UI_WindowsAndMessaging",
]
```

#### 2. `src-tauri/src/lib.rs`
- Added Windows-specific imports for Win32 API
- Created `init_windows()` function to apply non-activating style on startup
- Created `apply_noactivate_style()` helper function
- Renamed macOS init function to `init_macos()` for consistency

#### 3. `src-tauri/src/window.rs`
- Added Windows-specific imports
- Applied `WS_EX_NOACTIVATE` in `setup_main_window()`
- Created public `apply_noactivate_style()` function for reuse

#### 4. `src-tauri/src/shortcuts.rs`
- Imported `apply_noactivate_style` function
- Applied style before showing window in:
  - `handle_toggle_window()` - main toggle shortcut
  - `handle_audio_shortcut()` - audio recording shortcut
  - `handle_system_audio_shortcut()` - system audio shortcut

### Implementation Pattern

The `apply_noactivate_style()` function works by:

1. Getting the raw window handle from Tauri's WebviewWindow
2. Extracting the Win32 HWND from the raw handle
3. Reading current extended window styles
4. Adding the `WS_EX_NOACTIVATE` flag via bitwise OR
5. Applying the updated styles

```rust
#[cfg(target_os = "windows")]
pub fn apply_noactivate_style(window: &WebviewWindow) {
    unsafe {
        if let Ok(handle) = window.window_handle() {
            if let RawWindowHandle::Win32(win32_handle) = handle.as_raw() {
                let hwnd = HWND(win32_handle.hwnd.get() as isize);
                let current_style = GetWindowLongPtrW(hwnd, GWL_EXSTYLE);
                let new_style = current_style | WS_EX_NOACTIVATE.0 as isize;
                SetWindowLongPtrW(hwnd, GWL_EXSTYLE, new_style);
            }
        }
    }
}
```

## Testing Instructions

### Build the Application
```bash
cd /Users/user/Desktop/pluely
npm run tauri build
```

### Test on Windows

1. **Install and run Pluely on Windows**

2. **Open a background application** (e.g., Notepad, Word, Browser with focus detector)
   - You can use this test page: `data:text/html,<html><body><h1 id="status">Checking...</h1><script>setInterval(() => {document.getElementById('status').textContent = 'Visibility: ' + document.visibilityState + ' • Focus: ' + (document.hasFocus() ? 'focused' : 'blurred');}, 100);</script></body></html>`

3. **Trigger Pluely to appear using the global shortcut** (default: Ctrl+Shift+Space)

4. **Verify the background app maintains focus**:
   - The test page should show: `Visibility: visible • Focus: focused`
   - The background application should NOT show "blurred" status
   - You should be able to continue typing in the background app

5. **Test all shortcuts**:
   - Toggle window (Ctrl+Shift+Space)
   - Audio recording shortcut
   - Screenshot shortcut  
   - System audio shortcut

6. **Expected Behavior**:
   - Pluely overlay appears on screen
   - Background application REMAINS focused (shows "Focus: focused")
   - User can still type in background app while Pluely is visible
   - Only when user clicks on Pluely input should focus transfer

## Comparison with macOS

### macOS Implementation
```objc
const NSWindowStyleMaskNonActivatingPanel: i32 = 1 << 7;  // 0x80 = 128
panel.set_style_mask(NSWindowStyleMaskNonActivatingPanel);
```

### Windows Implementation
```rust
const WS_EX_NOACTIVATE: u32 = 0x08000000;
SetWindowLongPtrW(hwnd, GWL_EXSTYLE, current_style | WS_EX_NOACTIVATE);
```

Both approaches prevent the window from activating and stealing focus when shown.

## Additional Notes

- The style is reapplied before each window.show() call to ensure it persists
- Frontend focus() calls are already guarded to avoid programmatic focus on Windows
- The dashboard window intentionally DOES NOT use this style (it should take focus)
- Only the main overlay window needs the non-activating behavior

## Verification

Build successful with only minor dead_code warnings (not errors):
```
Finished `dev` profile [unoptimized + debuginfo] target(s) in 2m 04s
```

All code changes are platform-specific using `#[cfg(target_os = "windows")]` to avoid affecting macOS or Linux builds.
