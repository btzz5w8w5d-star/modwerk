# PERL · provenance

PERL's C and DSP56300 sources and its generated tables (`gen_tables.py`) are original work by Endrew, MIT. Nothing in this folder is copied from firmware, from another module or from another project. No firmware, stock code or tables, memory dumps, traces or images built from firmware are in this folder: the author's emulator and hardware evidence stays on the author's computer, and only conclusions are written here.

| Source | Use |
| --- | --- |
| Modwerk `sdk/machines/octatrack/dsp-sites.json` | Reference: where the dispatcher runs FX1, and the key bus tap PERL must not take over. |
| Mute Modes, Sidechain Compressor (Modwerk, MIT) | Reference only: how other modules reach the signal before FX1. No code reused. |
| Elekloader `mods/core-ot` hooks `ev_key`, `ev_enc`, `ev_draw` (GPLv2) | Subscribed to through `mod.json`, as every Octatrack module does. |
| DaisySP `Svf` (MIT, after Andrew Simper's published SVF) | Reference for the filter topology. PERL's TPT filter and fixed-point kernel are its own. |
| dsp56300 interpreter (GPLv3) | Used locally by `verify-dsp.sh` to run the kernels on the host. Not distributed. |
