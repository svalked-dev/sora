sora (sky / emptiness) -- minimal, debloated windows vista build turned into a linux-style tiling rice with rust userland.

concept

• stripped core -- windows vista sp2 base with aero (dwm), defender, sidebar, and legacy bloat removed
• tiling wm -- custom port of glazewm adapted for nt 6.0 win32 api with scrolling layout and animations
• rust userland -- lightweight cli/tui tools and custom shell replacements instead of heavy stock components

goals

• keep idle ram usage minimal inside vm / bare metal
• replace explorer.exe with a keyboard-driven workflow
• backport modern open-source rust utilities to vista using yy-thunks & custom win32 shims

status

work in progress -- currently setting up the vista sp2 vm environment and cross-compilation pipeline from arch linux.
