# Config Parameter Reference

Complete reference for all parameters accepted by `dirac-fcc-make-productions`. Parameters live in two places: application sections (like `[delphesapp]` or `[ddsim]`) and `[Production Parameters]`.

---

## Application sections

### Valid section names

The script only recognises these section headers. Any other name causes a `KeyError` at startup.

| Section | Used for | Corresponding parameter |
|---|---|---|
| `[delphesapp]` | Delphes fast simulation | `generatorApplication = delphesapp` |
| `[gaudiapp]` | Generic Gaudi/Key4HEP application | any application parameter |
| `[gaudiapp_gen]` | Gaudi used as generator | `generatorApplication = gaudiapp_gen` |
| `[gaudiapp_sim]` | Gaudi used as simulator | `simulationApplication = gaudiapp_sim` |
| `[gaudiapp_rec]` | Gaudi used as reconstructor | `reconstructionApplication = gaudiapp_rec` |
| `[ddsim]` | DD4hep/Geant4 simulation | `simulationApplication = ddsim` |
| `[KKMC]` | KKMC generator (μ+μ-, τ+τ-) | `generatorApplication = KKMC` |
| `[whizard2]` | WHIZARD generator | `generatorApplication = whizard2` |

### Keys inside `[delphesapp]`

| Key | Example | Required | Notes |
|---|---|---|---|
| `ExecutableName` | `DelphesPythia8_EDM4HEP` | Yes | Use `DelphesPythia8_EDM4HEP` for Pythia8 input, `DelphesSTDHEP_EDM4HEP` for stdhep input |
| `DetectorCard` | `card_IDEA.tcl` | Yes | Delphes detector card from FCC-config |
| `OutputCard` | `edm4hep_IDEA.tcl` | Yes | EDM4hep output configuration |
| `Version` | `key4hep_260408` | Yes | Key4HEP stack version |

### Keys inside `[ddsim]`

| Key | Example | Required | Notes |
|---|---|---|---|
| `Version` | `key4hep_260408` | Yes | Key4HEP stack version |
| `SteeringFile` | `cld_steer.py` | Yes | ddsim steering from CLDConfig, shipped via fccConfig tarball |

### Keys inside `[gaudiapp_gen]`

| Key | Example | Required | Notes |
|---|---|---|---|
| `Version` | `key4hep_260408` | Yes | Key4HEP stack version |

### Keys inside `[gaudiapp_rec]`

| Key | Example | Required | Notes |
|---|---|---|---|
| `Version` | `key4hep_260408` | Yes | Key4HEP stack version |
| `SteeringFile` | `CLDReconstruction.py` | Yes | Reconstruction steering from CLDConfig |

---

## `[Production Parameters]`

### Core identification

| Parameter | Example | Notes |
|---|---|---|
| `machine` | `ee` | Collider type. Always `ee` for FCC-ee |
| `campaign` | `summer2026` | Campaign label. Goes into the EOS output path |
| `energies` | `240` | Centre-of-mass energy in GeV. Comma-separated for multiple: `240, 365` |
| `processes` | `ZH` | Process name. Used in the EOS path and transformation name. Comma-separated for multiple |
| `detectorModel` | `CLD_o2_v07` | Detector model label. For fast sim: any label (EOS path only). For full sim: must be registered in DIRAC CS |
| `prodGroup` | `mccontacts_training` | Groups transformations in the monitoring portal |
| `additionalName` | `training_sbakare_attempt1` | Appended to the transformation name. Must be unique — change it if you get a "transformation already exists" error |

### Software

| Parameter | Example | Notes |
|---|---|---|
| `softwareVersion` | `key4hep_260408` | Key4HEP version. Must match `Version` in all application sections |
| `configVersion` | `key4hep-devel-6` | Version of the fccConfig tarball. For CLD full sim: `cld-r2025-11-07` |
| `configPackage` | `fccConfig` | Package name. Always `fccConfig` for FCC-ee |

### Application routing

| Parameter | Default | Notes |
|---|---|---|
| `generatorApplication` | `KKMC` | Which application section handles Gen. Set to `delphesapp`, `gaudiapp_gen`, or `whizard2` |
| `simulationApplication` | `ddsim` | Which application section handles Sim. Usually `ddsim` |
| `reconstructionApplication` | `gaudiapp` | Which application section handles Rec. Use `gaudiapp_rec` for step-specific options |

### Generator steering

| Parameter | Example | Notes |
|---|---|---|
| `generatorSteeringFile` | `p8_ee_ZH_ecm240.cmd` | Card filename inside FCC-config. For WHIZARD: `.sin` file. For Pythia8: `.cmd` file |
| `secondaryGeneratorSteeringFile` | `Bd2PhiKs.dec` | Optional secondary card, e.g. an EvtGen decay file used alongside a Pythia8 card |

### Job sizing

| Parameter | Example | Notes |
|---|---|---|
| `eventsPerJobs` | `100` | Events per grid job. Use 100 for testing, 1000–5000 for production |
| `numberOfTasks` | `1` | Number of Gen jobs to create. Each Sim and Rec job is created automatically for each Gen output file |

### Transformation control

| Parameter | Options | Notes |
|---|---|---|
| `ProdTypes` | `Gen`, `Sim`, `Rec`, `Split`, `RecOver` | Comma-separated list of transformation types to create. `Gen` only for fast sim. `Gen, Sim, Rec` for full sim |
| `move` | `True` / `False` | Whether to create file-movement transformations to `finalOutputSE`. Leave `False` for training or small tests |
| `MoveStatus` | `Active` / `Stopped` | Status of movement transformations if `move = True` |
| `MoveGroupSize` | `10` | Number of files per replication request |

### Storage

| Parameter | Example | Notes |
|---|---|---|
| `outputSE` | `CERN-DST-EOS` | Storage element for job output. `CERN-DST-EOS` is the standard for FCC-ee |
| `finalOutputSE` | `CERN-SRM` | Destination for moved files when `move = True` |

### Advanced

| Parameter | Example | Notes |
|---|---|---|
| `prodids` | `12345` | Transformation IDs to use as input for the first step. Use when skipping Gen and starting from existing files |
| `cliReco` | `--outputMode edm4hep` | Extra command-line options passed to the reconstruction application |
| `overlayEvents` | `380GeV` | Overlay background events for `RecOver` transformations. Defaults to gghad events at the process energy |
| `productionLogLevel` | `VERBOSE` | Log verbosity on workers: `DEBUG`, `INFO`, `VERBOSE`, `WARNING` |

---

## Multiple processes in one call

Most parameters accept comma-separated values to submit multiple process chains in a single command:

```ini
[Production Parameters]
energies = 240, 365
processes = ZH, WW
detectorModel = CLD_o2_v07
eventsPerJobs = 1000, 500
```

This creates one transformation chain per `(energy, process)` pair. The lengths of `energies`, `processes`, `eventsPerJobs`, and `generatorSteeringFile` must all match if you specify more than one value.

```ini
generatorSteeringFile = p8_ee_ZH_ecm240.cmd, p8_ee_ZH_ecm365.cmd
```

---

## Transformation name format

The name of each transformation is built as:

```
{process}_{energy}_{machine}_{prodtype}_{detectorModel}_{additionalName}
```

For example:

```
ZH_240_ee_gen_training_sbakare_attempt1
ZH_240_sim_CLD_o2_v07_training_sbakare_attempt1
ZH_240_rec_CLD_o2_v07_training_sbakare_attempt1
```

If a transformation with this exact name already exists in the system, the script aborts with:

```
Transformation with name ZH_240_ee_gen_... already exists! Cannot proceed.
```

Change `additionalName` to fix this.
