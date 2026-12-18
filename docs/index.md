# FCC-ee MC Production Guide

This guide walks you through submitting Monte Carlo production jobs for FCC-ee using iLCDirac — from setting up your proxy to running full Geant4 simulation chains on the grid.

It covers both fast simulation (Delphes) and full simulation (Geant4 via ddsim + CLDReconstruction), with a full config reference and a troubleshooting section built from real production experience.

---

## Who this is for

Anyone submitting or reviewing central MC productions for FCC-ee. That includes:

- Physics group members setting up their first production
- MC contacts preparing campaign configurations
- Anyone debugging a failed transformation

You need a CERN computing account, a grid certificate, and access to lxplus. The [Prerequisites](prerequisites.md) page covers all of that.

---

## What's covered

<div class="grid cards" markdown>

-   **Fast Simulation**

    ---

    Delphes-based fast detector simulation using the IDEA card and Pythia8. One-step Gen+Sim production via `DelphesPythia8_EDM4HEP`.

    [:octicons-arrow-right-24: Fast Sim guide](fastsim.md)

-   **Full Simulation**

    ---

    Three-step chain: event generation → Geant4 simulation via ddsim → reconstruction via CLDReconstruction. CLD and IDEA detector support.

    [:octicons-arrow-right-24: Full Sim guide](fullsim.md)

-   **Config Reference**

    ---

    Every parameter in the production config file, what it does, and what values are accepted.

    [:octicons-arrow-right-24: Config reference](config-reference.md)

-   **Troubleshooting**

    ---

    Specific error messages from `dirac-fcc-make-productions` and what causes each one.

    [:octicons-arrow-right-24: Troubleshooting](troubleshooting.md)

</div>

---

## The three commands you need

```bash
# 1. Load the DIRAC client
source /cvmfs/clicdp.cern.ch/DIRAC/bashrc

# 2. Get a grid proxy for FCC production
dirac-proxy-init -g fcc_prod -M

# 3. Submit (without -x = dry run, with -x = live submission)
dirac-fcc-make-productions -f myproduction.conf
dirac-fcc-make-productions -f myproduction.conf -x
```

Always run the dry run first. It costs nothing and catches most config errors before they hit the grid.

---

## Software stack

All FCC-ee central productions use [Key4HEP](https://key4hep.github.io/key4hep-doc/), a common software stack that bundles generators, Delphes, Geant4, EDM4hep, and reconstruction software into a single versioned release.

The active stack for the summer2026 campaign is **`key4hep_260408`**, sourced from:

```
/cvmfs/sw.hsf.org/key4hep/releases/2026-04-08/
  x86_64-almalinux9-gcc14.2.0-opt/key4hep-stack/...
```

iLCDirac sources this automatically on the worker nodes — you don't need to set it up yourself.

---

## Useful links

| Resource | URL |
|---|---|
| iLCDirac web portal | [voilcdiracwebapp2.cern.ch/DIRAC/](https://voilcdiracwebapp2.cern.ch/DIRAC/) |
| FCC-ee event catalog | [fcc-physics-events.web.cern.ch](https://fcc-physics-events.web.cern.ch) |
| FCC-config (generator cards) | [github.com/HEP-FCC/FCC-config](https://github.com/HEP-FCC/FCC-config) |
| CLDConfig (full sim steering) | [github.com/key4hep/CLDConfig](https://github.com/key4hep/CLDConfig) |
| Key4HEP documentation | [key4hep.github.io](https://key4hep.github.io/key4hep-doc/) |
| VOMS registration (fcc group) | [voms2.cern.ch/voms/fcc](https://voms2.cern.ch/voms/fcc) |
| EOS production area | `/eos/experiment/fcc/prod/fcc/ee/` |
