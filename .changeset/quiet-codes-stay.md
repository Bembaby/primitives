---
'@radix-ui/react-one-time-password-field': patch
'radix-ui': patch
---

Fixed pasting in `OneTimePasswordField`:

- Pasting text without valid characters keeps the current value instead of clearing it.
- A `readOnly` field can no longer be changed by pasting or by Ctrl/Cmd+Backspace.
- Ctrl/Cmd+V and other shortcuts work when the focused input holds the same character as the shortcut.
