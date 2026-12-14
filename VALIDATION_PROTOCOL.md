# Tinnitus audio engine validation protocol

## Scope and release status
This protocol is for verification of the browser-generated digital signal path and the complete acoustic playback chain. The application is a research/clinical workflow prototype. A completed software checklist is not proof of calibration, clinical validity, safety, or regulatory conformity.

## A. Freeze and identify the test configuration
Record:
- Application commit, build date and browser version.
- Operating system, audio device/DAC, driver, output mode and system enhancements.
- Exact transducer model, serial number, cable/adaptor and fit/coupling method.
- Coupler/ear simulator, measurement microphone, analyser and current traceable calibration certificates.
- Ambient test conditions and all disabled/enabled system processing (spatial audio, EQ, loudness normalisation, AGC, noise cancellation).

Do not mix results across different transducers, ears, devices, browser versions or output paths.

## B. Digital loopback tests
Capture the digital output at a documented loopback point. For each signal and parameter setting, verify:
1. Pure-tone frequency and drift at low, mid and high test frequencies.
2. White/pink/brown/violet noise power spectral density and slope over the declared passband.
3. NBN lower/upper edges, centre frequency, -3 dB bandwidth, passband ripple and stopband rejection.
4. Notched-noise centre, notch width, notch depth and transition slopes.
5. AM/FM carrier, modulation rate, modulation depth/deviation and sideband structure.
6. Duration, rise/fall times, pulse ON/OFF periods, duty cycle and repeatability.
7. Peak/RMS level, crest factor, clipping and unintended DC/transients.
8. Channel routing and inter-channel leakage at the digital output.

Use a defined analysis window, FFT size, averaging method and acceptance tolerance. Save raw captures and analysis output; do not infer results from the on-screen spectrum display alone.

## C. Acoustic bench tests
Using the exact transducer on the appropriate coupler/ear simulator and a calibrated measurement chain, measure:
- Frequency response and output level by frequency and channel.
- Level linearity across the intended operating range.
- Maximum output and safe limiting behaviour.
- THD/THD+N, noise floor, hum and clipping.
- Left/right channel balance, separation and cross-talk.
- Actual rise/fall, duration and pulse shape at the acoustic output.
- Repeatability after reconnect/restart and after OS/browser volume changes.

Apply only the appropriate transducer- and coupler-specific reference data. A single measured reference point is not a frequency-response calibration. Do not derive dB HL from a generic consumer headphone profile. Do not use a phone microphone as the calibration microphone.

## D. Clinical workflow verification
- Confirm the clinician enters thresholds and matched levels obtained with calibrated equipment.
- Verify dB SL arithmetic independently against test cases.
- Check ear labels, frequency labels, patient/session association and report exports.
- Validate all questionnaire language versions, licensing/permission, item wording and scoring against authorised sources.
- Conduct usability and test–retest studies before claiming diagnostic reliability.

## E. Acceptance and release
A qualified audiologist/clinical engineer should define tolerances before testing, review raw data, sign the report and document deviations. Do not label the application clinically calibrated or equivalent to an audiometer until the relevant complete system has passed the applicable standards and verification. Keep browser-only digital demonstrations clearly separated from calibrated clinical measurements.

## Suggested test record columns
Date/time | app commit | browser/OS | DAC/output path | transducer/serial | coupler | microphone/analyser | signal/parameters | target | measured | error | uncertainty | pass/fail | reviewer | raw-data file.
