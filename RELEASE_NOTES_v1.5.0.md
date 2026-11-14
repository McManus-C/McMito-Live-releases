# McMito Live 1.5.0 — 14 November 2026

McMito Live 1.5.0 builds in MCMITO 1.5.0, whose version number it matches. Recordings now carry their occlusion timing, so the *Analyse* tab and the standalone MCMITO analyse each occlusion over its real length. Acquisition, protocol control, cuff automation and force capture are unchanged from 1.4.3.

**Download:** `McMitoLive_Setup_1.5.0.exe` from the *Assets* list below (the `manifest.txt` file is used by the in-app updater; you do not need it).
**Already on 1.4.1 or later?** Use *Help → Check for updates…*. Your licence, settings, protocols and recordings are kept.

---

## Recordings

- **Occlusion timing is saved with each recording.** A protocol that releases occlusions at a desaturation target is saved for *Manual* timing; MCMITO then places each occlusion's end at the cuff release McMito Live recorded. A protocol whose fixed occlusions have different lengths (for example set A at 5 s and set B at 6 s) is saved with its schedule, for *Varying* timing. A protocol with one occlusion length is saved for *Constant* timing, as before.
- Recordings made with 1.4.3 or earlier get the same treatment when they are opened in 1.5.0, from the cuff releases and the protocol stored in them.

## Changes in the Analyse tab (MCMITO 1.5.0)

- **Occlusion timing: Constant, Varying or Manual** (Data Cleaning sidebar). Set durations for ranges of occlusions before auto-detect, or mark where each occlusion ends on the trace, with *Pre-fill missing ends* and a snap to the cuff release. Occlusion spans are shaded on the traces.
- **Slope span.** With varying occlusions, fit each occlusion over its full duration or over a fixed length from onset; shorter occlusions are then excluded, with the reason shown.
- **Reversible crop.** Widen a crop again or *Restore full recording*, also after reopening a saved session.
- **Dark mode:** text in drop-down lists and other inputs is readable again.

## Results that change

Before 1.5.0, a recording with target-released occlusions, or with occlusions of different planned lengths, was analysed with one median duration for every occlusion. Such recordings now open with their recorded timing, so their slopes and *k* differ from an analysis made with 1.4.3 or earlier. **If you have reported results from such recordings, please re-run them.** Recordings with one fixed occlusion length give the same results as before (algorithm version 2).

## Compatibility

- Recordings and sessions from 1.4.3 and earlier open in 1.5.0.
- A recording made with 1.5.0 still opens in MCMITO 1.4.3, which uses a single occlusion duration.

## Participant safety

McMito Live is a research aid, not a safety system. Cuff pressure is set on the inflator, not by the software, and faults can stop, delay or repeat a command. A trained operator must be present throughout every occlusion and able to release the cuff manually. See section 5A of the licence agreement.

## Citation

Please cite MCMITO and the method: McManus, C. (2026). *MCMITO: Near-infrared spectroscopy analysis of skeletal-muscle mitochondrial oxidative capacity* (Version 1.5.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.21976705 · Ryan TE et al. *J Appl Physiol* 2012;113(2):175–183 · and, for Method 4, Beever AT et al. *J Appl Physiol* 2020;129(3):558–568. To cite McMito Live itself: McManus, C. (2026). *McMito Live: real-time muscle NIRS acquisition, protocol control and cuff automation for the repeated-occlusion test of mitochondrial oxidative capacity* (Version 1.5.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.23762699 (the DOIs here cover every version).

McMito Live is for research and educational use only and is not a medical device.
