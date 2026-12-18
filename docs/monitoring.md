# Monitoring Productions

After submitting, three places to track what's happening: the iLCDirac web portal, the CLI tools, and the EOS output directory.

---

## Web portal

The iLCDirac web portal at [voilcdiracwebapp2.cern.ch/DIRAC/](https://voilcdiracwebapp2.cern.ch/DIRAC/) shows all transformations, their status, and job-level details.

Log in with your CERN SSO credentials. Navigate to **Production Monitor** to see your transformations.

Each transformation shows:
- Transformation ID (e.g., `17238`)
- Name (e.g., `ZH_240_sim_CLD_o2_v07_training_sbakare_attempt1`)
- Status: `Active`, `Idle`, `Stopped`, `Completed`, `Archived`
- Task counts: `Created`, `Running`, `Done`, `Failed`

Click a transformation to see individual tasks, then click a task to see the job and its log file.

---

## CLI tools

### Transformation status

```bash
# List all transformations in your production group
dirac-transformation-get-transformations --TransformationGroup=mccontacts_training

# Status of a specific transformation by ID
dirac-transformation-get-tasks 17238

# Count of tasks by status
dirac-transformation-get-transformations --Status=Active
```

### Job logs

```bash
# Get the log of a specific job
dirac-wms-job-logging-info <jobID>

# Download the full log sandbox
dirac-wms-job-get-output <jobID>
```

Logs are the first place to look when jobs fail. The worker node log shows which step failed, the actual command run, and the error message.

### File catalog

```bash
# Check if output files are registered
dirac-dms-lfn-metadata /fcc/ee/summer2026/240gev/ZH/CLD_o2_v07/sim/00017265/000/ZH_sim_17265_1.root

# List files in a directory
dirac-dms-filecatalog-cli
  FC:> ls /fcc/ee/summer2026/240gev/ZH/CLD_o2_v07/sim/00017265/000/
```

---

## EOS output

Sim and Rec output files land on EOS and are accessible directly on lxplus without any DIRAC commands:

```bash
ls /eos/experiment/fcc/prod/fcc/ee/summer2026/240gev/ZH/CLD_o2_v07/sim/
# shows transformation directories: 00017265/ 00017271/ ...

ls /eos/experiment/fcc/prod/fcc/ee/summer2026/240gev/ZH/CLD_o2_v07/sim/00017265/000/
# shows the actual ROOT files: ZH_sim_17265_1.root ...
```

HepMC generator output goes to the `hepmc/` subdirectory:

```bash
ls /eos/experiment/fcc/prod/fcc/ee/summer2026/240gev/ZH/hepmc/
```

---

## Transformation status meanings

| Status | Meaning |
|---|---|
| `Active` | Transformation is running, jobs are being submitted |
| `Idle` | Waiting for input files (e.g., Sim waiting for Gen to finish) |
| `Stopped` | Manually stopped; existing jobs finish but no new ones submitted |
| `Completed` | All tasks done |
| `Archived` | Historical record; files may have been moved |

**Task statuses:**

| Status | Meaning |
|---|---|
| `Created` | Task created, job not yet submitted |
| `Submitted` | Job submitted to a compute site |
| `Running` | Job is actively running |
| `Done` | Job finished successfully, output registered |
| `Failed` | Job failed; check the log |
| `Stalled` | Job running but no heartbeat — usually a site issue |

---

## Stopping or cleaning up

```bash
# Stop a transformation (no new jobs, existing jobs finish)
dirac-transformation-clean --TransformationID 17238 --Status Stopped

# Archive a completed transformation
dirac-transformation-clean --TransformationID 17238 --Status Archived
```

For training productions, stop them once you've verified the jobs ran correctly. This frees up resources for real campaign jobs.
