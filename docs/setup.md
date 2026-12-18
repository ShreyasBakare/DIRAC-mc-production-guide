# DIRAC Setup

Every production session on lxplus starts with the same two commands: source the DIRAC environment, then initialize your proxy. This page explains what each command does and what to check before submitting.

---

## Source the DIRAC client

```bash
source /cvmfs/clicdp.cern.ch/DIRAC/bashrc
```

This loads iLCDirac — the FCC/CLIC-flavoured DIRAC client — from CVMFS. It puts `dirac-*` commands on your PATH and sets the configuration to point at the iLCDirac server at CERN.

!!! warning "Keep DIRAC and Key4HEP separate"
    Never source the Key4HEP stack (`setup.sh`) in the same shell as the DIRAC client. They conflict. If you need to test steering files locally, do it in a separate terminal. The worker nodes source Key4HEP themselves when jobs run.

The `clicdp.cern.ch` CVMFS path hosts the iLCDirac client, not Key4HEP itself. It's maintained by the iLCDirac team and updated independently of the physics software stack.

---

## Initialize your proxy

```bash
dirac-proxy-init -g fcc_prod -M
```

| Flag | What it does |
|---|---|
| `-g fcc_prod` | Requests the DIRAC group `fcc_prod` with the VOMS `/fcc/Role=production` attribute |
| `-M` | Uploads the proxy to MyProxy, keeping it alive for long-running jobs |

You'll be prompted for your grid certificate passphrase. The proxy is valid for **24 hours** by default. For campaigns that run overnight, extend it:

```bash
dirac-proxy-init -g fcc_prod -M -v 96:00
```

That gives you a 96-hour (4-day) proxy. The maximum is usually 7 days depending on the VOMS server config.

The proxy is stored at `/tmp/x509up_u<uid>`. Jobs on the grid pick it up from MyProxy, so they keep running even after your laptop goes to sleep.

---

## Check the proxy

Always verify before submitting:

```bash
dirac-proxy-info
```

Expected output:

```
subject      : /DC=ch/DC=cern/OU=Organic Units/OU=Users/CN=yourname/...
identity     : /DC=ch/DC=cern/OU=Organic Units/OU=Users/CN=yourname/...
timeleft     : 23:59:XX
DIRAC group  : fcc_prod
username     : yourname
properties   : NormalUser, ProductionManagement, JobMonitor, JobSharing
VOMS         : True
VOMS fqan    : ['/fcc/Role=production', '/fcc']
```

Three things to check:

1. **`DIRAC group: fcc_prod`** — if this shows something else, you sourced DIRAC but initialized with the wrong group
2. **`timeleft`** — if it's under an hour, re-init before submitting
3. **`ProductionManagement` in properties** — required to create transformations; if it's absent, your VOMS role is not set correctly (see [Prerequisites](prerequisites.md))

---

## Recommended session setup

Put this in a small script so you don't forget steps:

```bash title="~/bin/dirac-session.sh"
#!/bin/bash
source /cvmfs/clicdp.cern.ch/DIRAC/bashrc
dirac-proxy-init -g fcc_prod -M -v 96:00
dirac-proxy-info
```

```bash
chmod +x ~/bin/dirac-session.sh
~/bin/dirac-session.sh
```

---

## Verifying the DIRAC configuration system

Before writing or debugging a config, it's sometimes useful to query the DIRAC CS directly. This is how you check registered software versions, detector models, and storage elements:

```python
python3 -c "
from DIRAC.Core.Base.Script import Script
Script.initialize()
from DIRAC import gConfig

# List software versions registered for ddsim
print(gConfig.getSections('/Operations/Defaults/DDSimDetectorModels'))

# List detector models for a specific software version
print(gConfig.getOptionsDict('/Operations/Defaults/DDSimDetectorModels/key4hep_260408'))
"
```

This matters for full simulation: the detector model you specify in your config must appear in this registry, or ddsim will reject it at job creation time — before anything reaches the grid. See [Full Simulation](fullsim.md#valid-detector-models) for the current list.
