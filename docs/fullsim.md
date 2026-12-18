# Full Simulation

Full simulation runs three separate grid transformations in sequence: event generation, Geant4 simulation via ddsim, and reconstruction. Each step produces a file that the next step reads. iLCDirac chains them together automatically — when a Gen file is registered on the grid, the Sim transformation picks it up, and when a Sim file lands, Rec starts.

This page covers CLD full simulation with Pythia8 as the generator. IDEA full simulation follows the same structure with different detector model and steering files.

---

## The chain

```
Gen transformation
  Pythia8 → HepMC file on EOS
       ↓
Sim transformation  (waits for Gen output)
  ddsim + CLD geometry → SIM.edm4hep.root
       ↓
Rec transformation  (waits for Sim output)
  CLDReconstruction.py → REC.edm4hep.root
```

Each step creates one transformation in iLCDirac. For one process at one energy, you get three transformation IDs. For three processes, nine IDs. The script creates all of them in a single `dirac-fcc-make-productions` call.

---

## Config file

```ini title="fullsim.conf"
[gaudiapp_gen]
Version = key4hep_260408

[ddsim]
Version = key4hep_260408
SteeringFile = cld_steer.py

[gaudiapp_rec]
Version = key4hep_260408
SteeringFile = CLDReconstruction.py

[Production Parameters]
machine = ee
prodGroup = mccontacts_training
softwareVersion = key4hep_260408
generatorApplication = gaudiapp_gen
simulationApplication = ddsim
reconstructionApplication = gaudiapp_rec
generatorSteeringFile = p8_ee_ZH_ecm240.cmd
configVersion = cld-r2025-11-07
configPackage = fccConfig
eventsPerJobs = 100
numberOfTasks = 1
campaign = summer2026
energies = 240
processes = ZH
detectorModel = CLD_o2_v07
additionalName = training_<username>_attempt1
outputSE = CERN-DST-EOS
ProdTypes = Gen, Sim, Rec
move = False
```

---

## Application sections

Full simulation uses three separate sections, one per step. The section names are fixed — the script recognises exactly these strings.

### `[gaudiapp_gen]` — generator

Runs Pythia8 (or WHIZARD) on the worker node using the Key4HEP Gaudi framework. The output is a HepMC file.

```ini
[gaudiapp_gen]
Version = key4hep_260408
```

The generator card comes from `generatorSteeringFile` in `[Production Parameters]`, not from this section.

### `[ddsim]` — Geant4 simulation

Runs `ddsim` with the CLD detector geometry. The output is an EDM4hep ROOT file containing simulated hits.

```ini
[ddsim]
Version = key4hep_260408
SteeringFile = cld_steer.py
```

