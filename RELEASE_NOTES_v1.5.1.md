# McMito Live 1.5.1 — 14 December 2026

McMito Live 1.5.1 builds in MCMITO 1.5.1, whose version number it matches. It is a maintenance release with one fix, in the *Analyse* tab: more Artinis OxySoft exports now open. Acquisition, protocol control, cuff automation and force capture are unchanged from 1.5.0.

**Download:** `McMitoLive_Setup_1.5.1.exe` from the *Assets* list below (the `manifest.txt` file is used by the in-app updater; you do not need it).
**Already on 1.4.1 or later?** Use *Help → Check for updates…*. Your licence, settings, protocols and recordings are kept.

---

## Fix in the Analyse tab (MCMITO 1.5.1)

- **OxySoft exports without a legend now import.** Some OxySoft exports give the channel names as a column-header row above the data instead of in a separate `Legend:` block, and MCMITO 1.5.0 stopped these with "file structure not recognised". The importer now reads the channel names from the header row, and the channel-mapping dialog says when it has done so; please check that the selected channels are the ones you want. Only files that identify themselves as OxySoft exports and include a `(Sample number)` column take this path.
- **Clearer message when a file cannot be read.** The message now says what was looked for. If an OxySoft export still does not open, please email it to cmcman@essex.ac.uk.

## Compatibility

- Algorithm version 2 (unchanged). Results are identical to 1.5.0. OxySoft files with a legend, McMito Live recordings and Train.Red exports import exactly as before.
- Recordings and sessions from earlier versions open unchanged.
- Windows 10 / 11. Updating keeps your licence, settings, protocols and recordings.

## Participant safety

McMito Live is a research aid, not a safety system. Cuff pressure is set on the inflator, not by the software, and faults can stop, delay or repeat a command. A trained operator must be present throughout every occlusion and able to release the cuff manually. See section 5A of the licence agreement.

## Citation

Please cite MCMITO and the method: McManus, C. (2026). *MCMITO: Near-infrared spectroscopy analysis of skeletal-muscle mitochondrial oxidative capacity* (Version 1.5.1) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.21976705 · Ryan TE et al. *J Appl Physiol* 2012;113(2):175–183 · and, for Method 4, Beever AT et al. *J Appl Physiol* 2020;129(3):558–568. To cite McMito Live itself: McManus, C. (2026). *McMito Live: real-time muscle NIRS acquisition, protocol control and cuff automation for the repeated-occlusion test of mitochondrial oxidative capacity* (Version 1.5.1) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.23762699 (the DOIs here cover every version).

McMito Live is for research and educational use only and is not a medical device.
