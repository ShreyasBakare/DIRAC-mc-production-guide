# Detector Models

For full simulation, the detector model you specify in `[Production Parameters]` must be registered in the iLCDirac Configuration System. This page lists the registered models for the active software versions and explains how to query the registry yourself.

---

## Why the registry matters

When you set `detectorModel = CLD_o2_v07` in your config, `dirac-fcc-make-productions` calls `ddsim.setDetectorModel("CLD_o2_v07")`. That method checks the DIRAC CS at:

```
/Operations/Defaults/DDSimDetectorModels/<softwareVersion>
```

If the name you gave is not in that registry, you get:

```
Unknown detector model in ddsim: CLD_o2_v07
```

...and the job is not created. This validation happens before anything touches the grid, which is intentional — it's faster than submitting a job that immediately fails on the worker.

For fast simulation, `detectorModel` is only a path label (goes into the EOS directory name) and is not validated against the CS. You can put any string there for fast sim.

---

## Querying the registry

Always query the live DIRAC CS for the definitive list. The registry is updated when new geometries are added for a software version.

```bash title="On lxplus, after sourcing DIRAC"
python3 -c "
from DIRAC.Core.Base.Script import Script
Script.initialize()
from DIRAC import gConfig

version = 'key4hep_260408'
result = gConfig.getOptionsDict(f'/Operations/Defaults/DDSimDetectorModels/{version}')
if result['OK']:
    for name in sorted(result['Value']):
        print(name)
else:
    print('Error:', result['Message'])
"
```

---

## Registered CLD models — `key4hep_260408`

| Model | Geometry path (relative to K4GEO) |
|---|---|
| `CLD_o2_v05` | `FCCee/CLD/compact/CLD_o2_v05/CLD_o2_v05.xml` |
| `CLD_o2_v06` | `FCCee/CLD/compact/CLD_o2_v06/CLD_o2_v06.xml` |
| `CLD_o2_v07` | `FCCee/CLD/compact/CLD_o2_v07/CLD_o2_v07.xml` |
| `CLD_o2_v08` | `FCCee/CLD/compact/CLD_o2_v08/CLD_o2_v08.xml` |
| `CLD_o3_v01` | `FCCee/CLD/compact/CLD_o3_v01/CLD_o3_v01.xml` |
| `CLD_o4_v05` | `FCCee/CLD/compact/CLD_o4_v05/CLD_o4_v05.xml` |

**Use `CLD_o2_v07` for summer2026 productions.** It's what `cld_steer.py` defaults to, and the existing summer2026 samples at `CLD_o2_v07` on EOS were produced with this geometry.

---

## Registered IDEA models — `key4hep_260408`

| Model | Notes |
|---|---|
| `IDEA_o1_v01` | IDEA detector v01 |
| `IDEA_o1_v02` | IDEA detector v02 |
| `IDEA_o1_v03` | IDEA detector v03 |
| `IDEA_o2_v01` | IDEA detector v01, option 2 |
| `DetFCCeeIDEA` | Full path geometry via FCCDetectors |
| `DetFCCeeIDEA-LAr` | IDEA with LAr calorimeter |

---

## Registered ALLEGRO models — `key4hep_260408`

| Model | Notes |
|---|---|
| `ALLEGRO_o1_v01` | ALLEGRO detector v01 |
| `ALLEGRO_o1_v02` | ALLEGRO detector v02 |
| `ALLEGRO_o1_v03` | ALLEGRO detector v03 |
| `ALLEGRO_o2_v01` | ALLEGRO option 2 |

---

## Using an unregistered geometry

If you need a geometry version that is not in the registry (for example, a development geometry), you can bypass the CS check by passing the XML path directly as a tarball.

**Option 1: Local tarball**

```ini
[ddsim]
Version = key4hep_260408
SteeringFile = cld_steer.py
DetectorModel = /path/to/CLD_o2_v09.tar.gz
```

The tarball must contain all XML files inside a folder named `CLD_o2_v09`, with the main file at `CLD_o2_v09/CLD_o2_v09.xml`. The tarball is added to the job's input sandbox.

**Option 2: Grid LFN**

```ini
[ddsim]
Version = key4hep_260408
SteeringFile = cld_steer.py
DetectorModel = LFN:/ilc/user/s/sbakare/geometries/CLD_o2_v09.tar.gz
```

Upload the tarball to the grid first with `dirac-dms-add-file`, then reference it here. The job downloads it at runtime.

Both options skip the CS validation and work with any geometry. This is the right approach for development studies that use geometries not yet in the official registry.

---

## Geometry source

All registered geometries come from the [k4geo repository](https://github.com/key4hep/k4geo), specifically the `FCCee/` subdirectory. The XML files define the detector geometry in the DD4hep/GDML format.

The `EnvironmentVariable: K4GEO` entry in the DIRAC CS tells ddsim to prepend `$K4GEO` to the relative paths, which resolves to the K4GEO installation path in the Key4HEP release on CVMFS.
