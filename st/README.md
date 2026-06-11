# St
Tasteful yet minimal st configuration. Patched on st-0.9.3.

** Patches included **
st-dracula-0.8.5.diff
st-scrollback-0.9.2.diff
st-scrollback-mouse-0.9.2.diff
st-scrollback-mouse-altscreen-20220127-2c5edf2.diff

** How to patch **
```sh
git clone https://git.suckless.org/st
patch < ./Patches/st-scrollback-0.9.2.diff
patch < ./Patches/st-scrollback-mouse-0.9.2.diff
patch < ./Patches/st-scrollback-mouse-altscreen-20220127-2c5edf2.diff
patch < ./Patches/st-dracula-0.8.5.diff
```

