# Troubleshooting

Specific errors from `dirac-fcc-make-productions`, what causes them, and how to fix them.

---

## `command not found: dirac-fcc-make-productions`

```
-bash: dirac-fcc-make-productions: command not found
```

**Cause:** The DIRAC client is not loaded in this shell.

**Fix:**
```bash
source /cvmfs/clicdp.cern.ch/DIRAC/bashrc
```

This must be run in every new shell session. The DIRAC environment does not persist across logins.

---

## `AttributeError: Unknown parameter: 'Rec  # some comment'`

```
AttributeError: Unknown parameter: 'Rec                # (c) the critical change from tutorial'
```

**Cause:** The config file parser does not strip inline `#` comments. The comment became part of the parameter value.

**Fix:** Remove all inline comments from the config file. The parser treats everything after `=` as the value, including `#` and everything after it. Comments must go on their own line starting with `#`:

```ini
# This comment is fine
ProdTypes = Gen, Sim, Rec

# This breaks:
ProdTypes = Gen, Sim, Rec   # don't put comments here
```

---

## `KeyError: 'genapp'`

```
for option, value in self.applicationOptions[applicationName].items():
                     ~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^
KeyError: 'genapp'
```

**Cause:** `genapp` is not a valid application section name. The script only recognises a fixed set of section headers.

**Fix:** Use the correct section names. For full simulation:

```ini
[gaudiapp_gen]
...
[ddsim]
...
[gaudiapp_rec]
...

[Production Parameters]
generatorApplication = gaudiapp_gen
simulationApplication = ddsim
reconstructionApplication = gaudiapp_rec
```

The full list of valid section names: `delphesapp`, `gaudiapp`, `gaudiapp_gen`, `gaudiapp_sim`, `gaudiapp_rec`, `ddsim`, `KKMC`, `whizard2`.

---

## `Transformation with name ... already exists`

```
RuntimeError: Error creating generation production: Problem with DIRAC.Core.Base.API.createProduction() call:
Message: Transformation with name ZH_240_ee_gen_training_sbakare_attempt1 already exists! Cannot proceed.
```

**Cause:** A transformation with this exact name was already created in a previous run. iLCDirac requires unique transformation names.

**Fix:** Change `additionalName` in `[Production Parameters]`:

```ini
additionalName = training_sbakare_attempt2
```

Increment the number each time you re-submit. The transformation name is built from `{process}_{energy}_{machine}_{prodtype}_{detectorModel}_{additionalName}`, so changing `additionalName` guarantees uniqueness.

---

## `Unknown detector model in ddsim: CLD_o2_v09`

```
Problem with ILCDIRAC.Interfaces.API.NewInterface.Application.setDetectorModel() call:
Message: Unknown detector model in ddsim: CLD_o2_v09

ddsim key4hep_260408 failed to check its consistency: No detectorModel set
```

**Cause:** `CLD_o2_v09` is not registered in the iLCDirac Configuration System under `/Operations/Defaults/DDSimDetectorModels/key4hep_260408`. The `detectorModel` from `[Production Parameters]` is passed directly to `ddsim.setDetectorModel()`, which checks the CS.

The EOS directory `/eos/.../summer2026/240gev/ZH/CLD_o2_v09/` exists from earlier productions that used a different mechanism, but the model itself is not registered for this software version.

**Fix:** Use a registered detector model. For summer2026 CLD productions:

```ini
detectorModel = CLD_o2_v07
```

To see all models currently registered:

```bash
python3 -c "
from DIRAC.Core.Base.Script import Script
Script.initialize()
from DIRAC import gConfig
result = gConfig.getOptionsDict('/Operations/Defaults/DDSimDetectorModels/key4hep_260408')
for name in sorted(result['Value']):
    print(name)
"
```

---

## `No detectorModel set` (with no prior error)

```
ddsim key4hep_260408 failed to check its consistency: No detectorModel set
```

**Cause:** This almost always appears together with the "Unknown detector model" error above. When `setDetectorModel()` returns an error, `self.detectorModel` stays empty. The consistency check then catches it.

**Fix:** Same as above — set `detectorModel` to a valid registered value.

---

## `Path /DDSimDetectorModels does not exist or it's not a section`

```python
{'OK': False, 'Message': "Path /DDSimDetectorModels does not exist or it's not a section"}
```

**Cause:** Querying the wrong path in the DIRAC CS. The detector model registry is not at the root but under `/Operations/Defaults/`.

**Fix:** Use the full path:

```python
gConfig.getOptionsDict('/Operations/Defaults/DDSimDetectorModels/key4hep_260408')
```

---

## Jobs stuck in `Waiting` or `Stalled`

**Cause (Waiting):** The input files for this transformation have not appeared yet. Sim waits for Gen output to be registered. This is normal — the Sim transformation goes `Idle` while Gen runs, then `Active` once Gen files land.

**Cause (Stalled):** A job is running but hasn't sent a heartbeat for a while. Usually a site-side issue (network glitch, node failure). iLCDirac reschedules stalled jobs automatically after a timeout.

**What to check:**

```bash
# Check if Gen files are registered
dirac-dms-filecatalog-cli
FC:> ls /fcc/ee/summer2026/240gev/ZH/hepmc/

# Check transformation status
dirac-transformation-get-transformations --TransformationGroup=mccontacts_training
```

---

## `dirac-proxy-init: proxy expired` during submission

**Cause:** Your proxy expired mid-session.

**Fix:**
```bash
dirac-proxy-init -g fcc_prod -M -v 96:00
```

Then retry the submission. For long campaigns, initialise with a 4-day proxy at the start.

---

## `Failure to create transformations` with no traceback shown

The script always prints a traceback when it fails. If you see `Failure to create transformations` but no traceback, scroll up — the terminal may have scrolled past it. Use:

```bash
dirac-fcc-make-productions -f fullsim.conf 2>&1 | tee production.log
```

Then `cat production.log` to see the full output with the traceback.

---

## Verifying a successful dry run

A successful dry run (no `-x`) prints three things for each step and exits with no traceback:

1. `Creating task with meta {...}` — task metadata confirmed
2. `Creating [gen/sim/rec] production: <name>` — transformation would be created
3. `Will store the files under /fcc/...` — EOS output path confirmed

If all three appear for each ProdType and there's no `RuntimeError` or `AttributeError`, it's safe to add `-x` and submit.
