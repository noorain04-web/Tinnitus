# Tinnitus Assessment Workspace

A mobile-first browser workspace for supervised tinnitus assessment and sound-management discussion.

## Modules
- Pure-tone audiometry preparation: manual right/left threshold entry from calibrated audiometry, conventional frequencies and extended high-frequency fields up to 16 kHz. A browser tone presentation demo is included but is not a threshold-seeking calibrated audiometer.
- Tinnitus pitch matching: manual logarithmic frequency adjustment, octave nudging and a pairwise 2AFC comparison workflow. The 2AFC module records which of two alternatives the patient judges closer; it is an assisted comparison task, not a validated automated psychoacoustic estimator.
- Loudness matching: frequency can be taken automatically from a saved pitch match or entered manually. The clinician enters calibrated threshold and matched level values to calculate dB SL.
- Residual inhibition: NBN demonstration and patient-reported pre/post ratings and recovery time.
- Sound management demonstrations: NBN, broadband white/pink/brown noise, notched noise, original fractal-inspired sequences, amplitude-modulated tones, frequency-modulated tones, modulated noise and ambient sound.
- **Advanced stage 1 – Hughson–Westlake workflow:** clinician-operated 10 dB down / 5 dB up response tracker with repeat ascending-response logging. Stimuli must be presented using an independently calibrated audiometer; the web app does not generate calibrated test levels.
- **Advanced stage 2 – Calibration profile:** records transducer, audiometer, coupler/ear simulator, calibration date, certificate and verification status. This is documentation only; it does not calibrate equipment or apply correction factors.
- **Advanced stage 3 – Adaptive 2AFC bracketing:** narrows a frequency interval from the patient's pairwise “closer to tinnitus” choices. It is an adaptive bracketing aid, not a validated psychometric staircase or objective tinnitus measure.
- **Advanced stage 4 – Loudness and masking record:** calculates dB SL only after the clinician confirms calibrated input values, and records minimum masking level separately.
- **Advanced stage 5 – Audiogram export:** exports saved ear/frequency/threshold values to CSV.
- **Advanced stage 6 – THI / TFI outcomes:** records manually scored totals and administration context. Questionnaire items are not reproduced; use authorised validated versions and official scoring instructions.
- Session summary and plain-text report export.

## Widex Zen and fractal-inspired sounds
The fractal-inspired generator in this project is an original educational demonstration. It is not Widex Zen, does not use Widex's proprietary fractal algorithm, and should not be represented as equivalent to a fitted Widex hearing-aid program. Widex describes Zen as a family of smooth, non-repeating fractal tone styles alongside nature, noise and combination sound categories. See [Widex Pro – Zen](https://www.widexpro.com/en/tinnitus/zen/).

## Calibration and clinical limitations
This is a prototype, not a calibrated audiometer, validated medical device, diagnostic tool or treatment prescription. Browser output depends on the phone/computer audio path, operating-system volume processing, DAC, amplifier, transducer model, ear coupling, fit and individual ear acoustics. Web Audio API does not expose a reliable measurement of sound pressure level at the eardrum.

**Software cannot automatically calibrate arbitrary earphones by itself.** A defensible calibration requires a known acoustic reference and measurement chain: the exact transducer, an appropriate ear simulator/acoustic coupler (or specified measurement fixture), calibrated measurement microphone/sound-level measurement system, traceable reference calibration and frequency-specific reference data. The complete playback chain must be verified for each supported transducer and output path. Consumer headphone frequency-response compensation or a phone microphone reading is not a substitute for audiometric calibration. For clinical dB HL, use an audiometer calibrated to the applicable standards and reference-equivalent threshold sound pressure levels with the specified transducer/coupler. Extended high-frequency audiometry requires suitable transducers and calibration at those frequencies.

The app intentionally does not claim that its browser-generated tones are dB HL, dB SL, masking level or a safe therapeutic dose. The dB SL arithmetic is valid only when the clinician enters appropriate calibrated threshold and matched-level values obtained using calibrated equipment. The browser-generated sounds are low-level demonstrations only. Stop presentation for discomfort, sound sensitivity, dizziness or worsening symptoms. Clinical assessment and treatment decisions remain with a qualified professional.

## Deploy with GitHub Pages
1. Open repository **Settings → Pages**.
2. Choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. Open the URL shown in the Pages settings.

No build step is required; `index.html` is the entry point.

## Privacy
No backend or server storage is included. Data stays in the current page session and is lost on refresh/close. Reports are downloaded locally. Avoid unnecessary identifiable patient data.
