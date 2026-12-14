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


## Audio generation improvements (feature branch)
The feature branch `feature/spectral-audio-stereo-calibration` adds Web Audio channel routing (left, right or both), configurable duration and rise/fall envelope settings, and optional pulse timing. Narrow-band noise now uses explicit high-pass and low-pass band edges derived from the selected centre frequency and octave bandwidth. Notched noise uses a parallel direct-minus-band-limited path to create a configurable spectral rejection region.

These are digital signal-generation improvements, not evidence of acoustic or clinical accuracy. Filter responses depend on browser implementation, sample rate and the transducer/playback chain. Validate the generated waveform and spectrum using captured digital loopback and a calibrated acoustic measurement chain. The browser's relative output scale is not SPL, dB HL or dB SL.

The advanced tools also include an acoustic validation record for the exact transducer, output device, coupler/ear simulator, measurement microphone, calibration traceability, channel checks, frequency coverage, response dataset and measured results. This form stores evidence supplied by the operator; it does not conduct measurements, calculate correction factors or calibrate equipment.

For clinical transducer-specific calibration, measure each exact channel/transducer configuration using the appropriate coupler or ear simulator, a calibrated measurement microphone/analyzer and applicable reference-equivalent threshold data. Record frequency response, level linearity, distortion, noise floor, channel balance/separation and uncertainty. Verify timing (duration, rise/fall, pulse periods) on the actual output path. Do not infer these properties from browser settings alone.


## Expanded five-stage development (feature branch)
The feature branch adds an advanced sound studio with four independently enabled layers, per-layer signal type/frequency/bandwidth/gain/pan controls, five-band digital equalisation, left/right/stereo routing, configurable duration and rise/fall timing, pulse settings and a live digital spectrum display. Signal options include white, pink, brown and violet noise, pure tones, band-limited/NBN and cascaded notched-noise demonstrations. Filter shapes and colour-noise slopes are implementation approximations and must be measured; the spectrum display is a digital analyser, not a coupler microphone measurement.

The assessment workflow is extended with an exploratory patient-rated frequency-region similarity profile for noise-like tinnitus. It is not an objective tinnitus measurement or validated diagnostic test. Use authorised, validated outcome questionnaires and preserve their validated language/version and scoring instructions.

The sound-management studio supports multi-layer soundscapes and a five-band EQ. Layer summation, device processing and transducer response can change the acoustic output. Digital master/track gains are not dB SPL, dB HL or dB SL.

A measured output reference-point form stores operator-entered data for one frequency and one exact playback chain. It does not create a full frequency-response correction, apply RETSPLs or establish dB HL. The bench-validation checklist records external test evidence for frequency, spectrum, output level, timing, channel performance, distortion/noise, repeatability and safety. Marking a checklist item does not independently verify it.

See `VALIDATION_PROTOCOL.md` for the recommended digital and acoustic bench-testing procedure. Stage 5 requires external instruments and a qualified reviewer; it cannot be completed by browser software alone.
