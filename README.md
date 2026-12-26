### sora

sora (sky / emptiness) -- minimal, debloated windows vista build turned into a linux-style tiling rice with rust userland.

### concept

 stripped core -- windows vista sp2 base with aero (dwm), defender, sidebar, and legacy bloat removed
 tiling wm -- custom port of glazewm adapted for nt 6.0 win32 api with scrolling layout and animations
 rust userland -- lightweight cli/tui tools and custom shell replacements instead of heavy stock components

## goals

 keep idle ram usage minimal inside vm / bare metal
 backport modern open-source rust utilities to vista using yy-thunks & custom win32 shims

### status

 work in progress -- currently setting up the vista sp2 vm environment and cross-compilation pipeline from arch linux.

### special thanks to

 fork of glazewm: florensm/glazewm (gplv3)
 
 fork of winpty: andfoy/winpty-rs (mit)
 
 rio terminal: raphamorim/rio (mit)
 
 cuted iso (recomend): https://archive.org/details/vlite_202308
 
 helix (tui writer): helix-editor/helix
 
 fetcher: Gobidev/pfetch-rs
 
