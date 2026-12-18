# Prerequisites

Before submitting any production, you need three things: a CERN account with lxplus access, a valid grid certificate, and VOMS registration for the `fcc_prod` group. This page walks through each one.

---

## CERN computing account

All production submission happens on **lxplus** (CERN's interactive Linux cluster). You need a primary CERN account to log in.

```bash
ssh <your-username>@lxplus.cern.ch
```

If you don't have an account, request one through [CERN's account management](https://account.cern.ch). Approval typically takes a few days and requires a contact person at CERN.

---

## Grid certificate

The DIRAC grid system authenticates you via an X.509 personal certificate, not a password. Without a valid certificate, `dirac-proxy-init` will fail immediately.

### Getting a certificate

Request a certificate from the [CERN Certificate Authority](https://ca.cern.ch/ca/). Log in with your CERN SSO, then choose **New Grid User Certificate**. Download the `.p12` file when it's ready — this is your certificate + private key bundle.

### Installing it on lxplus

```bash
# Create the .globus directory
mkdir -p ~/.globus

# Extract the certificate and key from the .p12 bundle
openssl pkcs12 -clcerts -nokeys -in myCertificate.p12 -out ~/.globus/usercert.pem
openssl pkcs12 -nocerts -nodes  -in myCertificate.p12 -out ~/.globus/userkey.pem

# Lock down the key file — DIRAC will refuse to use it otherwise
chmod 400 ~/.globus/userkey.pem
chmod 644 ~/.globus/usercert.pem
```

Do this on lxplus. The `.p12` file can be transferred via `scp` from your laptop first.

### Checking your certificate

```bash
openssl x509 -in ~/.globus/usercert.pem -noout -subject -dates
```

The `notAfter` date is when it expires. CERN certificates are valid for one year. Renew before they expire — a lapsed certificate means no proxy, which means no jobs run.

---

## VOMS registration

A grid proxy alone isn't enough. You also need a **VOMS attribute** for the `fcc_prod` role, which grants you production rights on FCC-ee storage elements and computing sites.

### Join the fcc VOMS group

Go to [voms2.cern.ch/voms/fcc](https://voms2.cern.ch/voms/fcc) and request membership. You'll need to log in with your CERN certificate (browser-based).

After your request is approved, contact the FCC-ee production coordinator to also grant you the `/fcc/Role=production` role. Without this role, your proxy won't have the `ProductionManagement` property that lets you create transformations.

You can check what roles you have after getting a proxy:

```bash
source /cvmfs/clicdp.cern.ch/DIRAC/bashrc
dirac-proxy-init -g fcc_prod -M
dirac-proxy-info
```

The output should include:

```
VOMS fqan    : ['/fcc/Role=production', '/fcc']
properties   : NormalUser, ProductionManagement, JobMonitor, JobSharing
```

If `ProductionManagement` is missing, you have basic `fcc` membership but not the production role. Ask the production coordinator (currently Juraj Smieško or Pantelis Kontaxakis) to grant it.

---

## Summary checklist

- [ ] CERN account exists and lxplus login works
- [ ] Grid certificate installed at `~/.globus/usercert.pem` and `~/.globus/userkey.pem`
- [ ] Certificate not expired (`openssl x509 -in ~/.globus/usercert.pem -noout -dates`)
- [ ] VOMS membership in `fcc_prod` group approved
- [ ] Proxy includes `/fcc/Role=production` VOMS attribute
- [ ] `dirac-proxy-info` shows `ProductionManagement` in properties