`cld_steer.py` is from the [CLDConfig repository](https://github.com/key4hep/CLDConfig). It sets the detector geometry (`CLD_o2_v07.xml` from K4GEO), physics list (`FTFP_BERT`), crossing angle (15 mrad), and tracker/calorimeter action classes. You don't need a local copy — the grid picks it up from the `fccConfig` package.

### `[gaudiapp_rec]` — reconstruction

Runs `CLDReconstruction.py`, which performs particle flow, tracking, and high-level reconstruction. The output is a fully reconstructed EDM4hep file.

```ini
[gaudiapp_rec]
Version = key4hep_260408
SteeringFile = CLDReconstruction.py
```

`CLDReconstruction.py` is also from [CLDConfig](https://github.com/key4hep/CLDConfig/blob/main/CLDConfig/CLDReconstruction.py). It runs the Gaudi reconstruction sequence: tracking, calorimeter clustering, Pandora particle flow, jet finding, and optional MLPF. The output file is named `output_REC.edm4hep.root`.

---

## Production Parameters

Most parameters are identical to fast simulation. The fields that differ:

| Parameter | Fast Sim | Full Sim | Notes |
|---|---|---|---|
| `generatorApplication` | `delphesapp` | `gaudiapp_gen` | Must match a section header |
| `simulationApplication` | *(not set)* | `ddsim` | Defaults to `ddsim` if omitted, but explicit is clearer |
| `reconstructionApplication` | *(not set)* | `gaudiapp_rec` | Defaults to `gaudiapp` if omitted |
| `configVersion` | `key4hep-devel-6` | `cld-r2025-11-07` | Different config package for CLD |
| `detectorModel` | `IDEA` | `CLD_o2_v07` | Must be registered in the DIRAC CS |
| `ProdTypes` | `Gen` | `Gen, Sim, Rec` | Creates three transformations |

### `configVersion` for CLD

The `configVersion` is the version suffix of the fccConfig tarball on EOS. The available tarballs are at:

```
/eos/experiment/fcc/prod/fcc/prod/software/fccconfig/fccconfig/
```

For CLD full simulation, the tarball is `fccconfigcld-r2025-11-07.tgz`, so `configVersion = cld-r2025-11-07`.

The naming rule: strip the `fccconfig` prefix from the filename and drop the `.tgz` extension.

| Tarball filename | configVersion |
|---|---|
| `fccconfigkey4hep-devel-6.tgz` | `key4hep-devel-6` |
| `fccconfigcld-r2025-11-07.tgz` | `cld-r2025-11-07` |

---

## Valid detector models

The `detectorModel` in `[Production Parameters]` is passed directly to `ddsim.setDetectorModel()`. The value must be registered in the iLCDirac Configuration System under `/Operations/Defaults/DDSimDetectorModels/<softwareVersion>`.

You can query the full list yourself:

```bash
python3 -c "
from DIRAC.Core.Base.Script import Script
Script.initialize()
from DIRAC import gConfig
result = gConfig.getOptionsDict('/Operations/Defaults/DDSimDetectorModels/key4hep_260408')
for name, path in sorted(result['Value'].items()):
    if 'CLD' in name:
        print(name, '->', path)
"
```

**CLD models registered for `key4hep_260408`:**

| Model | Geometry file |
|---|---|
| `CLD_o2_v05` | `FCCee/CLD/compact/CLD_o2_v05/CLD_o2_v05.xml` |
| `CLD_o2_v06` | `FCCee/CLD/compact/CLD_o2_v06/CLD_o2_v06.xml` |
| `CLD_o2_v07` | `FCCee/CLD/compact/CLD_o2_v07/CLD_o2_v07.xml` |
| `CLD_o2_v08` | `FCCee/CLD/compact/CLD_o2_v08/CLD_o2_v08.xml` |
| `CLD_o3_v01` | `FCCee/CLD/compact/CLD_o3_v01/CLD_o3_v01.xml` |
| `CLD_o4_v05` | `FCCee/CLD/compact/CLD_o4_v05/CLD_o4_v05.xml` |

Use `CLD_o2_v07` for the summer2026 campaign — it's what `cld_steer.py` defaults to, and it matches the existing production samples on EOS.

!!! warning "EOS directory names vs detector model names"
    The directory `/eos/.../summer2026/240gev/ZH/CLD_o2_v09/` on EOS exists from earlier productions that used a different mechanism. `CLD_o2_v09` is **not** in the DIRAC registry for `key4hep_260408`. Setting `detectorModel = CLD_o2_v09` will fail at job creation. Use `CLD_o2_v07`.

---

## Output path

Output lands at:

```
/eos/experiment/fcc/prod/fcc/ee/<campaign>/<energy>gev/<process>/<detectorModel>/<step>/
```

For the example config:

```
Gen:  /eos/experiment/fcc/prod/fcc/ee/summer2026/240gev/ZH/hepmc/
Sim:  /eos/experiment/fcc/prod/fcc/ee/summer2026/240gev/ZH/CLD_o2_v07/sim/
Rec:  /eos/experiment/fcc/prod/fcc/ee/summer2026/240gev/ZH/CLD_o2_v07/rec/
```

Each transformation gets a numeric ID. Files sit at `<transformationID>/000/<filename>`.

---

## Submitting

```bash
# Dry run — check all three transformations
dirac-fcc-make-productions -f fullsim.conf

# Live submission
dirac-fcc-make-productions -f fullsim.conf -x
```

A clean dry run prints three creation blocks, one per step:

```
Creating generation production: ZH_240_ee_gen_training_<username>_attempt1
...
Creating simulation production: ZH_240_sim_CLD_o2_v07_training_<username>_attempt1
...
Creating reconstruction production: ZH_240_rec_CLD_o2_v07_training_<username>_attempt1
...
```

No traceback = safe to add `-x`.

---

## Steering files

Both `cld_steer.py` and `CLDReconstruction.py` are part of [CLDConfig](https://github.com/key4hep/CLDConfig). The fccConfig tarball (`fccconfigcld-r2025-11-07.tgz`) contains the versions known to work with `key4hep_260408`. Do not point to a local copy of the steering file — the tarball mechanism is what ships the steering to the grid workers.

If you need to customise the simulation (different physics list, range cuts, extra particles), modify `cld_steer.py` locally, package it, upload to the grid as an LFN, and reference it from the `[ddsim]` section. This is documented in the [iLCDirac application reference](https://ilcdirac.cern.ch).

---

## Running just Sim or just Rec

If generator-level HepMC files already exist on the grid (registered in DIRAC), you can skip Gen and start from Sim. Set `ProdTypes = Sim, Rec` and add the ProdID of the existing Gen transformation:

```ini
[Production Parameters]
...
ProdTypes = Sim, Rec
prodids = 12345
```

`prodids` tells iLCDirac which existing transformation to read input from.

Similarly, `ProdTypes = Rec` with `prodids = 67890` to run reconstruction on existing sim files.
