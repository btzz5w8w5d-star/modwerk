# PERL · testing (draft, 14 December 2026)

This draft is the Sprint 10 candidate of a private prototype. `python3 -B test_host.py` runs the controller test, the audio reference and the panel test. Emulator captures, traces, recordings, probes and images built from stock firmware stay on the author's computer, with the tools that made them; this file keeps only what they showed.

Every line below says what was observed and where. Nothing in this draft has PASS_HARDWARE.

**Version 0.2.0-experimental (this draft) is not tested on a unit.** Its code ran only in the emulator and on the host bench as listed. The hardware listening below was on an earlier private image (revision `40c10d68e`).

## Results

| Level | Test and result |
|---|---|
| PASS_HOST | C11 with UndefinedBehaviorSanitizer: 1, 2, 30, 60 and 120 s, three curves, extremes, monotonicity, reversals, out-of-range input, eight states and isolation. A 416-byte bench on the host. The test clock counts samples and does not read BPM. |
| PASS_HOST | RMS response at minimum resonance: LP 10 Hz 0.924492 and 5 kHz 0.0000449; HP 100 Hz 0.0000108 and 20 kHz 0.907180. At maximum resonance 0.518887 / 0.0000224 and 0.0000053 / 0.524674. Floating-point TPT reference. |
| PASS_DSP | Gain: 262,144 signed words checked, 10 P words, 114 instructions per 16 stereo frames. VOL LINEAR on its own: 35 P words, 7 X words per track, observed peak 422 instructions per 16 stereo frames. A reversal of a 120 s command at frame 3,200,048. |
| PASS_DSP | Filter and mix: 30 + 17 P words, 1,094 instructions per 16 stereo frames per track; 5 state words per channel, 5 coefficients per block. Six mode/type combinations compared with an integer oracle on impulse, noise, silence and reversals. |
| PASS_DSP | PERL VOL's output fed into a stock reverb on both DSP cores (private bench): the reverb tail rings on after the input reaches zero, as pre-FX1 processing should. |
| PASS_EMULATOR | Native ColdFire run of the controller test on stock MAIN, reply 0x5045524c, 4,842-byte fixture. Covers eight tracks, reversal, SETUP controls and exclusion conditions. |
| PASS_EMULATOR | Current Modwerk base and core-ot with the UI linked in. Gestures replayed on the panel bus: F sets FADE, SCENE gives XVOL back, FUNC+AMP and a press on F open PERL SETUP, C changes mode, NO returns to the panel. Images kept private. |
| BLOCKED | One test from the gesture to the project's PCM, a composable pre-FX insert and the command transport to both DSPs. The stock parameter copy is rewritten every frame and has no verified independent gain contract. |
| NOT_TESTED | Full stock/inactive-module null test during playback, Part/pattern changes and START SILENT, project save/reopen, retrigger with Flex and Static, STOP/restart, other machine types, simultaneous FX and automation. MIDI and master exclusions are tested in the controller. |
| NOT_TESTED | Worst case with four active tracks per core, hardware cycles, allocatable physical memory, command latency and listening to reversals on the unit. |

## Hardware reference

The hardware revision in the manifest is the Sprint 09.1 reference, `40c10d68e`. On boot 94 (4 Dec 2026) the author heard HP OUT/IN, T5 staying independent, an audible change with LP RES 3 and a small step during LP IN. The cold rollback matched the preflight byte for byte. The Sprint 10 MAIN (SHA-256 `32e0b6ead0b25f42365fe0054a2af14944dec8d80a31729769981d1df990f006`) needs its own physical qualification; its tests count as development only.

## Reproducing

Open `sdk/drafts/perl`.

```sh
python3 -B test_host.py                 # controller, audio reference and panel, with UBSan
python3 -B gen_spectral.py              # regenerates spectral_coeffs.h and cutoff_hz.h byte for byte
```

The DSP kernels run on the host in the dsp56300 interpreter (`npm run upstream:tools` for the assembler):

```sh
export DSP56300=/path/to/dsp56300       # a checkout with its build/ folder
sh verify-dsp.sh
python3 -B audition.py "$(mktemp -d)/pad.wav"
# Optional stereo PCM16 input at 44100 Hz
python3 -B audition.py "$(mktemp -d)/stem.wav" --input /path/to/stem.wav --mode PERL --hp --duration 30 --reverse-at 12
```

The render runs the real assembly in the interpreter with control tables prepared on the host. Per-block counts leave out the integration, transfers, other effects and the dispatcher. The module check, from the checkout root: `npm run module:doctor -- --draft perl`.

The panel reads the stock sample counter, which advances by 16. The host test checks that catching up time between panel events gives the same values, phase and remainder as advancing sample by sample, for every curve over 120 s, and that a long gap catches up in 24 iterations per active track.

## MKII acceptance, after emulator qualification

1. Before building a candidate: prove the AMP → audio path on both cores, show stock equivalence with PERL inactive and measure the maximum load with four tracks per core. Check that an enabled native SETUP descriptor keeps control of F.
2. Identify the installed OS and the firmware to return to, check current backups of the card and projects and the recovery procedure. Agree the controlled test with the unit's owner.
3. Try T1, T5 and a normal T8, then T8 as master and MIDI. Use Flex/Static, a stereo pad, an asymmetric source and long delays/reverbs. Record dry, wet and the stock baseline, also after an unmute.
4. Try 1 and 120 s, reversals, tempo change, SCENE, p-locks, LFOs, Part/pattern changes, retrigger, STOP and reload. Accept only with data, listening and a check of the return to the starting configuration.
