|            | Windows | Linux | MacOS | iOS | Android |
|------------|---------|-------|-------|-----|---------|
| **Chrome** | ✓      | ✓     | ?      | N/A   |   ✓    |
| **Firefox**| ✓      | 🐢     | ?     | N/A   |   ✓    |
| **Safari** | N/A      | N/A      | ✓     | ✓   |   N/A    |

🐢 - Slow rendering

? - Untested

Vizanti should generally work with all browsers, and contains considerable hacky workarounds for e.g. Safari support on iOS without HTTPS. 

In practice though, it's most often tested using Chrome on Android, Windows and Ubuntu so those environments are likely to have fewer bugs and better performance.

If you are seeing unusually slow rendering in Chrome on Linux, set "Force color profile" to "sRGB" in `chrome://flags/#force-color-profile`. This should speed up canvas rendering.