# Fast Simulation

Fast simulation combines event generation and detector simulation into a single job using `DelphesPythia8_EDM4HEP`. It runs Pythia8 internally to generate events, then passes them through Delphes with the IDEA detector card, and writes output in EDM4hep format. The whole chain runs in one transformation.

This is what the summer2026 campaign uses for IDEA detector samples.

---

## When to use fast sim

Fast simulation is the right choice when:

- You need large statistics quickly (Delphes is ~100x faster than Geant4)
- The analysis doesn't require detailed hit-level information
- You're using the IDEA detector model

For CLD detector studies or anything that needs tracker hit resolution, secondary vertices, or detailed calorimeter information, use [Full Simulation](fullsim.md) instead.

---

## Config file

This is a complete, working config for a Pythia8 + Delphes production at 240 GeV:

```ini title="fastsim.conf"
[delphesapp]
ExecutableName = DelphesPythia8_EDM4HEP
DetectorCard = card_IDEA.tcl
OutputCard = edm4hep_IDEA.tcl
Version = key4hep_260408

[Production Parameters]
machine = ee
prodGroup = mccontacts_training
softwareVersion = key4hep_260408
generatorApplication = delphesapp
generatorSteeringFile = p8_ee_ZH_ecm240.cmd
configVersion = key4hep-devel-6
configPackage = fccConfig
eventsPerJobs = 100
numberOfTasks = 1
campaign = summer2026
energies = 240
processes = ZH
detectorModel = IDEA
additionalName = training_<username>_attempt1
outputSE = CERN-DST-EOS
ProdTypes = Gen
move = False
```

Replace `<username>` with your CERN username before running.

---

## Application section: `[delphesapp]`

The `[delphesapp]` section configures the Delphes application directly.

| Key | Value | Explanation |
|---|---|---|
| `ExecutableName` | `DelphesPythia8_EDM4HEP` | Runs Pythia8 internally, feeds output to Delphes, writes EDM4hep. Use `DelphesSTDHEP_EDM4HEP` if your input is a stdhep file from WHIZARD |
| `DetectorCard` | `card_IDEA.tcl` | The IDEA detector response card from [FCC-config](https://github.com/HEP-FCC/FCC-config/blob/main/FCCee/Delphes/card_IDEA.tcl). Defines tracking, calorimetry, muon system |
| `OutputCard` | `edm4hep_IDEA.tcl` | Controls what collections are written to the output ROOT file — reconstructed particles, jets, generator particles |
| `Version` | `key4hep_260408` | The Key4HEP software stack to use on the worker node |

---

## Production Parameters

| Parameter | Example | Explanation |
|---|---|---|
| `machine` | `ee` | Collider type. Always `ee` for FCC-ee |
| `prodGroup` | `mccontacts_training` | Groups related transformations in the monitoring portal |
| `softwareVersion` | `key4hep_260408` | Must match the `Version` in your application section |
| `generatorApplication` | `delphesapp` | Points to the application section to use for generation. Must match a section header exactly |
| `generatorSteeringFile` | `p8_ee_ZH_ecm240.cmd` | Pythia8 card from FCC-config. The script reads it from the EOS FCC-config mirror |
| `configVersion` | `key4hep-devel-6` | Version of the fccConfig tarball, which packages detector cards and steering files for the grid |
| `configPackage` | `fccConfig` | Package name. Always `fccConfig` for FCC-ee productions |
| `eventsPerJobs` | `100` | Events per grid job. For real campaigns use 1000–5000. For testing use 100 |
| `numberOfTasks` | `1` | Number of jobs to create for Gen transformations |
| `campaign` | `summer2026` | Campaign label. Appears in the EOS output path |
| `energies` | `240` | Centre-of-mass energy in GeV. Appears in the EOS output path |
| `processes` | `ZH` | Process label. Appears in the EOS output path |
| `detectorModel` | `IDEA` | Detector label. Appears in the EOS output path |
| `additionalName` | `training_sbakare_attempt1` | Appended to the transformation name to make it unique. Change this if you get a "transformation already exists" error |
| `outputSE` | `CERN-DST-EOS` | Storage element where output files land |
| `ProdTypes` | `Gen` | For fast sim, this is always `Gen` — one transformation does everything |
| `move` | `False` | Whether to create file-movement transformations to `finalOutputSE`. Leave `False` for training |

---

## Output path

The output lands at:

```
/eos/experiment/fcc/prod/fcc/ee/<campaign>/<energy>gev/<process>/<detectorModel>/delphes/
```

For the example config above:

```
/eos/experiment/fcc/prod/fcc/ee/summer2026/240gev/ZH/IDEA/delphes/
```

Each transformation gets a numeric ID (e.g., `00017155`). Files go in `<transformationID>/000/`.

---

## Generator cards

The `generatorSteeringFile` is read from the EOS FCC-config mirror at:

```
/eos/experiment/fcc/ee/generation/FCC-config/
```

The script pulls the card matching the `configVersion` you specified. For summer2026, Pythia8 cards are on the `main` branch of [FCC-config](https://github.com/HEP-FCC/FCC-config/tree/main/FCCee/Generator/Pythia8).

Common cards:

| Card | Process | √s |
|---|---|---|
| `p8_ee_ZH_ecm240.cmd` | `e+e- → ZH` inclusive | 240 GeV |
| `p8_ee_WW_ecm240.cmd` | `e+e- → WW` inclusive | 240 GeV |
| `p8_ee_ZZ_ecm240.cmd` | `e+e- → ZZ` inclusive | 240 GeV |
| `p8_ee_Zmumu_ecm91.cmd` | `e+e- → Z → μμ` | 91 GeV |
| `p8_ee_Zbb_ecm91.cmd` | `e+e- → Z → bb̄` | 91 GeV |
| `p8_ee_tt_ecm365.cmd` | `e+e- → tt̄` | 365 GeV |

For WHIZARD-generated samples, the card is a `.sin` file and the `ExecutableName` changes to `DelphesSTDHEP_EDM4HEP` (reading a stdhep input) or the WHIZARD Delphes interface.

---

## Submitting

```bash
# Dry run — check what would be created
dirac-fcc-make-productions -f fastsim.conf

# Live submission
dirac-fcc-make-productions -f fastsim.conf -x
```

A successful dry run prints something like:

```
Creating task with meta {'ProdID': '1', 'EvtType': 'ZH', 'Energy': '240', 'Machine': 'ee'}
********************************************************************************
Creating generation production: ZH_240_ee_gen_training_sbakare_attempt1
Reading pythia card from /eos/experiment/fcc/ee/generation/FCC-config/.../p8_ee_ZH_ecm240.cmd
Will store the files under /fcc/ee/summer2026/240gev/ZH/hepmc
...
```

No traceback means the config is valid. Add `-x` to actually submit.
