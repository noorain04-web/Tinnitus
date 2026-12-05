# Tinnitus Assessment Workspace

A mobile-first, single-page browser interface for supervised tinnitus assessment workflows.

## Included modules
- Pitch matching with adjustable pure-tone frequency (125 Hz–12 kHz), playback controls and saved clinician result.
- Loudness matching with a relative browser output control. The dB SL field is calculated only from clinician-entered threshold and matched-level values; these values must be obtained using calibrated audiometric equipment.
- Residual inhibition workflow with a narrow-band noise (NBN) demonstration, pre/post patient-reported ratings, perceived effect and recovery-time documentation.
- Sound-option previews: NBN, broadband noise (white/pink/brown), notched noise and ambient noise.
- Local session summary and plain-text report export.

## Deploy with GitHub Pages
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. Open the published URL shown on the Pages settings screen.

The app is static HTML/CSS/JavaScript and requires no build step. `index.html` is the entry point.

## Important clinical limitations
This is a prototype interface, not a calibrated audiometer, validated medical device, diagnostic tool or treatment prescription. Browser audio output varies by phone, operating system, transducer, fit and volume controls. The app cannot establish dB HL, hearing thresholds, masking level or dB SL. Any dB SL calculation is only arithmetic on values entered by the clinician and does not validate their calibration.

Use verified/calibrated audiological equipment and an appropriate clinical protocol for diagnostic measurements. Sound previews are low-level demonstrations only. They should not be used to deliver a therapeutic dose. Notched-noise approaches are protocol-dependent and should not be represented as established treatment for every patient. Stop sound presentation if discomfort, sound sensitivity, dizziness or worsening symptoms occur. Clinical assessment and treatment decisions remain with a qualified professional.

## Privacy
No backend or server storage is included. Session data stays in the current browser page memory and is lost when the page is refreshed or closed. Exported reports are downloaded locally by the user. Avoid entering unnecessary identifiable patient information.

## Technology
Vanilla HTML, CSS and JavaScript; Web Audio API; responsive layout for smartphone and desktop.
