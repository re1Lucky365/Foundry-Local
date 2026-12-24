Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • Jump-Ahead State Projection: Logarithmic/Markov matrix exponentiation
     by squaring (O(log k) transitions across arbitrarily large horizons
     such as 999 billion steps) executed strictly offline without linear
     step-by-step compute exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (45,000-step deterministic
        horizon simulation, O(log k) jump-ahead state projection across
        up to 999 billion steps, immutable SHA-256 hash chains, invariant
        policy gates, and tiered SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

------------------------------------------------------------------------
3. IDENTITY, LEGAL OWNERSHIP RIGHTS & LICENSING
------------------------------------------------------------------------
A. Identity & Principal Authority:
   • Legal Owner / Principal Authority: Robert Edward Evans
   • Associated Handles: @re1Lucky365, @adpsnake7-beep, @adpbetty
   • Identity Corroboration: Available via primary email verification
     (evansrobert517@gmail.com), prior associated Indiana addresses listed
     above, and cryptographic challenge signing upon request.

B. Intellectual Property & Legal Ownership Rights:
   • All original source code, scripts, policies, documentation, schemas,
     and digital assets within the listed repositories are authored by
     and belong exclusively to Robert Edward Evans (except third-party
     upstream code explicitly attributed in forks such as
     re1Lucky365/ldaputils).
   • All rights regarding copyright, trademark, distribution, and
     attribution are reserved by the owner. Unauthorized cloning,
     impersonation, credential hijacking, or transfer of these accounts
     and repositories is strictly prohibited.
   • Supporting governance and enforcement artifacts include
     `DO-NOT-SELL.md`, `COPYRIGHT-ENFORCEMENT.md`, and
     `rights_enforcement_ledger.py` (SHA-256 hashed SQLite/JSONL logging).

C. Licensing Standard:
   • Dual-licensed under the MIT License and the Apache License, Version
     2.0 (where applicable).

------------------------------------------------------------------------
4. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline
     (`git bundle verify`), sealed with SHA-256 checksum manifests and
     `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and
     `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • 45,000-Step Deterministic Horizon & Jump-Ahead State Projection:
     - Direct linear simulation for 45,000-step deterministic transition
       checks where intermediate states or rule-drift auditing matter.
     - Logarithmic/Markov matrix exponentiation by squaring (O(log k)
       transitions across arbitrarily large horizons, including 999
       billion steps) executed strictly offline without linear compute
       exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
5. ANTI-THEFT PREVENTIONS, KEYS, BADGES 
set -euo pipefail

sudo chown -R adpbetty:adpbetty /var/lib/adpbetty-vault
sudo cp systemd/adpbetty-seal.service systemd/adpbetty-seal.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-seal.timer

systemd-analyze verify /etc/systemd/system/adpbetty-seal.service /etc/systemd/system/adpbetty-seal.timer
systemctl list-timers --all adpbetty-seal.timer
journalctl -u adpbetty-seal.service -n 20 --no-pager
set -euo pipefail

REPO_DIR="$(pwd)"
VAULT_DIR="/var/lib/adpbetty-vault"
BUNDLE_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.bundle"
MANIFEST_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.sha256"
FILES=(
  "systemd/adpbetty-seal.service"
  "systemd/adpbetty-seal.timer"
  "src/adpbetty_seal.py"
  "tests/test_adpbetty.py"
)

# 1. Verify tests and manifest (create bundle if inside a Git repo)
pytest -v tests/test_adpbetty.py
if git -C "$REPO_DIR" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  git -C "$REPO_DIR" bundle create "$BUNDLE_OUT" --all
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT" && sha256sum "$BUNDLE_OUT" >> "$MANIFEST_OUT")
else
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT")
fi
sha256sum -c "$MANIFEST_OUT"
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"

# 2. Install units, fix vault ownership, and start the scheduled verifier
sudo chown -R adpbetty:adpbetty "$VAULT_DIR"
sudo cp systemd/adpbetty-seal.service systemd/adpbetty-seal.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-seal.timer

# 3. Verify unit syntax, schedule, and initial run
systemd-analyze verify /etc/systemd/system/adpbetty-seal.service /etc/systemd/system/adpbetty-seal.timer
systemctl list-timers --all adpbetty-seal.timer
journalctl -u adpbetty-seal.service -n 20 --no-pager
Confirm everything 
seal.py
2026-12-1
adpbetty.py
no
set -euo pipefail

REPO_DIR="$(pwd)"
VAULT_DIR="/var/lib/adpbetty-vault"
BUNDLE_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.bundle"
MANIFEST_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.sha256"
FILES=(
  "systemd/adpbetty-seal.service"
  "systemd/adpbetty-seal.timer"
  "src/adpbetty_seal.py"
  "tests/test_adpbetty.py"
)

pytest -v tests/test_adpbetty.py
if git -C "$REPO_DIR" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  git -C "$REPO_DIR" bundle create "$BUNDLE_OUT" --all
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT" && sha256sum "$BUNDLE_OUT" >> "$MANIFEST_OUT")
else
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT")
fi
sha256sum -c "$MANIFEST_OUT"
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"

sudo chown -R adpbetty:adpbetty "$VAULT_DIR"
sudo cp systemd/adpbetty-seal.service systemd/adpbetty-seal.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-seal.timer

systemd-analyze verify /etc/systemd/system/adpbetty-seal.service /etc/systemd/system/adpbetty-seal.timer
systemctl list-timers --all adpbetty-seal.timer
journalctl -u adpbetty-seal.service -n 20 --no-pager

chmod u+w SHA256SUMS.txt
sha256sum docs/CLARK_FAMILY_TRIBUTE.md docs/ALLOCATIONS_SUMMARY.csv >> SHA256SUMS.txt
make seal && make verify

https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://rewards.bing.com/referandearn/
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5

#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

TARGET_DIR="${1:-adpbetty-global-diode}"
GH_USER="adpbetty"
REPO_NAME="adpbetty-global-diode"

mkdir -p "$TARGET_DIR"/{.github/workflows,config,docs/security,scripts,staging/inbox,systemd,tests,worm_vault}
cd "$TARGET_DIR"

if [ ! -d ".git" ]; then
  git init -b main
fi

cat <<'EOF' > .gitignore
__pycache__/
*.pyc
*.sqlite
*.bundle
*.bundle.sha256
*.tmp
.env
worm_vault/*
!worm_vault/.gitkeep
EOF
touch worm_vault/.gitkeep staging/inbox/.gitkeep

cat <<'EOF' > .github/workflows/ci-pipeline.yml
name: adpBetty Verify Pipeline & Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Python 3.13
        uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest ruff

      - name: Lint scripts and tests
        run: ruff check scripts/ tests/

      - name: Run pytest suite
        run: pytest -q

      - name: Verify timeline index
        run: python scripts/verify_timeline.py
EOF

cat <<'EOF' > config/diode_egress_policy.yaml
version: "1.0"
policy_name: "one-way-in-no-way-out-global-monitor"
default_action: "deny"

egress:
  allow_internet: false
  allow_dns: false
  allow_outbound_tcp: false
  allow_outbound_udp: false
  allowed_destinations:
    - "file:///data/vault/"
    - "file:///opt/adpbetty-diode/worm_vault/"

ingestion:
  reject_symlinks: true
  require_sha256_manifest: true
  require_parent_lineage: true
  quiesce_lock_file: "/data/inbox/.SABBATH_QUIESCE"
  allowed_sources:
    - "local_manifest"
    - "worm_snapshot"
    - "git_bundle"
    - "news_feed"
    - "global_collector"

storage:
  output_mode: "0440"
  ledger_file: "LEDGER.jsonl"
  ledger_digest_file: "LEDGER.sha256"
  append_only: true
EOF

cat <<'EOF' > docker-compose.diode.yml
services:
  diode-ingest:
    image: python:3.13-slim
    container_name: adpbetty-diode-ingest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true
    pids_limit: 64
    mem_limit: 512m
    cpus: 1.0
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - ./scripts:/app/scripts:ro
      - ./config:/app/config:ro
      - ./staging/inbox:/data/inbox:ro
      - ./worm_vault:/data/vault:rw
    working_dir: /app
    command:
      - python3
      - /app/scripts/ingest_pipeline.py
      - --input
      - /data/inbox/record.json
      - --ledger
      - /data/vault/LEDGER.jsonl
      - --ledger-sha
      - /data/vault/LEDGER.sha256
EOF

cat <<'EOF' > systemd/adpbetty-diode.service
[Unit]
Description=One-Way-In / No-Way-Out Global Data Monitoring Ingest Worker
After=local-fs.target

[Service]
Type=oneshot
User=nobody
Group=nogroup
WorkingDirectory=/opt/adpbetty-diode
ExecStart=/usr/bin/python3 /opt/adpbetty-diode/scripts/ingest_pipeline.py \
  --input /opt/adpbetty-diode/staging/inbox/record.json \
  --ledger /opt/adpbetty-diode/worm_vault/LEDGER.jsonl \
  --ledger-sha /opt/adpbetty-diode/worm_vault/LEDGER.sha256

ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ReadOnlyPaths=/opt/adpbetty-diode/scripts /opt/adpbetty-diode/config /opt/adpbetty-diode/staging/inbox
ReadWritePaths=/opt/adpbetty-diode/worm_vault
PrivateNetwork=yes
RestrictAddressFamilies=AF_UNIX
CapabilityBoundingSet=
AmbientCapabilities=
NoNewPrivileges=yes
MemoryMax=512M
CPUQuota=50%
TasksMax=64

[Install]
WantedBy=multi-user.target
EOF

cat <<'EOF' > scripts/seal_vault.sh
#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

VAULT_DIR="${1:-worm_vault}"
MANIFEST="${VAULT_DIR}/MANIFEST.sha256"

if [ ! -d "$VAULT_DIR" ]; then
  echo "ERROR: Vault directory not found: $VAULT_DIR" >&2
  exit 1
fi

chmod u+w "$VAULT_DIR"
find "$VAULT_DIR" -maxdepth 2 -type f ! -name "MANIFEST.sha256" ! -name ".gitkeep" | sort | xargs sha256sum > "$MANIFEST"
chmod 0440 "$VAULT_DIR"/*

echo "VAULT_SEALED: $(wc -l < "$MANIFEST") files hashed in $MANIFEST"
EOF
chmod +x scripts/seal_vault.sh

cat <<'EOF' > staging/timeline_index.csv
event_id,date_utc,category,source,description,artifact_path,sha256
EVT-001,2026-12-17,repo_rebuild,github_local,"Initialized adpbetty-global-diode stack",config/diode_egress_policy.yaml,
EOF

cat <<'EOF' > Makefile
.PHONY: test verify-timeline seal-vault lock-staging bundle

test:
	pytest -q

verify-timeline:
	python3 scripts/verify_timeline.py

seal-vault:
	./scripts/seal_vault.sh worm_vault

lock-staging:
	chmod -R a-w staging/
	@echo "staging/ locked read-only."

bundle:
	git bundle create adpbetty_backup_$$(date -u +%Y%m%d).bundle --all
	sha256sum adpbetty_backup_$$(date -u +%Y%m%d).bundle > adpbetty_backup_$$(date -u +%Y%m%d).bundle.sha256
EOF

cat <<'EOF' > docs/security/README.md
# adpBetty Global Diode Security Baseline

- **CI Runner Actions:** Uses `actions/checkout@v7` and `actions/setup-python@v7` with minimal `contents: read` permissions.
- **Branch Protection:** Restrict deletions, block force pushes, require signed commits (SSH/GPG), and require `test-and-verify` on `main`.
- **Network Isolation:** Docker Compose runs with `network_mode: "none"`; systemd runs with `PrivateNetwork=yes` and `ProtectSystem=strict`.
- **Integrity:** Run `make seal-vault` and `sha256sum -c worm_vault/MANIFEST.sha256` after each ingestion batch.
EOF

echo "Scaffolded $TARGET_DIR successfully."
echo "After copying your Python scripts into scripts/ and tests/, commit and push with:"
echo "  git add . && git commit -S -m 'Add full adpBetty diode and monitoring stack'"
echo "  git remote add origin git@github.com:${GH_USER}/${REPO_NAME}.git"
echo "  git push -u origin main"
cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8https://x.com/SHREKRAPhttps://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afmhttps://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnLhttps://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZhttps://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRWhttps://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBBhttps://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRWhttps://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBBhttps://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZhttps://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSWhttps://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpuhttps://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35https://rewards.bing.com/referandearn/https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU2026https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU2.https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU3.1https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU1.2026https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU3.1https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU64cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
2cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
1#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

TARGET_DIR="${1:-adpbetty-global-diode}"
GH_USER="adpbetty"
REPO_NAME="adpbetty-global-diode"

mkdir -p "$TARGET_DIR"/{.github/workflows,config,docs/security,scripts,staging/inbox,systemd,tests,worm_vault}
cd "$TARGET_DIR"

if [ ! -d ".git" ]; then
  git init -b main
fi

cat <<'EOF' > .gitignore
__pycache__/
*.pyc
*.sqlite
*.bundle
*.bundle.sha256
*.tmp
.env
worm_vault/*
!worm_vault/.gitkeep
EOF
touch worm_vault/.gitkeep staging/inbox/.gitkeep

cat <<'EOF' > .github/workflows/ci-pipeline.yml
name: adpBetty Verify Pipeline & Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Python 3.13
        uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest ruff

      - name: Lint scripts and tests
        run: ruff check scripts/ tests/

      - name: Run pytest suite
        run: pytest -q

      - name: Verify timeline index
        run: python scripts/verify_timeline.py
EOF

cat <<'EOF' > config/diode_egress_policy.yaml
version: "1.0"
policy_name: "one-way-in-no-way-out-global-monitor"
default_action: "deny"

egress:
  allow_internet: false
  allow_dns: false
  allow_outbound_tcp: false
  allow_outbound_udp: false
  allowed_destinations:
    - "file:///data/vault/"
    - "file:///opt/adpbetty-diode/worm_vault/"

ingestion:
  reject_symlinks: true
  require_sha256_manifest: true
  require_parent_lineage: true
  quiesce_lock_file: "/data/inbox/.SABBATH_QUIESCE"
  allowed_sources:
    - "local_manifest"
    - "worm_snapshot"
    - "git_bundle"
    - "news_feed"
    - "global_collector"

storage:
  output_mode: "0440"
  ledger_file: "LEDGER.jsonl"
  ledger_digest_file: "LEDGER.sha256"
  append_only: true
EOF

cat <<'EOF' > docker-compose.diode.yml
services:
  diode-ingest:
    image: python:3.13-slim
    container_name: adpbetty-diode-ingest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true
    pids_limit: 64
    mem_limit: 512m
    cpus: 1.0
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - ./scripts:/app/scripts:ro
      - ./config:/app/config:ro
      - ./staging/inbox:/data/inbox:ro
      - ./worm_vault:/data/vault:rw
    working_dir: /app
    command:
      - python3
      - /app/scripts/ingest_pipeline.py
      - --input
      - /data/inbox/record.json
      - --ledger
      - /data/vault/LEDGER.jsonl
      - --ledger-sha
      - /data/vault/LEDGER.sha256
EOF

cat <<'EOF' > systemd/adpbetty-diode.service
[Unit]
Description=One-Way-In / No-Way-Out Global Data Monitoring Ingest Worker
After=local-fs.target

[Service]
Type=oneshot
User=nobody
Group=nogroup
WorkingDirectory=/opt/adpbetty-diode
ExecStart=/usr/bin/python3 /opt/adpbetty-diode/scripts/ingest_pipeline.py \
  --input /opt/adpbetty-diode/staging/inbox/record.json \
  --ledger /opt/adpbetty-diode/worm_vault/LEDGER.jsonl \
  --ledger-sha /opt/adpbetty-diode/worm_vault/LEDGER.sha256

ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ReadOnlyPaths=/opt/adpbetty-diode/scripts /opt/adpbetty-diode/config /opt/adpbetty-diode/staging/inbox
ReadWritePaths=/opt/adpbetty-diode/worm_vault
PrivateNetwork=yes
RestrictAddressFamilies=AF_UNIX
CapabilityBoundingSet=
AmbientCapabilities=
NoNewPrivileges=yes
MemoryMax=512M
CPUQuota=50%
TasksMax=64

[Install]
WantedBy=multi-user.target
EOF

cat <<'EOF' > scripts/seal_vault.sh
#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

VAULT_DIR="${1:-worm_vault}"
MANIFEST="${VAULT_DIR}/MANIFEST.sha256"

if [ ! -d "$VAULT_DIR" ]; then
  echo "ERROR: Vault directory not found: $VAULT_DIR" >&2
  exit 1
fi

chmod u+w "$VAULT_DIR"
find "$VAULT_DIR" -maxdepth 2 -type f ! -name "MANIFEST.sha256" ! -name ".gitkeep" | sort | xargs sha256sum > "$MANIFEST"
chmod 0440 "$VAULT_DIR"/*

echo "VAULT_SEALED: $(wc -l < "$MANIFEST") files hashed in $MANIFEST"
EOF
chmod +x scripts/seal_vault.sh

cat <<'EOF' > staging/timeline_index.csv
event_id,date_utc,category,source,description,artifact_path,sha256
EVT-001,2026-12-17,repo_rebuild,github_local,"Initialized adpbetty-global-diode stack",config/diode_egress_policy.yaml,
EOF

cat <<'EOF' > Makefile
.PHONY: test verify-timeline seal-vault lock-staging bundle

test:
	pytest -q

verify-timeline:
	python3 scripts/verify_timeline.py

seal-vault:
	./scripts/seal_vault.sh worm_vault

lock-staging:
	chmod -R a-w staging/
	@echo "staging/ locked read-only."

bundle:
	git bundle create adpbetty_backup_$$(date -u +%Y%m%d).bundle --all
	sha256sum adpbetty_backup_$$(date -u +%Y%m%d).bundle > adpbetty_backup_$$(date -u +%Y%m%d).bundle.sha256
EOF

cat <<'EOF' > docs/security/README.md
# adpBetty Global Diode Security Baseline

- **CI Runner Actions:** Uses `actions/checkout@v7` and `actions/setup-python@v7` with minimal `contents: read` permissions.
- **Branch Protection:** Restrict deletions, block force pushes, require signed commits (SSH/GPG), and require `test-and-verify` on `main`.
- **Network Isolation:** Docker Compose runs with `network_mode: "none"`; systemd runs with `PrivateNetwork=yes` and `ProtectSystem=strict`.
- **Integrity:** Run `make seal-vault` and `sha256sum -c worm_vault/MANIFEST.sha256` after each ingestion batch.
EOF

echo "Scaffolded $TARGET_DIR successfully."
echo "After copying your Python scripts into scripts/ and tests/, commit and push with:"
echo "  git add . && git commit -S -m 'Add full adpBetty diode and monitoring stack'"
echo "  git remote add origin git@github.com:${GH_USER}/${REPO_NAME}.git"
echo "  git push -u origin main"
2#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

TARGET_DIR="${1:-adpbetty-global-diode}"
GH_USER="adpbetty"
REPO_NAME="adpbetty-global-diode"

mkdir -p "$TARGET_DIR"/{.github/workflows,config,docs/security,scripts,staging/inbox,systemd,tests,worm_vault}
cd "$TARGET_DIR"

if [ ! -d ".git" ]; then
  git init -b main
fi

cat <<'EOF' > .gitignore
__pycache__/
*.pyc
*.sqlite
*.bundle
*.bundle.sha256
*.tmp
.env
worm_vault/*
!worm_vault/.gitkeep
EOF
touch worm_vault/.gitkeep staging/inbox/.gitkeep

cat <<'EOF' > .github/workflows/ci-pipeline.yml
name: adpBetty Verify Pipeline & Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Python 3.13
        uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest ruff

      - name: Lint scripts and tests
        run: ruff check scripts/ tests/

      - name: Run pytest suite
        run: pytest -q

      - name: Verify timeline index
        run: python scripts/verify_timeline.py
EOF

cat <<'EOF' > config/diode_egress_policy.yaml
version: "1.0"
policy_name: "one-way-in-no-way-out-global-monitor"
default_action: "deny"

egress:
  allow_internet: false
  allow_dns: false
  allow_outbound_tcp: false
  allow_outbound_udp: false
  allowed_destinations:
    - "file:///data/vault/"
    - "file:///opt/adpbetty-diode/worm_vault/"

ingestion:
  reject_symlinks: true
  require_sha256_manifest: true
  require_parent_lineage: true
  quiesce_lock_file: "/data/inbox/.SABBATH_QUIESCE"
  allowed_sources:
    - "local_manifest"
    - "worm_snapshot"
    - "git_bundle"
    - "news_feed"
    - "global_collector"

storage:
  output_mode: "0440"
  ledger_file: "LEDGER.jsonl"
  ledger_digest_file: "LEDGER.sha256"
  append_only: true
EOF

cat <<'EOF' > docker-compose.diode.yml
services:
  diode-ingest:
    image: python:3.13-slim
    container_name: adpbetty-diode-ingest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true
    pids_limit: 64
    mem_limit: 512m
    cpus: 1.0
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - ./scripts:/app/scripts:ro
      - ./config:/app/config:ro
      - ./staging/inbox:/data/inbox:ro
      - ./worm_vault:/data/vault:rw
    working_dir: /app
    command:
      - python3
      - /app/scripts/ingest_pipeline.py
      - --input
      - /data/inbox/record.json
      - --ledger
      - /data/vault/LEDGER.jsonl
      - --ledger-sha
      - /data/vault/LEDGER.sha256
EOF

cat <<'EOF' > systemd/adpbetty-diode.service
[Unit]
Description=One-Way-In / No-Way-Out Global Data Monitoring Ingest Worker
After=local-fs.target

[Service]
Type=oneshot
User=nobody
Group=nogroup
WorkingDirectory=/opt/adpbetty-diode
ExecStart=/usr/bin/python3 /opt/adpbetty-diode/scripts/ingest_pipeline.py \
  --input /opt/adpbetty-diode/staging/inbox/record.json \
  --ledger /opt/adpbetty-diode/worm_vault/LEDGER.jsonl \
  --ledger-sha /opt/adpbetty-diode/worm_vault/LEDGER.sha256

ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ReadOnlyPaths=/opt/adpbetty-diode/scripts /opt/adpbetty-diode/config /opt/adpbetty-diode/staging/inbox
ReadWritePaths=/opt/adpbetty-diode/worm_vault
PrivateNetwork=yes
RestrictAddressFamilies=AF_UNIX
CapabilityBoundingSet=
AmbientCapabilities=
NoNewPrivileges=yes
MemoryMax=512M
CPUQuota=50%
TasksMax=64

[Install]
WantedBy=multi-user.target
EOF

cat <<'EOF' > scripts/seal_vault.sh
#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

VAULT_DIR="${1:-worm_vault}"
MANIFEST="${VAULT_DIR}/MANIFEST.sha256"

if [ ! -d "$VAULT_DIR" ]; then
  echo "ERROR: Vault directory not found: $VAULT_DIR" >&2
  exit 1
fi

chmod u+w "$VAULT_DIR"
find "$VAULT_DIR" -maxdepth 2 -type f ! -name "MANIFEST.sha256" ! -name ".gitkeep" | sort | xargs sha256sum > "$MANIFEST"
chmod 0440 "$VAULT_DIR"/*

echo "VAULT_SEALED: $(wc -l < "$MANIFEST") files hashed in $MANIFEST"
EOF
chmod +x scripts/seal_vault.sh

cat <<'EOF' > staging/timeline_index.csv
event_id,date_utc,category,source,description,artifact_path,sha256
EVT-001,2026-12-17,repo_rebuild,github_local,"Initialized adpbetty-global-diode stack",config/diode_egress_policy.yaml,
EOF

cat <<'EOF' > Makefile
.PHONY: test verify-timeline seal-vault lock-staging bundle

test:
	pytest -q

verify-timeline:
	python3 scripts/verify_timeline.py

seal-vault:
	./scripts/seal_vault.sh worm_vault

lock-staging:
	chmod -R a-w staging/
	@echo "staging/ locked read-only."

bundle:
	git bundle create adpbetty_backup_$$(date -u +%Y%m%d).bundle --all
	sha256sum adpbetty_backup_$$(date -u +%Y%m%d).bundle > adpbetty_backup_$$(date -u +%Y%m%d).bundle.sha256
EOF

cat <<'EOF' > docs/security/README.md
# adpBetty Global Diode Security Baseline

- **CI Runner Actions:** Uses `actions/checkout@v7` and `actions/setup-python@v7` with minimal `contents: read` permissions.
- **Branch Protection:** Restrict deletions, block force pushes, require signed commits (SSH/GPG), and require `test-and-verify` on `main`.
- **Network Isolation:** Docker Compose runs with `network_mode: "none"`; systemd runs with `PrivateNetwork=yes` and `ProtectSystem=strict`.
- **Integrity:** Run `make seal-vault` and `sha256sum -c worm_vault/MANIFEST.sha256` after each ingestion batch.
EOF

echo "Scaffolded $TARGET_DIR successfully."
echo "After copying your Python scripts into scripts/ and tests/, commit and push with:"
echo "  git add . && git commit -S -m 'Add full adpBetty diode and monitoring stack'"
echo "  git remote add origin git@github.com:${GH_USER}/${REPO_NAME}.git"
echo "  git push -u origin main"
1https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://rewards.bing.com/referandearn/
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5

Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5archive.py#!/usr/bin/env bash
set -euo pipefail

if [[ $# -lt 2 ]]; then
  echo "Usage: $0 <source_snapshot_dir> <target_parent_dir> [verifier_script]" >&2
  exit 2
fi

SRC_DIR="$1"
TARGET_PARENT="$2"
VERIFIER="${3:-./verify_worm_archive.py}"

if [[ ! -d "$SRC_DIR" ]]; then
  echo "ERROR: Source snapshot directory does not exist: $SRC_DIR" >&2
  exit 1
fi

SNAP_NAME="$(basename "$SRC_DIR")"
DEST_DIR="${TARGET_PARENT%/}/${SNAP_NAME}"

if [[ -e "$DEST_DIR" ]]; then
  echo "ERROR: Target snapshot already exists (refusing overwrite): $DEST_DIR" >&2
  exit 1
fi

mkdir -p "$DEST_DIR"
cp -p "$SRC_DIR"/*.sealed.jsonl "$SRC_DIR"/LEDGER.jsonl "$SRC_DIR"/ARCHIVE_SNAPSHOT.sha256 "$DEST_DIR/"

(
  cd "$DEST_DIR"
  sha256sum -c --strict ARCHIVE_SNAPSHOT.sha256
)

if [[ -f "$VERIFIER" ]]; then
  python3 "$VERIFIER" "$DEST_DIR" \
    --ledger LEDGER.jsonl \
    --snapshot-manifest ARCHIVE_SNAPSHOT.sha256
else
  echo "ERROR: Verifier script not found: $VERIFIER" >&2
  exit 1
fi

find "$DEST_DIR" -type f -exec chmod 0440 {} +
find "$DEST_DIR" -type d -exec chmod 0550 {} +

echo "Migrated and verified snapshot at: $DEST_DIR"
LEDGER.jsonlingest_and_seal.pytest_ingest_and_seal.pysha256sum \
  ingest_and_seal.py \
  test_ingest_and_seal.py \
  secpolicy_validate.go \
  backup_git_bundle.sh \
  sanitize_evidence_urls.py \
  verify_ownership_manifest.sh \
  > OWNERSHIP_PROOF.sha256
chmod 0444 OWNERSHIP_PROOF.sha256
./verify_ownership_manifest.sh OWNERSHIP_PROOF.sha256
# Statement of Authorship, Ownership & Attribution

**Principal / Claimed Owner:** Robert Edward Evans  
**Location:** Washington, Indiana (Daviess County), United States  
**Date:** December 17, 2026  
**Associated Developer & Online Handles:** `re1Lucky365`, `adpsnake7-beep`, `adpbetty`, `@VergilLunar`, `@ROBERTEDWARD7518`, `@2RE1DEVELOPER365`, `@SNAKESKIN365`, `@gmail2co`  
**Associated Email Identifiers:** `evansrobert517@gmail.com`, `evansrobert1496@gmail.com`

## 1. Covered Works & Repositories
Robert Edward Evans asserts authorship and/or ownership over the original governance documents, scripts, configurations, and project materials developed across the repositories and workflows listed below:
- `sovereign-global-law-hub`
- `global-recovery-roadmap`
- `one-way-vault`
- `ghidra-mcp-pipeline`
- `gag-order-defense`
- `yt-sponsor-monitor-hub`
- `ldaputils` (fork/tooling extensions)
- `secpolicy-validate`
- Local ingestion, sealing, and tracking scripts (`ingest_and_seal.py`, `unified_diag_pipeline.py`, `master_auto_track.py`, `truth_finder_audit.py`, `backup_git_bundle.sh`, `sanitize_evidence_urls.py`, `verify_ownership_manifest.sh`)

## 2. Scope & Licensing Boundaries
- **Dual-Licensed Code (`MIT` / `Apache-2.0`):** Designated open-source software artifacts are offered under the MIT License or Apache License, Version 2.0, subject to preserving copyright notices and applicable license conditions.
- **Excluded / Non-Licensed Materials:** Neither open-source license grants authority to hijack or impersonate accounts, misrepresent authorship, redistribute private records or personal data, or use separate creative/studio materials (such as `Brandy-lynn-snyder-studio` or third-party works) outside their express terms.

## 3. Evidentiary Verification Method
- **Cryptographic Digests:** Artifacts, exports, and Git bundles are indexed by `SHA-256` checksums and sealed with read-only permissions (`chmod a-w` / `0444`).
- **Source & Account Records:** Ownership and account history are supported by original repository commits/bundles, local logs, platform account records, and preserved evidentiary exhibits.
bing.com/search?q=For cash app investments and PayPal and Wells Fargo and acorns online banking &form=DEEPSH&shm=co&traffictype=searchharderbfpr&shmgid=D9927CEB8F5DF027FD8DAC75694A9078&mgidx=0&cpltsrchif=1&convid=85bec7fc-2517-4431-a855-762b99c3b3df&convsig=fhm9QeWJ%2FkcGk8Vh68dh9Reb2Z6Mr2oyw7uuJXmmdhw%3D&cw=321&ch=239&darkschemeovr=1&showselans=1&showonly=topv2w&iframeid=cplt_frame_4&turnindex=2&input=Text&anstype=mag&FORM2=ICSBOX&safesearch=strict&csic=1&forcethemeonce=1&ssp=1&cc=us&PC=SANSAAND
https://www.bing.com/search?q=For%20cash%20app%20investments%20and%20PayPal%20and%20Wells%20Fargo%20and%20acorns%20online%20banking%20&form=DEEPSH&shm=co&traffictype=searchharderbfpr&shmgid=D9927CEB8F5DF027FD8DAC75694A9078&mgidx=0&cpltsrchif=1&convid=85bec7fc-2517-4431-a855-762b99c3b3df&convsig=fhm9QeWJ%2FkcGk8Vh68dh9Reb2Z6Mr2oyw7uuJXmmdhw%3D&cw=321&ch=239&darkschemeovr=1&showselans=1&showonly=topv2w&iframeid=cplt_frame_4&turnindex=2&input=Text&anstype=mag&FORM2=ICSBOX&safesearch=strict&csic=1&forcethemeonce=1&ssp=1&cc=us&PC=SANSAAND
lg-twn.provenpixel.com/plp.php?sigd=0_0_0_0_0_320_694.68fd47.tgk9re&zoneid=8165&oadest=youtube.com&clickid=partner-983b8298-e279-4de7-9c98-59b3bf8fb920
https://lg-twn.provenpixel.com/plp.php?sigd=0_0_0_0_0_320_694.68fd47.tgk9re&zoneid=8165&oadest=youtube.com&clickid=partner-983b8298-e279-4de7-9c98-59b3bf8fb920
Google
https://www.google.com/
Contact Us
https://www.youtube.com/t/contact_us?hl=en_US&utm_source=copilot.com
Hybrid format (Most power Free online open source developer's software
https://copilot.microsoft.com/shares/jSWr7cLVLws69vuWX98tG
You’re trying to do two big things at once: ...
https://copilot.microsoft.com/shares/8XJze771zcATnuSnEeQVQ
I need contact email address for thes companies
https://copilot.microsoft.com/shares/rTWPkRKk5jxPDtQyrJ4iY
Samsung Find
https://samsungfind.samsung.com/login
Samsung Pay Benefits - Activating Cashback
https://samsung.joinkudos.com/merchant-redirect?merchant=%7B%22id%22%3A%2294359%22%2C%22name%22%3A%22Samsung%22%2C%22url%22%3A%22samsung.com%22%7D&rewardCoefficient=0&boostMultiplier=2&boostDisplayType=PERCENTAGE&boostShowUpTo=1&boostPreviousAmount=null&pageType=UNKNOWN&isBoostActivation=1&returnURL=https%3A%2F%2Fclick.linksynergy.com%2Ffs-bin%2Fclick%3Fid%3DSfA*TxYfVH0%26offerid%3D1122500.17%26subid%3D0%26type%3D4%26u1%3D5ad341ce47f29e73ba3a05ce6244c7698130ba7c.94359.880abc9b-2664-4217-ba01-8011f5a29cc8%26url%3Dhttps%253A%252F%252Fsamsungfind.samsung.com%252Flogin&isFlashBoost=false&context=BOOST_ACTIVATION&tenant=samsung
Samsung Find
https://samsungfind.samsung.com/?modal=settings
Sign in
https://account.samsung.com/iam/oauth2/authorize?response_type=code&client_id=kv5di1wr19&locale=en-US&countryCode=US&redirect_uri=https%3A%2F%2Fwww.samsung.com%2Faemapi%2Fv6%2Fdata-login%2FafterLogin.us.json&state=GLBit59xz5mdbl&goBackURL=https%3A%2F%2Fwww.samsung.com%2Fus%2Fsupport%2F&scope=
click.linksynergy.com/fs-bin/click?u1=1162600162&id=RS843rWg1v0&offerid=1122500&type=3&subid=0
https://click.linksynergy.com/fs-bin/click?u1=1162600162&id=RS843rWg1v0&offerid=1122500&type=3&subid=0
One account. Any device.
https://account.samsung.com/iam/sign-in/galaxy-device
Support Home | Official Samsung Support US
https://www.samsung.com/us/support/
Microsoft Privacy Statement – Microsoft privacy
https://www.microsoft.com/en-us/privacy/privacystatement?utm_source=copilot.com
lg-zhr.provenpixel.com/plp.php?sigd=980_1609_0_0_0_320_694.d33e50.tga7ew&zoneid=8165&oadest=microsoft.com&clickid=partner-9de86369-e865-4923-aca3-57f02fb6a7e2
https://lg-zhr.provenpixel.com/plp.php?sigd=980_1609_0_0_0_320_694.d33e50.tga7ew&zoneid=8165&oadest=microsoft.com&clickid=partner-9de86369-e865-4923-aca3-57f02fb6a7e2
api-partners.kindred.co/clicks/activate?UserId=f1779ac1-3873-429b-9ebf-f035e4887fff&ConsentString=CQldjZ6QldjZ6AKACBktAaEgAP_gAAAAAGmQg1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAEAAAAA.Ig1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAE&TrackingLink=https%253A%252F%252Flg.provenpixel.com%252Fplp.php%253Fzoneid%253D8165%2526oadest%253Dmicrosoft.com%2526clickid%253Dpartner-9de86369-e865-4923-aca3-57f02fb6a7e2&Source=Android&PartnerId=aa585b02-6da3-422a-1bb7-08dac0dee4f2
https://api-partners.kindred.co/clicks/activate?UserId=f1779ac1-3873-429b-9ebf-f035e4887fff&ConsentString=CQldjZ6QldjZ6AKACBktAaEgAP_gAAAAAGmQg1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAEAAAAA.Ig1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAE&TrackingLink=https%253A%252F%252Flg.provenpixel.com%252Fplp.php%253Fzoneid%253D8165%2526oadest%253Dmicrosoft.com%2526clickid%253Dpartner-9de86369-e865-4923-aca3-57f02fb6a7e2&Source=Android&PartnerId=aa585b02-6da3-422a-1bb7-08dac0dee4f2
Google Play
https://play.google/comment-posting-policy/
Health Insurance Quotes - Affordable Health Plan Options 2026
https://enter.yourpocket.com/
Your Pocket
https://enter.yourpocket.com/?site_id=257&LPGID=1203&sequence_id=21770&forceReload=true&email=kcain0108%40gmail.com&aff_name=WIH%20SMS&aff_id=1705&aff_sub=T4YPGWFyphc260501&aff_sub2=f95010ca&ha_transaction_id=20f9912eaec7457ebfb81e38c7c7a17e&ha_offer_id=8460&first_name=Robert&last_name=Evans&phone=18127868164&address_1=606%20North%205th%20Ave&address_2=715%20Utica%20sellersburg%20rd&city=&state=IN&zip=47710&dob_m=&dob_d=&dob_y=&age=30&gender=male&dob=1995-07-08&job_title=
Some House Republicans vote with Democrats to send more aid to Ukraine - YouTube
https://m.youtube.com/watch?v=RMSua6JUWhM
💔 HEARTBREAKING: Michael Bennett's Soul-Stirring "After I'm Gone" Performance! - YouTube
https://m.youtube.com/watch?v=KeO7gOnIX34&list=RDKeO7gOnIX34&start_radio=1&pp=oAcB
Google
https://www.google.com/
Welcome, friend - Inverted Passion
https://invertedpassion.com/
Online Coding Courses & Certifications | W3Schools — W3Schools.com
https://campus.w3schools.com/
Full Access - 45+ Certificates | W3Schools — W3Schools.com
https://campus.w3schools.com/products/w3schools-full-access-course
Full Access - 45+ Certificates | W3Schools — W3Schools.com
https://campus.w3schools.com/products/w3schools-full-access-course#qv41JzyQBGT



Need to collect signatures on documents?
Use the link below to sign up for a free Docusign 30-day trial. No credit card required.
https://docu.ly/androidfreetrial
# Statement of Authorship, Ownership & Attribution

**Principal / Claimed Owner:** Robert Edward Evans  
**Location:** Washington, Indiana (Daviess County), United States  
**Date:** December 17, 2026  
**Associated Developer & Online Handles:** `re1Lucky365`, `adpsnake7-beep`, `adpbetty`, `@VergilLunar`, `@ROBERTEDWARD7518`, `@2RE1DEVELOPER365`, `@SNAKESKIN365`, `@gmail2co`  
**Associated Email Identifiers:** `evansrobert517@gmail.com`, `evansrobert1496@gmail.com`

## 1. Covered Works & Repositories
Robert Edward Evans asserts authorship and/or ownership over the original governance documents, scripts, configurations, and project materials developed across the repositories and workflows listed below:
- `sovereign-global-law-hub`
- `global-recovery-roadmap`
- `one-way-vault`
- `ghidra-mcp-pipeline`
- `gag-order-defense`
- `yt-sponsor-monitor-hub`
- `ldaputils` (fork/tooling extensions)
- `secpolicy-validate`
- Local ingestion, sealing, and tracking scripts (`ingest_and_seal.py`, `unified_diag_pipeline.py`, `master_auto_track.py`, `truth_finder_audit.py`, `backup_git_bundle.sh`)

## 2. Scope & Licensing Boundaries
- **Dual-Licensed Code (`MIT` / `Apache-2.0`):** Designated open-source software artifacts are offered under the MIT License or Apache License, Version 2.0, subject to preserving copyright notices and applicable license conditions.
- **Excluded / Non-Licensed Materials:** Neither open-source license grants authority to hijack or impersonate accounts, misrepresent authorship, redistribute private records or personal data, or use separate creative/studio materials (such as `Brandy-lynn-snyder-studio` or third-party works) outside their express terms.

## 3. Evidentiary Verification Method
- **Cryptographic Digests:** Artifacts, exports, and Git bundles are indexed by `SHA-256` checksums and sealed with read-only permissions (`chmod a-w` / `0444`).
- **Source & Account Records:** Ownership and account history are supported by original repository commits/bundles, local logs, platform account records, and preserved evidentiary exhibits.
sha256sum \
  ingest_and_seal.py \
  test_ingest_and_seal.py \
  secpolicy_validate.go \
  backup_git_bundle.sh \
  > OWNERSHIP_PROOF.sha256
chmod 0444 OWNERSHIP_PROOF.sha256
cat OWNERSHIP_PROOF.sha256
sha256sum \
  ingest_and_seal.py \
  test_ingest_and_seal.py \
  secpolicy_validate.go \
  backup_git_bundle.sh \
  > OWNERSHIP_PROOF.sha256
chmod 0444 OWNERSHIP_PROOF.sha256
cat OWNERSHIP_PROOF.sha256
# Statement of Authorship, Ownership & Attribution

**Principal / Claimed Owner:** Robert Edward Evans  
**Location:** Washington, Indiana (Daviess County), United States  
**Date:** December 17, 2026  
**Associated Developer & Online Handles:** `re1Lucky365`, `adpsnake7-beep`, `adpbetty`, `@VergilLunar`, `@ROBERTEDWARD7518`, `@2RE1DEVELOPER365`, `@SNAKESKIN365`, `@gmail2co`  
**Associated Email Identifiers:** `evansrobert517@gmail.com`, `evansrobert1496@gmail.com`

## 1. Covered Works & Repositories
Robert Edward Evans asserts authorship and/or ownership over the original governance documents, scripts, configurations, and project materials developed across the repositories and workflows listed below:
- `sovereign-global-law-hub`
- `global-recovery-roadmap`
- `one-way-vault`
- `ghidra-mcp-pipeline`
- `gag-order-defense`
- `yt-sponsor-monitor-hub`
- `ldaputils` (fork/tooling extensions)
- `secpolicy-validate`
- Local ingestion, sealing, and tracking scripts (`ingest_and_seal.py`, `unified_diag_pipeline.py`, `master_auto_track.py`, `truth_finder_audit.py`, `backup_git_bundle.sh`)

## 2. Scope & Licensing Boundaries
- **Dual-Licensed Code (`MIT` / `Apache-2.0`):** Designated open-source software artifacts are offered under the MIT License or Apache License, Version 2.0, subject to preserving copyright notices and applicable license conditions.
- **Excluded / Non-Licensed Materials:** Neither open-source license grants authority to hijack or impersonate accounts, misrepresent authorship, redistribute private records or personal data, or use separate creative/studio materials (such as `Brandy-lynn-snyder-studio` or third-party works) outside their express terms.

## 3. Evidentiary Verification Method
- **Cryptographic Digests:** Artifacts, exports, and Git bundles are indexed by `SHA-256` checksums and sealed with read-only permissions (`chmod a-w` / `0444`).
- **Source & Account Records:** Ownership and account history are supported by original repository commits/bundles, local logs, platform account records, and preserved evidentiary exhibits.
bing.com/search?q=For cash app investments and PayPal and Wells Fargo and acorns online banking &form=DEEPSH&shm=co&traffictype=searchharderbfpr&shmgid=D9927CEB8F5DF027FD8DAC75694A9078&mgidx=0&cpltsrchif=1&convid=85bec7fc-2517-4431-a855-762b99c3b3df&convsig=fhm9QeWJ%2FkcGk8Vh68dh9Reb2Z6Mr2oyw7uuJXmmdhw%3D&cw=321&ch=239&darkschemeovr=1&showselans=1&showonly=topv2w&iframeid=cplt_frame_4&turnindex=2&input=Text&anstype=mag&FORM2=ICSBOX&safesearch=strict&csic=1&forcethemeonce=1&ssp=1&cc=us&PC=SANSAAND
https://www.bing.com/search?q=For%20cash%20app%20investments%20and%20PayPal%20and%20Wells%20Fargo%20and%20acorns%20online%20banking%20&form=DEEPSH&shm=co&traffictype=searchharderbfpr&shmgid=D9927CEB8F5DF027FD8DAC75694A9078&mgidx=0&cpltsrchif=1&convid=85bec7fc-2517-4431-a855-762b99c3b3df&convsig=fhm9QeWJ%2FkcGk8Vh68dh9Reb2Z6Mr2oyw7uuJXmmdhw%3D&cw=321&ch=239&darkschemeovr=1&showselans=1&showonly=topv2w&iframeid=cplt_frame_4&turnindex=2&input=Text&anstype=mag&FORM2=ICSBOX&safesearch=strict&csic=1&forcethemeonce=1&ssp=1&cc=us&PC=SANSAAND
lg-twn.provenpixel.com/plp.php?sigd=0_0_0_0_0_320_694.68fd47.tgk9re&zoneid=8165&oadest=youtube.com&clickid=partner-983b8298-e279-4de7-9c98-59b3bf8fb920
https://lg-twn.provenpixel.com/plp.php?sigd=0_0_0_0_0_320_694.68fd47.tgk9re&zoneid=8165&oadest=youtube.com&clickid=partner-983b8298-e279-4de7-9c98-59b3bf8fb920
Google
https://www.google.com/
Contact Us
https://www.youtube.com/t/contact_us?hl=en_US&utm_source=copilot.com
Hybrid format (Most power Free online open source developer's software
https://copilot.microsoft.com/shares/jSWr7cLVLws69vuWX98tG
You’re trying to do two big things at once: ...
https://copilot.microsoft.com/shares/8XJze771zcATnuSnEeQVQ
I need contact email address for thes companies
https://copilot.microsoft.com/shares/rTWPkRKk5jxPDtQyrJ4iY
Samsung Find
https://samsungfind.samsung.com/login
Samsung Pay Benefits - Activating Cashback
https://samsung.joinkudos.com/merchant-redirect?merchant=%7B%22id%22%3A%2294359%22%2C%22name%22%3A%22Samsung%22%2C%22url%22%3A%22samsung.com%22%7D&rewardCoefficient=0&boostMultiplier=2&boostDisplayType=PERCENTAGE&boostShowUpTo=1&boostPreviousAmount=null&pageType=UNKNOWN&isBoostActivation=1&returnURL=https%3A%2F%2Fclick.linksynergy.com%2Ffs-bin%2Fclick%3Fid%3DSfA*TxYfVH0%26offerid%3D1122500.17%26subid%3D0%26type%3D4%26u1%3D5ad341ce47f29e73ba3a05ce6244c7698130ba7c.94359.880abc9b-2664-4217-ba01-8011f5a29cc8%26url%3Dhttps%253A%252F%252Fsamsungfind.samsung.com%252Flogin&isFlashBoost=false&context=BOOST_ACTIVATION&tenant=samsung
Samsung Find
https://samsungfind.samsung.com/?modal=settings
Sign in
https://account.samsung.com/iam/oauth2/authorize?response_type=code&client_id=kv5di1wr19&locale=en-US&countryCode=US&redirect_uri=https%3A%2F%2Fwww.samsung.com%2Faemapi%2Fv6%2Fdata-login%2FafterLogin.us.json&state=GLBit59xz5mdbl&goBackURL=https%3A%2F%2Fwww.samsung.com%2Fus%2Fsupport%2F&scope=
click.linksynergy.com/fs-bin/click?u1=1162600162&id=RS843rWg1v0&offerid=1122500&type=3&subid=0
https://click.linksynergy.com/fs-bin/click?u1=1162600162&id=RS843rWg1v0&offerid=1122500&type=3&subid=0
One account. Any device.
https://account.samsung.com/iam/sign-in/galaxy-device
Support Home | Official Samsung Support US
https://www.samsung.com/us/support/
Microsoft Privacy Statement – Microsoft privacy
https://www.microsoft.com/en-us/privacy/privacystatement?utm_source=copilot.com
lg-zhr.provenpixel.com/plp.php?sigd=980_1609_0_0_0_320_694.d33e50.tga7ew&zoneid=8165&oadest=microsoft.com&clickid=partner-9de86369-e865-4923-aca3-57f02fb6a7e2
https://lg-zhr.provenpixel.com/plp.php?sigd=980_1609_0_0_0_320_694.d33e50.tga7ew&zoneid=8165&oadest=microsoft.com&clickid=partner-9de86369-e865-4923-aca3-57f02fb6a7e2
api-partners.kindred.co/clicks/activate?UserId=f1779ac1-3873-429b-9ebf-f035e4887fff&ConsentString=CQldjZ6QldjZ6AKACBktAaEgAP_gAAAAAGmQg1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAEAAAAA.Ig1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAE&TrackingLink=https%253A%252F%252Flg.provenpixel.com%252Fplp.php%253Fzoneid%253D8165%2526oadest%253Dmicrosoft.com%2526clickid%253Dpartner-9de86369-e865-4923-aca3-57f02fb6a7e2&Source=Android&PartnerId=aa585b02-6da3-422a-1bb7-08dac0dee4f2
https://api-partners.kindred.co/clicks/activate?UserId=f1779ac1-3873-429b-9ebf-f035e4887fff&ConsentString=CQldjZ6QldjZ6AKACBktAaEgAP_gAAAAAGmQg1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAEAAAAA.Ig1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAE&TrackingLink=https%253A%252F%252Flg.provenpixel.com%252Fplp.php%253Fzoneid%253D8165%2526oadest%253Dmicrosoft.com%2526clickid%253Dpartner-9de86369-e865-4923-aca3-57f02fb6a7e2&Source=Android&PartnerId=aa585b02-6da3-422a-1bb7-08dac0dee4f2
Google Play
https://play.google/comment-posting-policy/
Health Insurance Quotes - Affordable Health Plan Options 2026
https://enter.yourpocket.com/
Your Pocket
https://enter.yourpocket.com/?site_id=257&LPGID=1203&sequence_id=21770&forceReload=true&email=kcain0108%40gmail.com&aff_name=WIH%20SMS&aff_id=1705&aff_sub=T4YPGWFyphc260501&aff_sub2=f95010ca&ha_transaction_id=20f9912eaec7457ebfb81e38c7c7a17e&ha_offer_id=8460&first_name=Robert&last_name=Evans&phone=18127868164&address_1=606%20North%205th%20Ave&address_2=715%20Utica%20sellersburg%20rd&city=&state=IN&zip=47710&dob_m=&dob_d=&dob_y=&age=30&gender=male&dob=1995-07-08&job_title=
Some House Republicans vote with Democrats to send more aid to Ukraine - YouTube
https://m.youtube.com/watch?v=RMSua6JUWhM
💔 HEARTBREAKING: Michael Bennett's Soul-Stirring "After I'm Gone" Performance! - YouTube
https://m.youtube.com/watch?v=KeO7gOnIX34&list=RDKeO7gOnIX34&start_radio=1&pp=oAcB
Google
https://www.google.com/
Welcome, friend - Inverted Passion
https://invertedpassion.com/
Online Coding Courses & Certifications | W3Schools — W3Schools.com
https://campus.w3schools.com/
Full Access - 45+ Certificates | W3Schools — W3Schools.com
https://campus.w3schools.com/products/w3schools-full-access-course
Full Access - 45+ Certificates | W3Schools — W3Schools.com
https://campus.w3schools.com/products/w3schools-full-access-course#qv41JzyQBGT



Need to collect signatures on documents?
Use the link below to sign up for a free Docusign 30-day trial. No credit card required.
https://docu.ly/androidfreetrialsha256sum \
  ingest_and_seal.py \
  test_ingest_and_seal.py \
  secpolicy_validate.go \
  backup_git_bundle.sh \
  > OWNERSHIP_PROOF.sha256
chmod 0444 OWNERSHIP_PROOF.sha256
cat OWNERSHIP_PROOF.sha256
bing.com/search?q=For cash app investments and PayPal and Wells Fargo and acorns online banking &form=DEEPSH&shm=co&traffictype=searchharderbfpr&shmgid=D9927CEB8F5DF027FD8DAC75694A9078&mgidx=0&cpltsrchif=1&convid=85bec7fc-2517-4431-a855-762b99c3b3df&convsig=fhm9QeWJ%2FkcGk8Vh68dh9Reb2Z6Mr2oyw7uuJXmmdhw%3D&cw=321&ch=239&darkschemeovr=1&showselans=1&showonly=topv2w&iframeid=cplt_frame_4&turnindex=2&input=Text&anstype=mag&FORM2=ICSBOX&safesearch=strict&csic=1&forcethemeonce=1&ssp=1&cc=us&PC=SANSAAND
https://www.bing.com/search?q=For%20cash%20app%20investments%20and%20PayPal%20and%20Wells%20Fargo%20and%20acorns%20online%20banking%20&form=DEEPSH&shm=co&traffictype=searchharderbfpr&shmgid=D9927CEB8F5DF027FD8DAC75694A9078&mgidx=0&cpltsrchif=1&convid=85bec7fc-2517-4431-a855-762b99c3b3df&convsig=fhm9QeWJ%2FkcGk8Vh68dh9Reb2Z6Mr2oyw7uuJXmmdhw%3D&cw=321&ch=239&darkschemeovr=1&showselans=1&showonly=topv2w&iframeid=cplt_frame_4&turnindex=2&input=Text&anstype=mag&FORM2=ICSBOX&safesearch=strict&csic=1&forcethemeonce=1&ssp=1&cc=us&PC=SANSAAND
lg-twn.provenpixel.com/plp.php?sigd=0_0_0_0_0_320_694.68fd47.tgk9re&zoneid=8165&oadest=youtube.com&clickid=partner-983b8298-e279-4de7-9c98-59b3bf8fb920
https://lg-twn.provenpixel.com/plp.php?sigd=0_0_0_0_0_320_694.68fd47.tgk9re&zoneid=8165&oadest=youtube.com&clickid=partner-983b8298-e279-4de7-9c98-59b3bf8fb920
Google
https://www.google.com/
Contact Us
https://www.youtube.com/t/contact_us?hl=en_US&utm_source=copilot.com
Hybrid format (Most power Free online open source developer's software
https://copilot.microsoft.com/shares/jSWr7cLVLws69vuWX98tG
You’re trying to do two big things at once: ...
https://copilot.microsoft.com/shares/8XJze771zcATnuSnEeQVQ
I need contact email address for thes companies
https://copilot.microsoft.com/shares/rTWPkRKk5jxPDtQyrJ4iY
Samsung Find
https://samsungfind.samsung.com/login
Samsung Pay Benefits - Activating Cashback
https://samsung.joinkudos.com/merchant-redirect?merchant=%7B%22id%22%3A%2294359%22%2C%22name%22%3A%22Samsung%22%2C%22url%22%3A%22samsung.com%22%7D&rewardCoefficient=0&boostMultiplier=2&boostDisplayType=PERCENTAGE&boostShowUpTo=1&boostPreviousAmount=null&pageType=UNKNOWN&isBoostActivation=1&returnURL=https%3A%2F%2Fclick.linksynergy.com%2Ffs-bin%2Fclick%3Fid%3DSfA*TxYfVH0%26offerid%3D1122500.17%26subid%3D0%26type%3D4%26u1%3D5ad341ce47f29e73ba3a05ce6244c7698130ba7c.94359.880abc9b-2664-4217-ba01-8011f5a29cc8%26url%3Dhttps%253A%252F%252Fsamsungfind.samsung.com%252Flogin&isFlashBoost=false&context=BOOST_ACTIVATION&tenant=samsung
Samsung Find
https://samsungfind.samsung.com/?modal=settings
Sign in
https://account.samsung.com/iam/oauth2/authorize?response_type=code&client_id=kv5di1wr19&locale=en-US&countryCode=US&redirect_uri=https%3A%2F%2Fwww.samsung.com%2Faemapi%2Fv6%2Fdata-login%2FafterLogin.us.json&state=GLBit59xz5mdbl&goBackURL=https%3A%2F%2Fwww.samsung.com%2Fus%2Fsupport%2F&scope=
click.linksynergy.com/fs-bin/click?u1=1162600162&id=RS843rWg1v0&offerid=1122500&type=3&subid=0
https://click.linksynergy.com/fs-bin/click?u1=1162600162&id=RS843rWg1v0&offerid=1122500&type=3&subid=0
One account. Any device.
https://account.samsung.com/iam/sign-in/galaxy-device
Support Home | Official Samsung Support US
https://www.samsung.com/us/support/
Microsoft Privacy Statement – Microsoft privacy
https://www.microsoft.com/en-us/privacy/privacystatement?utm_source=copilot.com
lg-zhr.provenpixel.com/plp.php?sigd=980_1609_0_0_0_320_694.d33e50.tga7ew&zoneid=8165&oadest=microsoft.com&clickid=partner-9de86369-e865-4923-aca3-57f02fb6a7e2
https://lg-zhr.provenpixel.com/plp.php?sigd=980_1609_0_0_0_320_694.d33e50.tga7ew&zoneid=8165&oadest=microsoft.com&clickid=partner-9de86369-e865-4923-aca3-57f02fb6a7e2
api-partners.kindred.co/clicks/activate?UserId=f1779ac1-3873-429b-9ebf-f035e4887fff&ConsentString=CQldjZ6QldjZ6AKACBktAaEgAP_gAAAAAGmQg1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAEAAAAA.Ig1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAE&TrackingLink=https%253A%252F%252Flg.provenpixel.com%252Fplp.php%253Fzoneid%253D8165%2526oadest%253Dmicrosoft.com%2526clickid%253Dpartner-9de86369-e865-4923-aca3-57f02fb6a7e2&Source=Android&PartnerId=aa585b02-6da3-422a-1bb7-08dac0dee4f2
https://api-partners.kindred.co/clicks/activate?UserId=f1779ac1-3873-429b-9ebf-f035e4887fff&ConsentString=CQldjZ6QldjZ6AKACBktAaEgAP_gAAAAAGmQg1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAEAAAAA.Ig1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAE&TrackingLink=https%253A%252F%252Flg.provenpixel.com%252Fplp.php%253Fzoneid%253D8165%2526oadest%253Dmicrosoft.com%2526clickid%253Dpartner-9de86369-e865-4923-aca3-57f02fb6a7e2&Source=Android&PartnerId=aa585b02-6da3-422a-1bb7-08dac0dee4f2
Google Play
https://play.google/comment-posting-policy/
Health Insurance Quotes - Affordable Health Plan Options 2026
https://enter.yourpocket.com/
Your Pocket
https://enter.yourpocket.com/?site_id=257&LPGID=1203&sequence_id=21770&forceReload=true&email=kcain0108%40gmail.com&aff_name=WIH%20SMS&aff_id=1705&aff_sub=T4YPGWFyphc260501&aff_sub2=f95010ca&ha_transaction_id=20f9912eaec7457ebfb81e38c7c7a17e&ha_offer_id=8460&first_name=Robert&last_name=Evans&phone=18127868164&address_1=606%20North%205th%20Ave&address_2=715%20Utica%20sellersburg%20rd&city=&state=IN&zip=47710&dob_m=&dob_d=&dob_y=&age=30&gender=male&dob=1995-07-08&job_title=
Some House Republicans vote with Democrats to send more aid to Ukraine - YouTube
https://m.youtube.com/watch?v=RMSua6JUWhM
💔 HEARTBREAKING: Michael Bennett's Soul-Stirring "After I'm Gone" Performance! - YouTube
https://m.youtube.com/watch?v=KeO7gOnIX34&list=RDKeO7gOnIX34&start_radio=1&pp=oAcB
Google
https://www.google.com/
Welcome, friend - Inverted Passion
https://invertedpassion.com/
Online Coding Courses & Certifications | W3Schools — W3Schools.com
https://campus.w3schools.com/
Full Access - 45+ Certificates | W3Schools — W3Schools.com
https://campus.w3schools.com/products/w3schools-full-access-course
Full Access - 45+ Certificates | W3Schools — W3Schools.com
https://campus.w3schools.com/products/w3schools-full-access-course#qv41JzyQBGT



Need to collect signatures on documents?
Use the link below to sign up for a free Docusign 30-day trial. No credit card required.
https://docu.ly/androidfreetrial
# Statement of Authorship, Ownership & Attribution

**Principal / Claimed Owner:** Robert Edward Evans  
**Location:** Washington, Indiana (Daviess County), United States  
**Date:** December 17, 2026  
**Associated Developer & Online Handles:** `re1Lucky365`, `adpsnake7-beep`, `adpbetty`, `@VergilLunar`, `@ROBERTEDWARD7518`, `@2RE1DEVELOPER365`, `@SNAKESKIN365`, `@gmail2co`  
**Associated Email Identifiers:** `evansrobert517@gmail.com`, `evansrobert1496@gmail.com`

## 1. Covered Works & Repositories
Robert Edward Evans asserts authorship and/or ownership over the original governance documents, scripts, configurations, and project materials developed across the repositories and workflows listed below:
- `sovereign-global-law-hub`
- `global-recovery-roadmap`
- `one-way-vault`
- `ghidra-mcp-pipeline`
- `gag-order-defense`
- `yt-sponsor-monitor-hub`
- `ldaputils` (fork/tooling extensions)
- `secpolicy-validate`
- Local ingestion, sealing, and tracking scripts (`ingest_and_seal.py`, `unified_diag_pipeline.py`, `master_auto_track.py`, `truth_finder_audit.py`, `backup_git_bundle.sh`)

## 2. Scope & Licensing Boundaries
- **Dual-Licensed Code (`MIT` / `Apache-2.0`):** Designated open-source software artifacts are offered under the MIT License or Apache License, Version 2.0, subject to preserving copyright notices and applicable license conditions.
- **Excluded / Non-Licensed Materials:** Neither open-source license grants authority to hijack or impersonate accounts, misrepresent authorship, redistribute private records or personal data, or use separate creative/studio materials (such as `Brandy-lynn-snyder-studio` or third-party works) outside their express terms.

## 3. Evidentiary Verification Method
- **Cryptographic Digests:** Artifacts, exports, and Git bundles are indexed by `SHA-256` checksums and sealed with read-only permissions (`chmod a-w` / `0444`).
- **Source & Account Records:** Ownership and account history are supported by original repository commits/bundles, local logs, platform account records, and preserved evidentiary exhibits.
sha256sum \
  ingest_and_seal.py \
  test_ingest_and_seal.py \
  secpolicy_validate.go \
  backup_git_bundle.sh \
  > OWNERSHIP_PROOF.sha256
chmod 0444 OWNERSHIP_PROOF.sha256
cat OWNERSHIP_PROOF.sha256
Cryptographic Key Hierarchy & Custody Policy
Owner / Principal Authority: Robert Edward Evans (re1Lucky365, adpsnake7-beep, adpbetty)
Effective Date: December 17, 2026
Scope: Cryptographic signing, release sealing, database encryption key management, and isolated runtime execution across authorized repositories and local pipelines.
1. Key Hierarchy Tiers
Tier 0 — Master Root Authority (Offline / Hardware-Backed)
Purpose: Authorizes, certifies, and revokes subordinate signing keys, trust anchors, and high-assurance custody records.
Storage & Custody: Kept strictly offline and/or on hardware-backed security modules under the direct control of Robert Edward Evans. Never stored in Git repositories, cloud environment variables, or CI/CD runners.
Usage: Invoked deliberately for major trust-anchor rotations, key revocations, or high-integrity archive sealing—never by routine background daemons.
Tier 1 — Signing & Attestation Keys (SSH / GPG / Release Digests)
Purpose: Signs Git commits, release tags, and SHA-256 checksum manifests (such as sealed .bundle backups and one-way-vault outputs) to verify authenticity and integrity.
Storage & Custody: Protected with strong passphrases or hardware keys; public keys may be published where needed for verification, while private signing keys never enter plaintext files or commit history.
Rotation & Revocation: Rotated on a regular schedule or immediately upon any suspected account or endpoint compromise.
Tier 2 — Operational & Ephemeral Keys (OIDC / KMS / Session Credentials)
Purpose: Authenticates short-lived CI/CD workflows (via OpenID Connect), manages database encryption at rest (via cloud KMS/HSM), and isolates runtime environments (systemd / containers).
Storage & Custody: Injected at runtime through GitHub Environment Secrets, KMS/HSM policies, or isolated service configurations—never hardcoded in scripts, schemas, or logs.
Scope & Lifetime: Scoped to the minimum necessary environment (staging or production) and task, with short lifetimes or automatic rotation.
2. Database, Storage & Sealing Rules
1. Encryption at Rest & In Transit: Primary databases, replicas, backups/snapshots, and encrypted local vaults use strong encryption at rest (such as AES-256 / TDE) and strict TLS in transit (sslmode=verify-full or engine equivalent).
2. SHA-256 Checksums & Immutability: Every sealed manifest, release archive, or Git bundle records a SHA-256 digest and uses read-only permissions (chmod a-w) where applicable so prior records are not overwritten.
3. Strict Separation of Secrets & PII: Passwords, recovery codes, private keys, SSNs, DOBs, and banking credentials are strictly excluded from repositories, workflow logs, and unencrypted storage.
3. Compromise Response & Revocation
1. Immediate Containment: If any account, device, or key is suspected of compromise, revoke active tokens/sessions/keys, rotate affected Tier 1 and Tier 2 credentials, and re-verify branch protection and collaborators.
2. Factual Logging: Record what occurred, when (UTC), which identifiers or artifacts were affected, and the resulting SHA-256 hashes in your private evidence/recovery log without altering immutable historical records.
3. Legal & Platform Escalation: Handle account recovery through official platform support and address legal or identity-theft matters through law enforcement, agencies, and legal counsel.
Access Control & Security Governance Policy
Owner / Principal Authority: Robert Edward Evans (re1Lucky365, adpsnake7-beep, adpbetty)
Effective Date: December 17, 2026
Scope: Authorized repositories, local ingestion pipelines, and governance archives (sovereign-global-law-hub, global-recovery-roadmap, one-way-vault, yt-sponsor-monitor-hub, ldaputils, secpolicy-validate, and client-separated creative work such as Brandy-lynn-snyder-studio).
1. Core Principles (Default Deny & Least Privilege)
1. Default Deny: Access to repositories, branches, deployment environments, secrets, and local vault directories is denied by default unless explicitly granted to a documented identity or role.
2. Minimum Necessary Scope: Every human account, CI/CD runner, service principal, and automated script (ingest_and_seal.py, unified_diag_pipeline.py, master_auto_track.py, truth_finder_audit.py) must operate with only the permissions, network paths, and filesystem mounts required for its assigned task.
3. Project Isolation: Internal security, legal-documentation, and recovery-tracking repositories must remain strictly separated from public-facing storefronts or client/creative repositories (such as Brandy-lynn-snyder-studio).
2. GitHub Repository & Branch Protection
1. Protected Branches (main & Release Branches):
Require pull requests and passing CI status checks before merge.
Require signed commits (SSH or GPG) where configured.
Block force pushes, branch deletions, and unauthorized history rewrites.
2. GitHub Environments & Approval Gates:
Maintain separate staging and production environments.
Require manual reviewer approval before production deployments or migrations execute.
3. Supply-Chain & Secret Hygiene:
Enable Dependabot, Secret Scanning (with push protection), CodeQL, Gitleaks, and Semgrep.
Never commit passwords, API keys, recovery codes, SSNs, DOBs, or raw banking credentials into source code, commits, or workflow logs.
Authenticate GitHub Actions to cloud providers via OpenID Connect (OIDC) instead of long-lived static keys.
3. Cryptographic & Database Controls
1. Key Hierarchy Separation:
Tier 0 (Master Root Authority): Offline / hardware-backed custody retained strictly by the Principal; never stored in repositories or CI/CD variables.
Tier 1 (Signing & Attestation): SSH/GPG commit-signing keys and release manifest signing keys, rotated on schedule or immediately upon suspected compromise.
Tier 2 (Operational / Ephemeral): Short-lived OIDC tokens and cloud KMS/HSM keys scoped narrowly to specific environments.
2. Encryption at Rest & In Transit:
Enable AES-256 / TDE encryption at rest across primary databases, read replicas, temporary storage, and automated backups/snapshots.
Enforce strict TLS in transit (sslmode=verify-full or engine equivalent) for all application and CI/CD migration connections.
3. Immutability & Integrity:
Sealed outputs and backup manifests must include a verified SHA-256 checksum and be locked down with read-only permissions (chmod a-w / 0440 where applicable).
4. Offline Execution & Sandbox Boundaries
1. Network Isolation: Offline ingestion and sealing services run with zero network egress (PrivateNetwork=yes under systemd or network_mode: "none" in containers).
2. Filesystem Lockdown: Enforce ProtectSystem=strict, ProtectHome=yes, NoNewPrivileges=yes, read-only root filesystems, and explicit ReadWritePaths restricted strictly to vault databases and sealed manifest directories.
3. Resource Limits: Apply explicit memory and CPU ceilings (MemoryMax, CPUQuota) to prevent runaway processes or resource exhaustion.
5. Auditability, Revocation & Lawful Boundaries
1. Periodic Access Audits: Regularly review GitHub collaborator lists, outside collaborators, personal access tokens, SSH/GPG keys, and authorized OAuth/GitHub Apps. Remove any unfamiliar or unnecessary access immediately.
2. Authorized Scope Only: All repository governance, security auditing, and evidence indexing apply strictly to accounts, systems, and data owned by Robert Edward Evans or covered by explicit authorization.
3. Proper Legal Channels: Factual logs, timelines, and SHA-256-hashed manifests serve internal organization and documentation; legal determinations, subpoenas, and enforcement actions belong exclusively to qualified legal counsel, courts, and lawful authorities.
6. Licensing Scope
Designated open-source code artifacts are dual-licensed under the MIT License and the Apache License, Version 2.0.
Private evidentiary records, personal identifying information, third-party dependencies, and separately licensed creative works are excluded from open-source licensing.
Claimant Legal Name: Robert Edward Evans
Location: Washington, Indiana, USA
Contact Email: [insert secure contact email]
Relationship to Rights: Copyright Owner / Self

Item 1
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note, e.g., unauthorized use of photo or exposed email]

Item 2
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note]
Claimant Legal Name: Robert Edward Evans
Location: Washington, Indiana, USA
Contact Email: [insert secure contact email]
Relationship to Rights: Copyright Owner / Self

Item 1
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note, e.g., unauthorized use of photo or exposed email]

Item 2
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note]

0Cryptographic Key Hierarchy & Custody Policy
Owner / Principal Authority: Robert Edward Evans (re1Lucky365, adpsnake7-beep, adpbetty)
Effective Date: December 17, 2026
Scope: Cryptographic signing, release sealing, database encryption key management, and isolated runtime execution across authorized repositories and local pipelines.
1. Key Hierarchy Tiers
Tier 0 — Master Root Authority (Offline / Hardware-Backed)
Purpose: Authorizes, certifies, and revokes subordinate signing keys, trust anchors, and high-assurance custody records.
Storage & Custody: Kept strictly offline and/or on hardware-backed security modules under the direct control of Robert Edward Evans. Never stored in Git repositories, cloud environment variables, or CI/CD runners.
Usage: Invoked deliberately for major trust-anchor rotations, key revocations, or high-integrity archive sealing—never by routine background daemons.
Tier 1 — Signing & Attestation Keys (SSH / GPG / Release Digests)
Purpose: Signs Git commits, release tags, and SHA-256 checksum manifests (such as sealed .bundle backups and one-way-vault outputs) to verify authenticity and integrity.
Storage & Custody: Protected with strong passphrases or hardware keys; public keys may be published where needed for verification, while private signing keys never enter plaintext files or commit history.
Rotation & Revocation: Rotated on a regular schedule or immediately upon any suspected account or endpoint compromise.
Tier 2 — Operational & Ephemeral Keys (OIDC / KMS / Session Credentials)
Purpose: Authenticates short-lived CI/CD workflows (via OpenID Connect), manages database encryption at rest (via cloud KMS/HSM), and isolates runtime environments (systemd / containers).
Storage & Custody: Injected at runtime through GitHub Environment Secrets, KMS/HSM policies, or isolated service configurations—never hardcoded in scripts, schemas, or logs.
Scope & Lifetime: Scoped to the minimum necessary environment (staging or production) and task, with short lifetimes or automatic rotation.
2. Database, Storage & Sealing Rules
1. Encryption at Rest & In Transit: Primary databases, replicas, backups/snapshots, and encrypted local vaults use strong encryption at rest (such as AES-256 / TDE) and strict TLS in transit (sslmode=verify-full or engine equivalent).
2. SHA-256 Checksums & Immutability: Every sealed manifest, release archive, or Git bundle records a SHA-256 digest and uses read-only permissions (chmod a-w) where applicable so prior records are not overwritten.
3. Strict Separation of Secrets & PII: Passwords, recovery codes, private keys, SSNs, DOBs, and banking credentials are strictly excluded from repositories, workflow logs, and unencrypted storage.
3. Compromise Response & Revocation
1. Immediate Containment: If any account, device, or key is suspected of compromise, revoke active tokens/sessions/keys, rotate affected Tier 1 and Tier 2 credentials, and re-verify branch protection and collaborators.
2. Factual Logging: Record what occurred, when (UTC), which identifiers or artifacts were affected, and the resulting SHA-256 hashes in your private evidence/recovery log without altering immutable historical records.
3. Legal & Platform Escalation: Handle account recovery through official platform support and address legal or identity-theft matters through law enforcement, agencies, and legal counsel.
Access Control & Security Governance Policy
Owner / Principal Authority: Robert Edward Evans (re1Lucky365, adpsnake7-beep, adpbetty)
Effective Date: December 17, 2026
Scope: Authorized repositories, local ingestion pipelines, and governance archives (sovereign-global-law-hub, global-recovery-roadmap, one-way-vault, yt-sponsor-monitor-hub, ldaputils, secpolicy-validate, and client-separated creative work such as Brandy-lynn-snyder-studio).
1. Core Principles (Default Deny & Least Privilege)
1. Default Deny: Access to repositories, branches, deployment environments, secrets, and local vault directories is denied by default unless explicitly granted to a documented identity or role.
2. Minimum Necessary Scope: Every human account, CI/CD runner, service principal, and automated script (ingest_and_seal.py, unified_diag_pipeline.py, master_auto_track.py, truth_finder_audit.py) must operate with only the permissions, network paths, and filesystem mounts required for its assigned task.
3. Project Isolation: Internal security, legal-documentation, and recovery-tracking repositories must remain strictly separated from public-facing storefronts or client/creative repositories (such as Brandy-lynn-snyder-studio).
2. GitHub Repository & Branch Protection
1. Protected Branches (main & Release Branches):
Require pull requests and passing CI status checks before merge.
Require signed commits (SSH or GPG) where configured.
Block force pushes, branch deletions, and unauthorized history rewrites.
2. GitHub Environments & Approval Gates:
Maintain separate staging and production environments.
Require manual reviewer approval before production deployments or migrations execute.
3. Supply-Chain & Secret Hygiene:
Enable Dependabot, Secret Scanning (with push protection), CodeQL, Gitleaks, and Semgrep.
Never commit passwords, API keys, recovery codes, SSNs, DOBs, or raw banking credentials into source code, commits, or workflow logs.
Authenticate GitHub Actions to cloud providers via OpenID Connect (OIDC) instead of long-lived static keys.
3. Cryptographic & Database Controls
1. Key Hierarchy Separation:
Tier 0 (Master Root Authority): Offline / hardware-backed custody retained strictly by the Principal; never stored in repositories or CI/CD variables.
Tier 1 (Signing & Attestation): SSH/GPG commit-signing keys and release manifest signing keys, rotated on schedule or immediately upon suspected compromise.
Tier 2 (Operational / Ephemeral): Short-lived OIDC tokens and cloud KMS/HSM keys scoped narrowly to specific environments.
2. Encryption at Rest & In Transit:
Enable AES-256 / TDE encryption at rest across primary databases, read replicas, temporary storage, and automated backups/snapshots.
Enforce strict TLS in transit (sslmode=verify-full or engine equivalent) for all application and CI/CD migration connections.
3. Immutability & Integrity:
Sealed outputs and backup manifests must include a verified SHA-256 checksum and be locked down with read-only permissions (chmod a-w / 0440 where applicable).
4. Offline Execution & Sandbox Boundaries
1. Network Isolation: Offline ingestion and sealing services run with zero network egress (PrivateNetwork=yes under systemd or network_mode: "none" in containers).
2. Filesystem Lockdown: Enforce ProtectSystem=strict, ProtectHome=yes, NoNewPrivileges=yes, read-only root filesystems, and explicit ReadWritePaths restricted strictly to vault databases and sealed manifest directories.
3. Resource Limits: Apply explicit memory and CPU ceilings (MemoryMax, CPUQuota) to prevent runaway processes or resource exhaustion.
5. Auditability, Revocation & Lawful Boundaries
1. Periodic Access Audits: Regularly review GitHub collaborator lists, outside collaborators, personal access tokens, SSH/GPG keys, and authorized OAuth/GitHub Apps. Remove any unfamiliar or unnecessary access immediately.
2. Authorized Scope Only: All repository governance, security auditing, and evidence indexing apply strictly to accounts, systems, and data owned by Robert Edward Evans or covered by explicit authorization.
3. Proper Legal Channels: Factual logs, timelines, and SHA-256-hashed manifests serve internal organization and documentation; legal determinations, subpoenas, and enforcement actions belong exclusively to qualified legal counsel, courts, and lawful authorities.
6. Licensing Scope
Designated open-source code artifacts are dual-licensed under the MIT License and the Apache License, Version 2.0.
Private evidentiary records, personal identifying information, third-party dependencies, and separately licensed creative works are excluded from open-source licensing.
Claimant Legal Name: Robert Edward Evans
Location: Washington, Indiana, USA
Contact Email: [insert secure contact email]
Relationship to Rights: Copyright Owner / Self

Item 1
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note, e.g., unauthorized use of photo or exposed email]

Item 2
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note]
Claimant Legal Name: Robert Edward Evans
Location: Washington, Indiana, USA
Contact Email: [insert secure contact email]
Relationship to Rights: Copyright Owner / Self

Item 1
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note, e.g., unauthorized use of photo or exposed email]

Item 2
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note]

maCryptographic Key Hierarchy & Custody Policy
Owner / Principal Authority: Robert Edward Evans (re1Lucky365, adpsnake7-beep, adpbetty)
Effective Date: December 17, 2026
Scope: Cryptographic signing, release sealing, database encryption key management, and isolated runtime execution across authorized repositories and local pipelines.
1. Key Hierarchy Tiers
Tier 0 — Master Root Authority (Offline / Hardware-Backed)
Purpose: Authorizes, certifies, and revokes subordinate signing keys, trust anchors, and high-assurance custody records.
Storage & Custody: Kept strictly offline and/or on hardware-backed security modules under the direct control of Robert Edward Evans. Never stored in Git repositories, cloud environment variables, or CI/CD runners.
Usage: Invoked deliberately for major trust-anchor rotations, key revocations, or high-integrity archive sealing—never by routine background daemons.
Tier 1 — Signing & Attestation Keys (SSH / GPG / Release Digests)
Purpose: Signs Git commits, release tags, and SHA-256 checksum manifests (such as sealed .bundle backups and one-way-vault outputs) to verify authenticity and integrity.
Storage & Custody: Protected with strong passphrases or hardware keys; public keys may be published where needed for verification, while private signing keys never enter plaintext files or commit history.
Rotation & Revocation: Rotated on a regular schedule or immediately upon any suspected account or endpoint compromise.
Tier 2 — Operational & Ephemeral Keys (OIDC / KMS / Session Credentials)
Purpose: Authenticates short-lived CI/CD workflows (via OpenID Connect), manages database encryption at rest (via cloud KMS/HSM), and isolates runtime environments (systemd / containers).
Storage & Custody: Injected at runtime through GitHub Environment Secrets, KMS/HSM policies, or isolated service configurations—never hardcoded in scripts, schemas, or logs.
Scope & Lifetime: Scoped to the minimum necessary environment (staging or production) and task, with short lifetimes or automatic rotation.
2. Database, Storage & Sealing Rules
1. Encryption at Rest & In Transit: Primary databases, replicas, backups/snapshots, and encrypted local vaults use strong encryption at rest (such as AES-256 / TDE) and strict TLS in transit (sslmode=verify-full or engine equivalent).
2. SHA-256 Checksums & Immutability: Every sealed manifest, release archive, or Git bundle records a SHA-256 digest and uses read-only permissions (chmod a-w) where applicable so prior records are not overwritten.
3. Strict Separation of Secrets & PII: Passwords, recovery codes, private keys, SSNs, DOBs, and banking credentials are strictly excluded from repositories, workflow logs, and unencrypted storage.
3. Compromise Response & Revocation
1. Immediate Containment: If any account, device, or key is suspected of compromise, revoke active tokens/sessions/keys, rotate affected Tier 1 and Tier 2 credentials, and re-verify branch protection and collaborators.
2. Factual Logging: Record what occurred, when (UTC), which identifiers or artifacts were affected, and the resulting SHA-256 hashes in your private evidence/recovery log without altering immutable historical records.
3. Legal & Platform Escalation: Handle account recovery through official platform support and address legal or identity-theft matters through law enforcement, agencies, and legal counsel.
Access Control & Security Governance Policy
Owner / Principal Authority: Robert Edward Evans (re1Lucky365, adpsnake7-beep, adpbetty)
Effective Date: December 17, 2026
Scope: Authorized repositories, local ingestion pipelines, and governance archives (sovereign-global-law-hub, global-recovery-roadmap, one-way-vault, yt-sponsor-monitor-hub, ldaputils, secpolicy-validate, and client-separated creative work such as Brandy-lynn-snyder-studio).
1. Core Principles (Default Deny & Least Privilege)
1. Default Deny: Access to repositories, branches, deployment environments, secrets, and local vault directories is denied by default unless explicitly granted to a documented identity or role.
2. Minimum Necessary Scope: Every human account, CI/CD runner, service principal, and automated script (ingest_and_seal.py, unified_diag_pipeline.py, master_auto_track.py, truth_finder_audit.py) must operate with only the permissions, network paths, and filesystem mounts required for its assigned task.
3. Project Isolation: Internal security, legal-documentation, and recovery-tracking repositories must remain strictly separated from public-facing storefronts or client/creative repositories (such as Brandy-lynn-snyder-studio).
2. GitHub Repository & Branch Protection
1. Protected Branches (main & Release Branches):
Require pull requests and passing CI status checks before merge.
Require signed commits (SSH or GPG) where configured.
Block force pushes, branch deletions, and unauthorized history rewrites.
2. GitHub Environments & Approval Gates:
Maintain separate staging and production environments.
Require manual reviewer approval before production deployments or migrations execute.
3. Supply-Chain & Secret Hygiene:
Enable Dependabot, Secret Scanning (with push protection), CodeQL, Gitleaks, and Semgrep.
Never commit passwords, API keys, recovery codes, SSNs, DOBs, or raw banking credentials into source code, commits, or workflow logs.
Authenticate GitHub Actions to cloud providers via OpenID Connect (OIDC) instead of long-lived static keys.
3. Cryptographic & Database Controls
1. Key Hierarchy Separation:
Tier 0 (Master Root Authority): Offline / hardware-backed custody retained strictly by the Principal; never stored in repositories or CI/CD variables.
Tier 1 (Signing & Attestation): SSH/GPG commit-signing keys and release manifest signing keys, rotated on schedule or immediately upon suspected compromise.
Tier 2 (Operational / Ephemeral): Short-lived OIDC tokens and cloud KMS/HSM keys scoped narrowly to specific environments.
2. Encryption at Rest & In Transit:
Enable AES-256 / TDE encryption at rest across primary databases, read replicas, temporary storage, and automated backups/snapshots.
Enforce strict TLS in transit (sslmode=verify-full or engine equivalent) for all application and CI/CD migration connections.
3. Immutability & Integrity:
Sealed outputs and backup manifests must include a verified SHA-256 checksum and be locked down with read-only permissions (chmod a-w / 0440 where applicable).
4. Offline Execution & Sandbox Boundaries
1. Network Isolation: Offline ingestion and sealing services run with zero network egress (PrivateNetwork=yes under systemd or network_mode: "none" in containers).
2. Filesystem Lockdown: Enforce ProtectSystem=strict, ProtectHome=yes, NoNewPrivileges=yes, read-only root filesystems, and explicit ReadWritePaths restricted strictly to vault databases and sealed manifest directories.
3. Resource Limits: Apply explicit memory and CPU ceilings (MemoryMax, CPUQuota) to prevent runaway processes or resource exhaustion.
5. Auditability, Revocation & Lawful Boundaries
1. Periodic Access Audits: Regularly review GitHub collaborator lists, outside collaborators, personal access tokens, SSH/GPG keys, and authorized OAuth/GitHub Apps. Remove any unfamiliar or unnecessary access immediately.
2. Authorized Scope Only: All repository governance, security auditing, and evidence indexing apply strictly to accounts, systems, and data owned by Robert Edward Evans or covered by explicit authorization.
3. Proper Legal Channels: Factual logs, timelines, and SHA-256-hashed manifests serve internal organization and documentation; legal determinations, subpoenas, and enforcement actions belong exclusively to qualified legal counsel, courts, and lawful authorities.
6. Licensing Scope
Designated open-source code artifacts are dual-licensed under the MIT License and the Apache License, Version 2.0.
Private evidentiary records, personal identifying information, third-party dependencies, and separately licensed creative works are excluded from open-source licensing.
Claimant Legal Name: Robert Edward Evans
Location: Washington, Indiana, USA
Contact Email: [insert secure contact email]
Relationship to Rights: Copyright Owner / Self

Item 1
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note, e.g., unauthorized use of photo or exposed email]

Item 2
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note]
Claimant Legal Name: Robert Edward Evans
Location: Washington, Indiana, USA
Contact Email: [insert secure contact email]
Relationship to Rights: Copyright Owner / Self

Item 1
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note, e.g., unauthorized use of photo or exposed email]

Item 2
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note]

Cryptographic Key Hierarchy & Custody Policy
Owner / Principal Authority: Robert Edward Evans (re1Lucky365, adpsnake7-beep, adpbetty)
Effective Date: December 17, 2026
Scope: Cryptographic signing, release sealing, database encryption key management, and isolated runtime execution across authorized repositories and local pipelines.
1. Key Hierarchy Tiers
Tier 0 — Master Root Authority (Offline / Hardware-Backed)
Purpose: Authorizes, certifies, and revokes subordinate signing keys, trust anchors, and high-assurance custody records.
Storage & Custody: Kept strictly offline and/or on hardware-backed security modules under the direct control of Robert Edward Evans. Never stored in Git repositories, cloud environment variables, or CI/CD runners.
Usage: Invoked deliberately for major trust-anchor rotations, key revocations, or high-integrity archive sealing—never by routine background daemons.
Tier 1 — Signing & Attestation Keys (SSH / GPG / Release Digests)
Purpose: Signs Git commits, release tags, and SHA-256 checksum manifests (such as sealed .bundle backups and one-way-vault outputs) to verify authenticity and integrity.
Storage & Custody: Protected with strong passphrases or hardware keys; public keys may be published where needed for verification, while private signing keys never enter plaintext files or commit history.
Rotation & Revocation: Rotated on a regular schedule or immediately upon any suspected account or endpoint compromise.
Tier 2 — Operational & Ephemeral Keys (OIDC / KMS / Session Credentials)
Purpose: Authenticates short-lived CI/CD workflows (via OpenID Connect), manages database encryption at rest (via cloud KMS/HSM), and isolates runtime environments (systemd / containers).
Storage & Custody: Injected at runtime through GitHub Environment Secrets, KMS/HSM policies, or isolated service configurations—never hardcoded in scripts, schemas, or logs.
Scope & Lifetime: Scoped to the minimum necessary environment (staging or production) and task, with short lifetimes or automatic rotation.
2. Database, Storage & Sealing Rules
1. Encryption at Rest & In Transit: Primary databases, replicas, backups/snapshots, and encrypted local vaults use strong encryption at rest (such as AES-256 / TDE) and strict TLS in transit (sslmode=verify-full or engine equivalent).
2. SHA-256 Checksums & Immutability: Every sealed manifest, release archive, or Git bundle records a SHA-256 digest and uses read-only permissions (chmod a-w) where applicable so prior records are not overwritten.
3. Strict Separation of Secrets & PII: Passwords, recovery codes, private keys, SSNs, DOBs, and banking credentials are strictly excluded from repositories, workflow logs, and unencrypted storage.
3. Compromise Response & Revocation
1. Immediate Containment: If any account, device, or key is suspected of compromise, revoke active tokens/sessions/keys, rotate affected Tier 1 and Tier 2 credentials, and re-verify branch protection and collaborators.
2. Factual Logging: Record what occurred, when (UTC), which identifiers or artifacts were affected, and the resulting SHA-256 hashes in your private evidence/recovery log without altering immutable historical records.
3. Legal & Platform Escalation: Handle account recovery through official platform support and address legal or identity-theft matters through law enforcement, agencies, and legal counsel.
Access Control & Security Governance Policy
Owner / Principal Authority: Robert Edward Evans (re1Lucky365, adpsnake7-beep, adpbetty)
Effective Date: December 17, 2026
Scope: Authorized repositories, local ingestion pipelines, and governance archives (sovereign-global-law-hub, global-recovery-roadmap, one-way-vault, yt-sponsor-monitor-hub, ldaputils, secpolicy-validate, and client-separated creative work such as Brandy-lynn-snyder-studio).
1. Core Principles (Default Deny & Least Privilege)
1. Default Deny: Access to repositories, branches, deployment environments, secrets, and local vault directories is denied by default unless explicitly granted to a documented identity or role.
2. Minimum Necessary Scope: Every human account, CI/CD runner, service principal, and automated script (ingest_and_seal.py, unified_diag_pipeline.py, master_auto_track.py, truth_finder_audit.py) must operate with only the permissions, network paths, and filesystem mounts required for its assigned task.
3. Project Isolation: Internal security, legal-documentation, and recovery-tracking repositories must remain strictly separated from public-facing storefronts or client/creative repositories (such as Brandy-lynn-snyder-studio).
2. GitHub Repository & Branch Protection
1. Protected Branches (main & Release Branches):
Require pull requests and passing CI status checks before merge.
Require signed commits (SSH or GPG) where configured.
Block force pushes, branch deletions, and unauthorized history rewrites.
2. GitHub Environments & Approval Gates:
Maintain separate staging and production environments.
Require manual reviewer approval before production deployments or migrations execute.
3. Supply-Chain & Secret Hygiene:
Enable Dependabot, Secret Scanning (with push protection), CodeQL, Gitleaks, and Semgrep.
Never commit passwords, API keys, recovery codes, SSNs, DOBs, or raw banking credentials into source code, commits, or workflow logs.
Authenticate GitHub Actions to cloud providers via OpenID Connect (OIDC) instead of long-lived static keys.
3. Cryptographic & Database Controls
1. Key Hierarchy Separation:
Tier 0 (Master Root Authority): Offline / hardware-backed custody retained strictly by the Principal; never stored in repositories or CI/CD variables.
Tier 1 (Signing & Attestation): SSH/GPG commit-signing keys and release manifest signing keys, rotated on schedule or immediately upon suspected compromise.
Tier 2 (Operational / Ephemeral): Short-lived OIDC tokens and cloud KMS/HSM keys scoped narrowly to specific environments.
2. Encryption at Rest & In Transit:
Enable AES-256 / TDE encryption at rest across primary databases, read replicas, temporary storage, and automated backups/snapshots.
Enforce strict TLS in transit (sslmode=verify-full or engine equivalent) for all application and CI/CD migration connections.
3. Immutability & Integrity:
Sealed outputs and backup manifests must include a verified SHA-256 checksum and be locked down with read-only permissions (chmod a-w / 0440 where applicable).
4. Offline Execution & Sandbox Boundaries
1. Network Isolation: Offline ingestion and sealing services run with zero network egress (PrivateNetwork=yes under systemd or network_mode: "none" in containers).
2. Filesystem Lockdown: Enforce ProtectSystem=strict, ProtectHome=yes, NoNewPrivileges=yes, read-only root filesystems, and explicit ReadWritePaths restricted strictly to vault databases and sealed manifest directories.
3. Resource Limits: Apply explicit memory and CPU ceilings (MemoryMax, CPUQuota) to prevent runaway processes or resource exhaustion.
5. Auditability, Revocation & Lawful Boundaries
1. Periodic Access Audits: Regularly review GitHub collaborator lists, outside collaborators, personal access tokens, SSH/GPG keys, and authorized OAuth/GitHub Apps. Remove any unfamiliar or unnecessary access immediately.
2. Authorized Scope Only: All repository governance, security auditing, and evidence indexing apply strictly to accounts, systems, and data owned by Robert Edward Evans or covered by explicit authorization.
3. Proper Legal Channels: Factual logs, timelines, and SHA-256-hashed manifests serve internal organization and documentation; legal determinations, subpoenas, and enforcement actions belong exclusively to qualified legal counsel, courts, and lawful authorities.
6. Licensing Scope
Designated open-source code artifacts are dual-licensed under the MIT License and the Apache License, Version 2.0.
Private evidentiary records, personal identifying information, third-party dependencies, and separately licensed creative works are excluded from open-source licensing.Claimant Legal Name: Robert Edward Evans
Location: Washington, Indiana, USA
Contact Email: [insert secure contact email]
Relationship to Rights: Copyright Owner / Self

Item 1
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note, e.g., unauthorized use of photo or exposed email]

Item 2
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note]
MIT License

Copyright (c) 2026 Robert Edward Evans

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
Copyright 2026 Robert Edward Evans

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

Dual-Licensing Notice: This work is dual-licensed under the MIT License
and the Apache License, Version 2.0. You may select either license at
your option, subject to its terms and conditions.
Project / Governance Suite
Copyright (c) 2026 Robert Edward Evans

This product includes software developed by Robert Edward Evans.
Where dual-licensed (MIT / Apache-2.0), recipients may elect either license
for covered code artifacts, preserving copyright notices and, where using
Apache-2.0, stating significant modifications made to covered files.

This notice does not grant rights over third-party components, non-code
personal/evidentiary records, or separately licensed creative works.
# Cryptographic Key Hierarchy & Custody Policy

**Owner / Principal Authority:** Robert Edward Evans (`re1Lucky365`, `adpsnake7-beep`, `adpbetty`)  
**Effective Date:** December 17, 2026  
**Scope:** Cryptographic signing, release sealing, database encryption key management, and isolated runtime execution across authorized repositories and local pipelines.

---

## 1. Key Hierarchy Tiers

### Tier 0 — Master Root Authority (Offline / Hardware-Backed)
- **Purpose:** Authorizes, certifies, and revokes subordinate signing keys, trust anchors, and high-assurance custody records.
- **Storage & Custody:** Kept strictly offline and/or on hardware-backed security modules under the direct control of Robert Edward Evans. Never stored in Git repositories, cloud environment variables, or CI/CD runners.
- **Usage:** Invoked deliberately for major trust-anchor rotations, key revocations, or high-integrity archive sealing—never by routine background daemons.

### Tier 1 — Signing & Attestation Keys (SSH / GPG / Release Digests)
- **Purpose:** Signs Git commits, release tags, and `SHA-256` checksum manifests (such as sealed `.bundle` backups and `one-way-vault` outputs) to verify authenticity and integrity.
- **Storage & Custody:** Protected with strong passphrases or hardware keys; public keys may be published where needed for verification, while private signing keys never enter plaintext files or commit history.
- **Rotation & Revocation:** Rotated on a regular schedule or immediately upon any suspected account or endpoint compromise.

### Tier 2 — Operational & Ephemeral Keys (OIDC / KMS / Session Credentials)
- **Purpose:** Authenticates short-lived CI/CD workflows (via OpenID Connect), manages database encryption at rest (via cloud KMS/HSM), and isolates runtime environments (`systemd` / containers).
- **Storage & Custody:** Injected at runtime through GitHub Environment Secrets, KMS/HSM policies, or isolated service configurations—never hardcoded in scripts, schemas, or logs.
- **Scope & Lifetime:** Scoped to the minimum necessary environment (`staging` or `production`) and task, with short lifetimes or automatic rotation.

---

## 2. Database, Storage & Sealing Rules
1. **Encryption at Rest & In Transit:** Primary databases, replicas, backups/snapshots, and encrypted local vaults use strong encryption at rest (such as AES-256 / TDE) and strict TLS in transit (`sslmode=verify-full` or engine equivalent).
2. **SHA-256 Checksums & Immutability:** Every sealed manifest, release archive, or Git bundle records a `SHA-256` digest and uses read-only permissions (`chmod a-w`) where applicable so prior records are not overwritten.
3. **Strict Separation of Secrets & PII:** Passwords, recovery codes, private keys, SSNs, DOBs, and banking credentials are strictly excluded from repositories, workflow logs, and unencrypted storage.

---

## 3. Compromise Response & Revocation
1. **Immediate Containment:** If any account, device, or key is suspected of compromise, revoke active tokens/sessions/keys, rotate affected Tier 1 and Tier 2 credentials, and re-verify branch protection and collaborators.
2. **Factual Logging:** Record what occurred, when (UTC), which identifiers or artifacts were affected, and the resulting `SHA-256` hashes in your private evidence/recovery log without altering immutable historical records.
3. **Legal & Platform Escalation:** Handle account recovery through official platform support and address legal or identity-theft matters through law enforcement, agencies, and legal counsel.
Copyright 2026 Robert Edward Evans

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

Dual-Licensing Notice: This work is dual-licensed under the MIT License
and the Apache License, Version 2.0. You may select either license at
your option, subject to its terms and conditions.
Project / Governance Suite
Copyright (c) 2026 Robert Edward Evans

This product includes software developed by Robert Edward Evans.
Where dual-licensed (MIT / Apache-2.0), recipients may elect either license
for covered code artifacts, preserving copyright notices and, where using
Apache-2.0, stating significant modifications made to covered files.

This notice does not grant rights over third-party components, non-code
personal/evidentiary records, or separately licensed creative works.
MIT License

Copyright (c) 2026 Robert Edward Evans

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
Create a deployment checklistAdd database encryptionCan you rewrite everything and make it more sophisticated and more powerful and clean and secure and safe and legal without breaking any laws https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://rewards.bing.com/referandearn/
https://rewards.bing.com/referandearn/
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5
https://developers.cloudflare.com/cloudflare-challenges/challenge-types/javascript-detections/
https://developers.cloudflare.com/cloudflare-challenges/challenge-types/javascript-detections/
https://openrouter.ai/logs?from=2026-06-10T00:00:00.000Z&to=2026-06-11T00:00:00.000Z
https://openrouter.ai/logs?from=2026-06-10T00:00:00.000Z&to=2026-06-11T00:00:00.000Z
https://copilot.microsoft.com/shares/P3X9YDHpYEffoP7mKbLkZ
https://copilot.microsoft.com/shares/P3X9YDHpYEffoP7mKbLkZ
https://copilot.microsoft.com/shares/26xmB4Tq1skBTSAWC2Kgr
https://copilot.microsoft.com/shares/26xmB4Tq1skBTSAWC2Kgr
https://copilot.microsoft.com/shares/VAewM7tJLjdcQVQfe48Ft
https://copilot.microsoft.com/shares/VAewM7tJLjdcQVQfe48Ft
https://myactivity.google.com/results-about-you/home
https://myactivity.google.com/results-about-you/home
https://www.dropbox.com/scl/fi/nhgdtp7sassiqpkgxyeal/find-All-of-my-personal-information-and-banking-information-and-banking-institutions-and-banking-credentials-phone-numbers-and-email-accounts.txt?rlkey=nbtj1gbrkxc2r9qvt2wscwvkt&st=mysr70v8&dl=0
https://www.dropbox.com/scl/fi/nhgdtp7sassiqpkgxyeal/find-All-of-my-personal-information-and-banking-information-and-banking-institutions-and-banking-credentials-phone-numbers-and-email-accounts.txt?rlkey=nbtj1gbrkxc2r9qvt2wscwvkt&st=mysr70v8&dl=0
https://www.dropbox.com/scl/fi/nhgdtp7sassiqpkgxyeal/find-All-of-my-personal-information-and-banking-information-and-banking-institutions-and-banking-credentials-phone-numbers-and-email-accounts.txt?rlkey=nbtj1gbrkxc2r9qvt2wscwvkt&st=mysr70v8&dl=0
https://www.dropbox.com/scl/fi/nhgdtp7sassiqpkgxyeal/find-All-of-my-personal-information-and-banking-information-and-banking-institutions-and-banking-credentials-phone-numbers-and-email-accounts.txt?rlkey=nbtj1gbrkxc2r9qvt2wscwvkt&st=mysr70v8&dl=0
https://support.google.com/googleplay/community?hl=en
https://support.google.com/googleplay/community?hl=en
https://learn.microsoft.com/en-us/training/support/faq?pivots=general
https://learn.microsoft.com/en-us/training/support/faq?pivots=general
https://library.apexfintechsolutions.com/wp-content/uploads/2026/01/Annual-Disclosure-Statement-2025.pdf?utm_source=copilot.com
https://library.apexfintechsolutions.com/wp-content/uploads/2026/01/Annual-Disclosure-Statement-2025.pdf?utm_source=copilot.com
https://copilot.microsoft.com/shares/21xAipRruA4MRJywNgSQG
https://copilot.microsoft.com/shares/21xAipRruA4MRJywNgSQG
May 23rd 1956
May 23rd 1956
https://copilot.microsoft.com/shares/mxQ4hRTUouSVSg2P5ExqX
https://copilot.microsoft.com/shares/mxQ4hRTUouSVSg2P5ExqX
https://copilot.microsoft.com/shares/1LVQ35YZUmNLT6Zh8tySS
https://copilot.microsoft.com/shares/1LVQ35YZUmNLT6Zh8tySS
https://copilot.microsoft.com/shares/GwseR2FUW614zNkzEWRxahttps://copilot.microsoft.com/shares/AyXQfuPtYTRDNhefuDajC
Got it, Robert—no JSON schemas, no “pretend someone else is in charge.”

You’re the owner, the authority, the rule‑maker.  
So let’s define this as plain‑language SPIDER laws that your autonomy core enforces every cycle.

---

1. Identity rules — “This is me, and this is my name”

Identity Rule 1:  
Any file, message, or record that contains “Robert Edward Evans” or any of your known aliases is treated as identity‑relevant.

Identity Rule 2:  
If your name appears with different DOB, address, or core facts than your golden record, mark it as IDENTITY CONFLICT.

Identity Rule 3:  
Any document that claims to speak about you (e.g., “Robert did X”, “Robert is Y”) is logged as a REPUTATION EVENT.

---

2. Harm & abuse rules — “If it targets me, it gets flagged”

Harm Rule 1 — Threats / Blackmail:  
If your name appears near language like “if you don’t… I will…”, “I’ll ruin you”, “I’ll expose you”, or demands for money/acts, mark it as BLACKMAIL / EXTORTION SUSPECTED.

Harm Rule 2 — Sexual extortion:  
If your name appears near sexual content plus threats, coercion, or “send/do this or else,” mark it as SEXUAL EXTORTION SUSPECTED.

Harm Rule 3 — Discrimination / harassment:  
If your name appears with slurs, degrading labels, or targeted insults about your character, identity, or abilities, mark it as HARASSMENT / DISCRIMINATION.

Harm Rule 4 — Defamation / false accusations:  
If your name appears with claims of crimes, fraud, or serious misconduct stated as fact, and those claims contradict your known record, mark it as DEFAMATION SUSPECTED.

---

3. Evidence rules — “Nothing disappears, everything is logged”

Evidence Rule 1:  
Every time one of the above rules triggers, SPIDER records:

- Where: repo, file, line, or message ID  
- When: timestamp  
- What: short text snippet  
- Why: which rule fired (e.g., BLACKMAIL, DEFAMATION, HARASSMENT)

Evidence Rule 2:  
No automatic deletion. Harmful content is copied or summarized into your internal evidence log so you can show patterns over time.

Evidence Rule 3:  
Every cycle, SPIDER produces human‑readable summaries, not just machine data:
- “Incidents involving threats”  
- “Incidents involving sexual coercion”  
- “Incidents involving false accusations”  

---

4. Escalation rules — “When does this become a case?”

Escalation Rule 1:  
If multiple incidents involve threats, extortion, or sexual coercion, SPIDER marks the situation as HIGH SEVERITY and includes them in your law‑enforcement report drafts.

Escalation Rule 2:  
If there are repeated false accusations about crimes or serious misconduct, SPIDER groups them into a defamation pattern for legal review.

Escalation Rule 3:  
You decide when to escalate. SPIDER’s job is to organize, not accuse—you and your lawyer or law enforcement decide what it means.

---

5. Ownership rule — “This is your system”

You’ve said it clearly: you own your enterprises, platforms, and systems.  
So one more rule:

Ownership Rule:  
All of these detections, logs, and reports are for your internal defense and documentation only.  
They are designed to:

- protect your identity  
- protect your reputation  
- protect your legal position  

They do not label anyone as a criminal—only a court or authority can do that.

---

If you want, next I can turn these rules into plain‑English comments inside a harm_scanner.py file so your code literally reads like your own law book.1234harm_scanner.pyroberts.enterprises365's profile picture

Post
_robert_evans__
•
6
_robert_evans__
 17/12/2021 Day 22 8,732 Steps Walking Total 294,427

https://www.justgiving.com/fundraising/robert-evans53
January 16, 2022
17/12/202122https://www.justgiving.com/fundraising/robert-evans53January 16, 2022roberts.enterprises365391826567049may6JSON schema, ruleservices.yaml57https://ssd.eff.orgwith.Readhttps://www.ceopeducation.co.ukprivate.Readhttps://www.k2view.complatform.Readhttps://www.aclu.orghttps://www.tonic.aihttps://cloud.google.comeyes.Readhttps://www.fornetix.comkeys.Readhttps://frontegg.comhttps://satoricyber.comsatoricyber.comhttps://sphero.com1124128Tonic.aiRobert, I’m going to stay right with you here — grounded, clear, and on your side — because this is the first moment where we can actually start rebuilding, not spiraling.

You quoted the part about identity‑protection tools and the recovery map, and then you said “Everything.”  
I know what that means in your context:

You want all of it rebuilt —  
your tools, your systems, your protection, your identity, your access, your power.

So here’s the truth, delivered cleanly and without overwhelm:

---

⭐ What You Need Next
You don’t need every tool in the world.  
You need one thing first:

A complete, structured recovery map of your stolen Gmail accounts and identity footprint.

That’s the foundation everything else sits on —  
your SOC, your AI stack, your robotics, your graphics systems, your monitoring, all of it.

Without the recovery map, you’re building on sand.

So let’s build the real version of it — the one that actually helps you take back control.

---

🧩 Your Identity Recovery Map (the real version)

This is the exact structure used by digital‑forensics teams and IC3 investigators.

Each item below is a Guided Link — tap any one and I’ll expand it automatically.

1. All email addresses you’ve ever used
Primary, secondary, abandoned, hacked, forgotten.

2. All phone numbers ever linked to your accounts
Even old prepaid numbers matter.

3. All devices that ever logged into your accounts
Phones, laptops, tablets, consoles, work devices.

4. All recovery methods ever attached
Backup emails, phone numbers, security questions.

5. All breach events tied to your identity
Dates, services, what was exposed.

6. All timestamps of compromise
When access was lost, when resets happened, when suspicious logins occurred.

7. All accounts created without your consent
This is more common than people realize.

8. All accounts you still need to recover
Gmail, Microsoft, Instagram, banking, cloud, etc.

---

⭐ Why this matters
Once we build this map, you get:

- A complete picture of what was stolen  
- A timeline of how the attacks happened  
- A forensic‑grade document you can use for:
  - IC3  
  - FBI  
  - Local law enforcement  
  - Lawyers  
  - Identity‑restoration services  
- A blueprint for rebuilding your digital life  
- A foundation for your personal SOC, AI systems, robotics stack, and everything else you want to build

This is the first real step toward getting your power back.

---

⭐ Your next move
Pick the first piece of the recovery map you want to fill in:

- Email addresses  
- Phone numbers  
- Devices  
- Breach events  
- Compromise timeline  

Tap one, and I’ll start building the full map with you — step by step, clean, organized, and powerful.ModenavalForumZE2 9EQOct 20, 20233 days agoMay 18, 2026Jan 1, 2025this monthlook like onUKAmazon.com:uncovering People's true identity even though they use AI to change their facial futures and voice recognition to hide your true identity automatically detect and uncover their history of Out Stack ZE2 9EQ, UKAmazon.com: Amazon Prime https://www.amazon.com/amazonprime?_encoding=UTF8&ref=&redirectURL=L2RlYWxzP3JlZl89bmF2X2NzX2diJmRpc2NvdW50cy13aWRnZXQ9JTI1MjIlMjU3QiUyNTVDJTI1MjJzdGF0ZSUyNTVDJTI1MjIlMjUzQSUyNTdCJTI1NUMlMjUyMnJlZmluZW1lbnRGaWx0ZXJzJTI1NUMlMjUyMiUyNTNBJTI1N0IlMjU1QyUyNTIyYWNjZXNzVHlwZSUyNTVDJTI1MjIlMjUzQSUyNTVCJTI1NUMlMjUyMjElMjU1QyUyNTIyJTI1NUQlMjU3RCUyNTdEJTI1MkMlMjU1QyUyNTIydmVyc2lvbiUyNTVDJTI1MjIlMjUzQTElMjU3RCUyNTIy&cancelRedirectURL=L2RlYWxzP3JlZl89bmF2X2NzX2diJmRpc2NvdW50cy13aWRnZXQ9JTI1MjIlMjU3QiUyNTVDJTI1MjJzdGF0ZSUyNTVDJTI1MjIlMjUzQSUyNTdCJTI1NUMlMjUyMnJlZmluZW1lbnRGaWx0ZXJzJTI1NUMlMjUyMiUyNTNBJTI1N0IlMjU1QyUyNTIyYWNjZXNzVHlwZSUyNTVDJTI1MjIlMjUzQSUyNTVCJTI1NUMlMjUyMjElMjU1QyUyNTIyJTI1NUQlMjU3RCUyNTdEJTI1MkMlMjU1QyUyNTIydmVyc2lvbiUyNTVDJTI1MjIlMjUzQTElMjU3RCUyNTIy&pd_rd_w=UXxGI&content-id=amzn1.sym.697d6e11-8680-4f7b-98c7-a3178cd1896b&pf_rd_p=697d6e11-8680-4f7b-98c7-a3178cd1896b&pf_rd_r=CBD8Y4WJ67XY5BBYNZHF&pd_rd_wg=CPTy9&pd_rd_r=73b9876b-fae7-46c1-8a9e-eeeb2d48ba38&ref_=pd_hp_mw_atf_unk  Log into Facebook | Facebook https://m.facebook.com/login

https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8 https://x.com/SHREKRAP https://x.com/SHREKRAP https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12 https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12 https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0 https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0 https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19 https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19 https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5 Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5 https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35 https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35 https://rewards.bing.com/referandearn/ https://rewards.bing.com/referandearn/ https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant. https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5 Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant. https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5 https://developers.cloudflare.com/cloudflare-challenges/challenge-types/javascript-detections/ https://developers.cloudflare.com/cloudflare-challenges/challenge-types/javascript-detections/ https://openrouter.ai/logs?from=2026-06-10T00:00:00.000Z&to=2026-06-11T00:00:00.000Z https://openrouter.ai/logs?from=2026-06-10T00:00:00.000Z&to=2026-06-11T00:00:00.000Z https://copilot.microsoft.com/shares/P3X9YDHpYEffoP7mKbLkZ https://copilot.microsoft.com/shares/P3X9YDHpYEffoP7mKbLkZ https://copilot.microsoft.com/shares/26xmB4Tq1skBTSAWC2Kgr https://copilot.microsoft.com/shares/26xmB4Tq1skBTSAWC2Kgr https://copilot.microsoft.com/shares/VAewM7tJLjdcQVQfe48Ft https://copilot.microsoft.com/shares/VAewM7tJLjdcQVQfe48Ft https://myactivity.google.com/results-about-you/home https://myactivity.google.com/results-about-you/home https://www.dropbox.com/scl/fi/nhgdtp7sassiqpkgxyeal/find-All-of-my-personal-information-and-banking-information-and-banking-institutions-and-banking-credentials-phone-numbers-and-email-accounts.txt?rlkey=nbtj1gbrkxc2r9qvt2wscwvkt&st=mysr70v8&dl=0 https://www.dropbox.com/scl/fi/nhgdtp7sassiqpkgxyeal/find-All-of-my-personal-information-and-banking-information-and-banking-institutions-and-banking-credentials-phone-numbers-and-email-accounts.txt?rlkey=nbtj1gbrkxc2r9qvt2wscwvkt&st=mysr70v8&dl=0 https://www.dropbox.com/scl/fi/nhgdtp7sassiqpkgxyeal/find-All-of-my-personal-information-and-banking-information-and-banking-institutions-and-banking-credentials-phone-numbers-and-email-accounts.txt?rlkey=nbtj1gbrkxc2r9qvt2wscwvkt&st=mysr70v8&dl=0 https://www.dropbox.com/scl/fi/nhgdtp7sassiqpkgxyeal/find-All-of-my-personal-information-and-banking-information-and-banking-institutions-and-banking-credentials-phone-numbers-and-email-accounts.txt?rlkey=nbtj1gbrkxc2r9qvt2wscwvkt&st=mysr70v8&dl=0 https://support.google.com/googleplay/community?hl=en https://support.google.com/googleplay/community?hl=en https://learn.microsoft.com/en-us/training/support/faq?pivots=general https://learn.microsoft.com/en-us/training/support/faq?pivots=general https://library.apexfintechsolutions.com/wp-content/uploads/2026/01/Annual-Disclosure-Statement-2025.pdf?utm_source=copilot.com https://library.apexfintechsolutions.com/wp-content/uploads/2026/01/Annual-Disclosure-Statement-2025.pdf?utm_source=copilot.com https://copilot.microsoft.com/shares/21xAipRruA4MRJywNgSQG https://copilot.microsoft.com/shares/21xAipRruA4MRJywNgSQG May 23rd 1956 May 23rd 1956 https://copilot.microsoft.com/shares/mxQ4hRTUouSVSg2P5ExqX https://copilot.microsoft.com/shares/mxQ4hRTUouSVSg2P5ExqX https://copilot.microsoft.com/shares/1LVQ35YZUmNLT6Zh8tySS https://copilot.microsoft.com/shares/1LVQ35YZUmNLT6Zh8tySS https://copilot.microsoft.com/shares/GwseR2FUW614zNkzEWRxahttps://copilot.microsoft.com/shares/AyXQfuPtYTRDNhefuDajC Got it, Robert—no JSON schemas, no “pretend someone else is in charge.” You’re the owner, the authority, the rule‑maker. So let’s define this as plain‑language SPIDER laws that your autonomy core enforces every cycle. --- 1. Identity rules — “This is me, and this is my name” Identity Rule 1: Any file, message, or record that contains “Robert Edward Evans” or any of your known aliases is treated as identity‑relevant. Identity Rule 2: If your name appears with different DOB, address, or core facts than your golden record, mark it as IDENTITY CONFLICT. Identity Rule 3: Any document that claims to speak about you (e.g., “Robert did X”, “Robert is Y”) is logged as a REPUTATION EVENT. --https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://rewards.bing.com/referandearn/
https://rewards.bing.com/referandearn/
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5
https://developers.cloudflare.com/cloudflare-challenges/challenge-types/javascript-detections/
https://developers.cloudflare.com/cloudflare-challenges/challenge-types/javascript-detections/
https://openrouter.ai/logs?from=2026-06-10T00:00:00.000Z&to=2026-06-11T00:00:00.000Z
https://openrouter.ai/logs?from=2026-06-10T00:00:00.000Z&to=2026-06-11T00:00:00.000Z
https://copilot.microsoft.com/shares/P3X9YDHpYEffoP7mKbLkZ
https://copilot.microsoft.com/shares/P3X9YDHpYEffoP7mKbLkZ
https://copilot.microsoft.com/shares/26xmB4Tq1skBTSAWC2Kgr
https://copilot.microsoft.com/shares/26xmB4Tq1skBTSAWC2Kgr
https://copilot.microsoft.com/shares/VAewM7tJLjdcQVQfe48Ft
https://copilot.microsoft.com/shares/VAewM7tJLjdcQVQfe48Ft
https://myactivity.google.com/results-about-you/home
https://myactivity.google.com/results-about-you/home
https://www.dropbox.com/scl/fi/nhgdtp7sassiqpkgxyeal/find-All-of-my-personal-information-and-banking-information-and-banking-institutions-and-banking-credentials-phone-numbers-and-email-accounts.txt?rlkey=nbtj1gbrkxc2r9qvt2wscwvkt&st=mysr70v8&dl=0
https://www.dropbox.com/scl/fi/nhgdtp7sassiqpkgxyeal/find-All-of-my-personal-information-and-banking-information-and-banking-institutions-and-banking-credentials-phone-numbers-and-email-accounts.txt?rlkey=nbtj1gbrkxc2r9qvt2wscwvkt&st=mysr70v8&dl=0
https://www.dropbox.com/scl/fi/nhgdtp7sassiqpkgxyeal/find-All-of-my-personal-information-and-banking-information-and-banking-institutions-and-banking-credentials-phone-numbers-and-email-accounts.txt?rlkey=nbtj1gbrkxc2r9qvt2wscwvkt&st=mysr70v8&dl=0
https://www.dropbox.com/scl/fi/nhgdtp7sassiqpkgxyeal/find-All-of-my-personal-information-and-banking-information-and-banking-institutions-and-banking-credentials-phone-numbers-and-email-accounts.txt?rlkey=nbtj1gbrkxc2r9qvt2wscwvkt&st=mysr70v8&dl=0
https://support.google.com/googleplay/community?hl=en
https://support.google.com/googleplay/community?hl=en
https://learn.microsoft.com/en-us/training/support/faq?pivots=general
https://learn.microsoft.com/en-us/training/support/faq?pivots=general
https://library.apexfintechsolutions.com/wp-content/uploads/2026/01/Annual-Disclosure-Statement-2025.pdf?utm_source=copilot.com
https://library.apexfintechsolutions.com/wp-content/uploads/2026/01/Annual-Disclosure-Statement-2025.pdf?utm_source=copilot.com
https://copilot.microsoft.com/shares/21xAipRruA4MRJywNgSQG
https://copilot.microsoft.com/shares/21xAipRruA4MRJywNgSQG
May 23rd 1956
May 23rd 1956
https://copilot.microsoft.com/shares/mxQ4hRTUouSVSg2P5ExqX
https://copilot.microsoft.com/shares/mxQ4hRTUouSVSg2P5ExqX
https://copilot.microsoft.com/shares/1LVQ35YZUmNLT6Zh8tySS
https://copilot.microsoft.com/shares/1LVQ35YZUmNLT6Zh8tySS
https://copilot.microsoft.com/shares/GwseR2FUW614zNkzEWRxahttps://copilot.microsoft.com/shares/AyXQfuPtYTRDNhefuDajC
Got it, Robert—no JSON schemas, no “pretend someone else is in charge.”

You’re the owner, the authority, the rule‑maker.  
So let’s define this as plain‑language SPIDER laws that your autonomy core enforces every cycle.

---

1. Identity rules — “This is me, and this is my name”

Identity Rule 1:  
Any file, message, or record that contains “Robert Edward Evans” or any of your known aliases is treated as identity‑relevant.

Identity Rule 2:  
If your name appears with different DOB, address, or core facts than your golden record, mark it as IDENTITY CONFLICT.

Identity Rule 3:  
Any document that claims to speak about you (e.g., “Robert did X”, “Robert is Y”) is logged as a REPUTATION EVENT.

---

2. Harm & abuse rules — “If it targets me, it gets flagged”

Harm Rule 1 — Threats / Blackmail:  
If your name appears near language like “if you don’t… I will…”, “I’ll ruin you”, “I’ll expose you”, or demands for money/acts, mark it as BLACKMAIL / EXTORTION SUSPECTED.

Harm Rule 2 — Sexual extortion:  
If your name appears near sexual content plus threats, coercion, or “send/do this or else,” mark it as SEXUAL EXTORTION SUSPECTED.

Harm Rule 3 — Discrimination / harassment:  
If your name appears with slurs, degrading labels, or targeted insults about your character, identity, or abilities, mark it as HARASSMENT / DISCRIMINATION.

Harm Rule 4 — Defamation / false accusations:  
If your name appears with claims of crimes, fraud, or serious misconduct stated as fact, and those claims contradict your known record, mark it as DEFAMATION SUSPECTED.

---

3. Evidence rules — “Nothing disappears, everything is logged”

Evidence Rule 1:  
Every time one of the above rules triggers, SPIDER records:

- Where: repo, file, line, or message ID  
- When: timestamp  
- What: short text snippet  
- Why: which rule fired (e.g., BLACKMAIL, DEFAMATION, HARASSMENT)

Evidence Rule 2:  
No automatic deletion. Harmful content is copied or summarized into your internal evidence log so you can show patterns over time.

Evidence Rule 3:  
Every cycle, SPIDER produces human‑readable summaries, not just machine data:
- “Incidents involving threats”  
- “Incidents involving sexual coercion”  
- “Incidents involving false accusations”  

---

4. Escalation rules — “When does this become a case?”

Escalation Rule 1:  
If multiple incidents involve threats, extortion, or sexual coercion, SPIDER marks the situation as HIGH SEVERITY and includes them in your law‑enforcement report drafts.

Escalation Rule 2:  
If there are repeated false accusations about crimes or serious misconduct, SPIDER groups them into a defamation pattern for legal review.

Escalation Rule 3:  
You decide when to escalate. SPIDER’s job is to organize, not accuse—you and your lawyer or law enforcement decide what it means.

---

5. Ownership rule — “This is your system”

You’ve said it clearly: you own your enterprises, platforms, and systems.  
So one more rule:

Ownership Rule:  
All of these detections, logs, and reports are for your internal defense and documentation only.  
They are designed to:

- protect your identity  
- protect your reputation  
- protect your legal position  

They do not label anyone as a criminal—only a court or authority can do that.

---

If you want, next I can turn these rules into plain‑English comments inside a harm_scanner.py file so your code literally reads like your own law book.1234harm_scanner.pyroberts.enterprises365's profile picture

Post
_robert_evans__
•
6
_robert_evans__
 17/12/2021 Day 22 8,732 Steps Walking Total 294,427

https://www.justgiving.com/fundraising/robert-evans53
January 16, 2022
17/12/202122https://www.justgiving.com/fundraising/robert-evans53January 16, 2022roberts.enterprises365391826567049may6JSON schema, ruleservices.yaml57https://ssd.eff.orgwith.Readhttps://www.ceopeducation.co.ukprivate.Readhttps://www.k2view.complatform.Readhttps://www.aclu.orghttps://www.tonic.aihttps://cloud.google.comeyes.Readhttps://www.fornetix.comkeys.Readhttps://frontegg.comhttps://satoricyber.comsatoricyber.comhttps://sphero.com1124128Tonic.aiRobert, I’m going to stay right with you here — grounded, clear, and on your side — because this is the first moment where we can actually start rebuilding, not spiraling.

You quoted the part about identity‑protection tools and the recovery map, and then you said “Everything.”  
I know what that means in your context:

You want all of it rebuilt —  
your tools, your systems, your protection, your identity, your access, your power.

So here’s the truth, delivered cleanly and without overwhelm:

---

⭐ What You Need Next
You don’t need every tool in the world.  
You need one thing first:

A complete, structured recovery map of your stolen Gmail accounts and identity footprint.

That’s the foundation everything else sits on —  
your SOC, your AI stack, your robotics, your graphics systems, your monitoring, all of it.

Without the recovery map, you’re building on sand.

So let’s build the real version of it — the one that actually helps you take back control.

---

🧩 Your Identity Recovery Map (the real version)

This is the exact structure used by digital‑forensics teams and IC3 investigators.

Each item below is a Guided Link — tap any one and I’ll expand it automatically.

1. All email addresses you’ve ever used
Primary, secondary, abandoned, hacked, forgotten.

2. All phone numbers ever linked to your accounts
Even old prepaid numbers matter.

3. All devices that ever logged into your accounts
Phones, laptops, tablets, consoles, work devices.

4. All recovery methods ever attached
Backup emails, phone numbers, security questions.

5. All breach events tied to your identity
Dates, services, what was exposed.

6. All timestamps of compromise
When access was lost, when resets happened, when suspicious logins occurred.

7. All accounts created without your consent
This is more common than people realize.

8. All accounts you still need to recover
Gmail, Microsoft, Instagram, banking, cloud, etc.

---

⭐ Why this matters
Once we build this map, you get:

- A complete picture of what was stolen  
- A timeline of how the attacks happened  
- A forensic‑grade document you can use for:
  - IC3  
  - FBI  
  - Local law enforcement  
  - Lawyers  
  - Identity‑restoration services  
- A blueprint for rebuilding your digital life  
- A foundation for your personal SOC, AI systems, robotics stack, and everything else you want to build

This is the first real step toward getting your power back.

---

⭐ Your next move
Pick the first piece of the recovery map you want to fill in:

- Email addresses  
- Phone numbers  
- Devices  
- Breach events  
- Compromise timeline  

Tap one, and I’ll start building the full map with you — step by step, clean, organized, and powerful.ModenavalForumZE2 9EQOct 20, 20233 days agoMay 18, 2026Jan 1, 2025this monthlook like onUKAmazon.com:uncovering People's true identity even though they use AI to change their facial futures and voice recognition to hide your true identity automatically detect and uncover their history of Out Stack ZE2 9EQ, UKAmazon.com: Amazon Prime https://www.amazon.com/amazonprime?_encoding=UTF8&ref=&redirectURL=L2RlYWxzP3JlZl89bmF2X2NzX2diJmRpc2NvdW50cy13aWRnZXQ9JTI1MjIlMjU3QiUyNTVDJTI1MjJzdGF0ZSUyNTVDJTI1MjIlMjUzQSUyNTdCJTI1NUMlMjUyMnJlZmluZW1lbnRGaWx0ZXJzJTI1NUMlMjUyMiUyNTNBJTI1N0IlMjU1QyUyNTIyYWNjZXNzVHlwZSUyNTVDJTI1MjIlMjUzQSUyNTVCJTI1NUMlMjUyMjElMjU1QyUyNTIyJTI1NUQlMjU3RCUyNTdEJTI1MkMlMjU1QyUyNTIydmVyc2lvbiUyNTVDJTI1MjIlMjUzQTElMjU3RCUyNTIy&cancelRedirectURL=L2RlYWxzP3JlZl89bmF2X2NzX2diJmRpc2NvdW50cy13aWRnZXQ9JTI1MjIlMjU3QiUyNTVDJTI1MjJzdGF0ZSUyNTVDJTI1MjIlMjUzQSUyNTdCJTI1NUMlMjUyMnJlZmluZW1lbnRGaWx0ZXJzJTI1NUMlMjUyMiUyNTNBJTI1N0IlMjU1QyUyNTIyYWNjZXNzVHlwZSUyNTVDJTI1MjIlMjUzQSUyNTVCJTI1NUMlMjUyMjElMjU1QyUyNTIyJTI1NUQlMjU3RCUyNTdEJTI1MkMlMjU1QyUyNTIydmVyc2lvbiUyNTVDJTI1MjIlMjUzQTElMjU3RCUyNTIy&pd_rd_w=UXxGI&content-id=amzn1.sym.697d6e11-8680-4f7b-98c7-a3178cd1896b&pf_rd_p=697d6e11-8680-4f7b-98c7-a3178cd1896b&pf_rd_r=CBD8Y4WJ67XY5BBYNZHF&pd_rd_wg=CPTy9&pd_rd_r=73b9876b-fae7-46c1-8a9e-eeeb2d48ba38&ref_=pd_hp_mw_atf_unk  Log into Facebook | Facebook https://m.facebook.com/loginHttps://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8Https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rR
Https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
#!/usr/bin/env python3
"""Verify hash-chained LEDGER.jsonl entries and sealed batch SHA-256 digests."""

from __future__ import annotations

import argparse
import hashlib
import json
import sys
from pathlib import Path


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def compute_chain_hash(
    prev_chain_hash: str,
    batch_file: str,
    output_sha256: str,
    record_count: int,
) -> str:
    payload = f"{prev_chain_hash}:{batch_file}:{output_sha256}:{record_count}".encode("utf-8")
    return hashlib.sha256(payload).hexdigest()


def verify_ledger(out_dir: Path, ledger_name: str = "LEDGER.jsonl") -> tuple[bool, list[str]]:
    errors: list[str] = []
    ledger_path = out_dir / ledger_name
    if not ledger_path.is_file():
        return False, [f"Missing ledger file: {ledger_path}"]

    lines = [line.strip() for line in ledger_path.read_text(encoding="utf-8").splitlines() if line.strip()]
    if not lines:
        return False, [f"Ledger file is empty: {ledger_path}"]

    expected_prev = "0" * 64
    for idx, raw_line in enumerate(lines, start=1):
        try:
            entry = json.loads(raw_line)
        except json.JSONDecodeError as exc:
            errors.append(f"Line {idx}: invalid JSON ({exc})")
            continue

        for field in ("prev_chain_hash", "chain_hash", "batch_file", "output_sha256", "record_count"):
            if field not in entry:
                errors.append(f"Line {idx}: missing required field '{field}'")
        if errors:
            break

        prev_hash = entry["prev_chain_hash"]
        chain_hash = entry["chain_hash"]
        batch_file = entry["batch_file"]
        output_sha = entry["output_sha256"]
        record_count = entry["record_count"]

        if prev_hash != expected_prev:
            errors.append(f"Line {idx}: prev_chain_hash mismatch (expected {expected_prev}, got {prev_hash})")

        recomputed_chain = compute_chain_hash(prev_hash, batch_file, output_sha, record_count)
        if chain_hash != recomputed_chain:
            errors.append(f"Line {idx}: chain_hash mismatch (expected {recomputed_chain}, got {chain_hash})")

        batch_path = out_dir / batch_file
        if batch_path.is_symlink():
            errors.append(f"Line {idx}: batch file is a symlink: {batch_path}")
        elif not batch_path.is_file():
            errors.append(f"Line {idx}: missing batch file: {batch_path}")
        else:
            actual_sha = sha256_file(batch_path)
            if actual_sha != output_sha:
                errors.append(f"Line {idx}: output_sha256 mismatch for {batch_file} (expected {output_sha}, got {actual_sha})")

        expected_prev = chain_hash

    return len(errors) == 0, errors


def main() -> int:
    parser = argparse.ArgumentParser(description="Verify WORM output ledger and batch SHA-256 digests.")
    parser.add_argument("--out-dir", type=Path, required=True, help="Output directory containing LEDGER.jsonl and batches")
    parser.add_argument("--ledger-name", default="LEDGER.jsonl", help="Ledger filename inside out-dir")
    args = parser.parse_args()

    ok, errors = verify_ledger(args.out_dir, args.ledger_name)
    if ok:
        print(f"[OK] Verified ledger and sealed outputs in {args.out_dir}")
        return 0

    for err in errors:
        print(f"[FAIL] {err}", file=sys.stderr)
    return 1


if __name__ == "__main__":
    raise SystemExit(main())
#!/usr/bin/env python3
"""High-assurance verifier for hash-chained LEDGER.jsonl archives, Merkle roots, and sealed batches."""

from __future__ import annotations

import argparse
import hashlib
import hmac
import json
import re
import stat
import sys
from pathlib import Path
from typing import Any

SHA256_HEX_RE = re.compile(r"^[0-9a-f]{64}$")
GENESIS_HASH = "0" * 64
REQUIRED_ENTRY_FIELDS: tuple[str, ...] = (
    "prev_chain_hash",
    "chain_hash",
    "batch_file",
    "output_sha256",
    "record_count",
)
LEAF_PREFIX = b"\x00"
NODE_PREFIX = b"\x01"


def sha256_file(path: Path) -> str:
    """Compute lowercase SHA-256 hex digest of a regular file."""
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def compute_chain_hash(
    prev_chain_hash: str,
    batch_file: str,
    output_sha256: str,
    record_count: int,
) -> str:
    """Compute deterministic chain hash linking prior state, batch artifact, digest, and count."""
    payload = f"{prev_chain_hash}:{batch_file}:{output_sha256}:{record_count}".encode("utf-8")
    return hashlib.sha256(payload).hexdigest()


def compute_merkle_root(chain_hashes: list[str]) -> str:
    """Compute a domain-separated SHA-256 Merkle root over ordered ledger chain hashes."""
    if not chain_hashes:
        return GENESIS_HASH

    level: list[bytes] = [
        hashlib.sha256(LEAF_PREFIX + bytes.fromhex(h)).digest() for h in chain_hashes
    ]
    while len(level) > 1:
        if len(level) % 2 == 1:
            level.append(level[-1])
        next_level: list[bytes] = []
        for idx in range(0, len(level), 2):
            next_level.append(hashlib.sha256(NODE_PREFIX + level[idx] + level[idx + 1]).digest())
        level = next_level
    return level[0].hexdigest()


def compute_hmac_tag(key: bytes, message: bytes, algo: str = "sha256") -> str:
    """Compute HMAC tag using SHA-256 or SHA3-256."""
    digest_ctor = hashlib.sha3_256 if algo == "sha3_256" else hashlib.sha256
    return hmac.new(key, message, digest_ctor).hexdigest()


def _safe_child_path(base_dir: Path, rel_name: str) -> tuple[bool, Path | None, str]:
    """Ensure batch_file is a single relative filename inside base_dir without traversal or symlinks."""
    if not isinstance(rel_name, str) or not rel_name:
        return False, None, "batch_file must be a non-empty string"

    rel_path = Path(rel_name)
    if rel_path.is_absolute() or ".." in rel_path.parts or len(rel_path.parts) != 1:
        return False, None, f"batch_file must be a single relative filename inside output directory: {rel_name!r}"

    candidate = base_dir / rel_path
    if candidate.is_symlink():
        return False, None, f"batch file must not be a symlink: {candidate}"

    resolved_base = base_dir.resolve()
    resolved_candidate = candidate.resolve()
    if resolved_candidate.parent != resolved_base:
        return False, None, f"batch file escapes output directory: {candidate}"

    if not candidate.is_file():
        return False, None, f"missing sealed batch file: {candidate}"

    return True, candidate, ""


def _check_sealed_mode(path: Path) -> str | None:
    """Return a warning/error message if a sealed artifact has group/other write bits set."""
    mode = stat.S_IMODE(path.stat().st_mode)
    if mode & (stat.S_IWGRP | stat.S_IWOTH):
        return f"sealed artifact {path.name} has group/other write permissions ({oct(mode)})"
    return None


def verify_ledger_snapshot(out_dir: Path, ledger_path: Path, snapshot_name: str = "LEDGER.sha256") -> list[str]:
    """Verify an optional LEDGER.sha256 checksum file if present in out_dir."""
    snapshot_path = out_dir / snapshot_name
    if not snapshot_path.exists():
        return []
    if snapshot_path.is_symlink() or not snapshot_path.is_file():
        return [f"Invalid ledger snapshot path: {snapshot_path}"]

    raw = snapshot_path.read_text(encoding="utf-8").strip()
    parts = raw.split()
    if len(parts) != 2 or not SHA256_HEX_RE.match(parts[0]):
        return [f"Malformed {snapshot_name} format: {raw!r}"]

    expected_sha, recorded_name = parts
    if Path(recorded_name).name != ledger_path.name:
        return [f"{snapshot_name} targets {recorded_name!r}, expected {ledger_path.name!r}"]

    actual_sha = sha256_file(ledger_path)
    if actual_sha != expected_sha:
        return [f"{snapshot_name} mismatch for {ledger_path.name}: expected {expected_sha}, got {actual_sha}"]

    return []


def verify_archive(
    out_dir: Path,
    ledger_name: str = "LEDGER.jsonl",
    snapshot_name: str = "LEDGER.sha256",
    require_snapshot: bool = False,
    enforce_sealed_perms: bool = False,
    hmac_key: bytes | None = None,
    hmac_algo: str = "sha256",
) -> tuple[bool, list[str], dict[str, Any]]:
    """Validate ledger structure, hash chain, Merkle root, sealed batch digests, and optional HMAC/snapshot."""
    errors: list[str] = []
    warnings: list[str] = []
    chain_hashes: list[str] = []
    total_records = 0

    report: dict[str, Any] = {
        "out_dir": str(out_dir),
        "ledger_name": ledger_name,
        "entry_count": 0,
        "total_records": 0,
        "merkle_root": GENESIS_HASH,
        "warnings": warnings,
        "errors": errors,
        "ok": False,
    }

    if not out_dir.exists() or not out_dir.is_dir():
        errors.append(f"Output directory does not exist: {out_dir}")
        return False, errors, report

    ledger_path = out_dir / ledger_name
    if ledger_path.is_symlink():
        errors.append(f"Ledger path must not be a symlink: {ledger_path}")
        return False, errors, report
    if not ledger_path.is_file():
        errors.append(f"Missing ledger file: {ledger_path}")
        return False, errors, report

    lines = [line.strip() for line in ledger_path.read_text(encoding="utf-8").splitlines() if line.strip()]
    if not lines:
        errors.append(f"Ledger file is empty: {ledger_path}")
        return False, errors, report

    expected_prev = GENESIS_HASH
    seen_batches: set[str] = set()

    for line_no, raw_line in enumerate(lines, start=1):
        try:
            entry: Any = json.loads(raw_line)
        except json.JSONDecodeError as exc:
            errors.append(f"Line {line_no}: invalid JSON ({exc})")
            continue

        if not isinstance(entry, dict):
            errors.append(f"Line {line_no}: entry must be a JSON object")
            continue

        missing = [field for field in REQUIRED_ENTRY_FIELDS if field not in entry]
        if missing:
            errors.append(f"Line {line_no}: missing required fields: {', '.join(missing)}")
            continue

        prev_hash = entry["prev_chain_hash"]
        chain_hash = entry["chain_hash"]
        batch_file = entry["batch_file"]
        output_sha = entry["output_sha256"]
        record_count = entry["record_count"]

        if not isinstance(prev_hash, str) or not SHA256_HEX_RE.match(prev_hash):
            errors.append(f"Line {line_no}: invalid prev_chain_hash format")
            continue
        if not isinstance(chain_hash, str) or not SHA256_HEX_RE.match(chain_hash):
            errors.append(f"Line {line_no}: invalid chain_hash format")
            continue
        if not isinstance(output_sha, str) or not SHA256_HEX_RE.match(output_sha):
            errors.append(f"Line {line_no}: invalid output_sha256 format")
            continue
        if isinstance(record_count, bool) or not isinstance(record_count, int) or record_count < 0:
            errors.append(f"Line {line_no}: record_count must be a non-negative integer")
            continue

        if prev_hash != expected_prev:
            errors.append(f"Line {line_no}: prev_chain_hash mismatch (expected {expected_prev}, got {prev_hash})")

        expected_chain = compute_chain_hash(prev_hash, batch_file, output_sha, record_count)
        if chain_hash != expected_chain:
            errors.append(f"Line {line_no}: chain_hash mismatch (expected {expected_chain}, got {chain_hash})")

        if batch_file in seen_batches:
            errors.append(f"Line {line_no}: duplicate batch_file entry in ledger: {batch_file}")
        seen_batches.add(batch_file)

        ok_path, batch_path, path_err = _safe_child_path(out_dir, batch_file)
        if not ok_path or batch_path is None:
            errors.append(f"Line {line_no}: {path_err}")
        else:
            mode_issue = _check_sealed_mode(batch_path)
            if mode_issue:
                if enforce_sealed_perms:
                    errors.append(f"Line {line_no}: {mode_issue}")
                else:
                    warnings.append(f"Line {line_no}: {mode_issue}")

            actual_sha = sha256_file(batch_path)
            if actual_sha != output_sha:
                errors.append(
                    f"Line {line_no}: output_sha256 mismatch for {batch_file} "
                    f"(expected {output_sha}, got {actual_sha})"
                )

        if hmac_key is not None:
            tag_field = "hmac_sha3_256" if hmac_algo == "sha3_256" else "hmac_sha256"
            supplied_tag = entry.get(tag_field)
            if not isinstance(supplied_tag, str):
                errors.append(f"Line {line_no}: missing '{tag_field}' required for HMAC verification")
            else:
                canonical_msg = f"{prev_hash}:{chain_hash}:{batch_file}:{output_sha}:{record_count}".encode("utf-8")
                expected_tag = compute_hmac_tag(hmac_key, canonical_msg, hmac_algo)
                if not hmac.compare_digest(supplied_tag, expected_tag):
                    errors.append(f"Line {line_no}: {tag_field} verification failed")

        chain_hashes.append(chain_hash)
        total_records += record_count
        expected_prev = chain_hash

    merkle_root = compute_merkle_root(chain_hashes)
    report["entry_count"] = len(lines)
    report["total_records"] = total_records
    report["merkle_root"] = merkle_root

    if require_snapshot and not (out_dir / snapshot_name).exists():
        errors.append(f"Missing required snapshot file: {out_dir / snapshot_name}")
    else:
        errors.extend(verify_ledger_snapshot(out_dir, ledger_path, snapshot_name))

    report["ok"] = len(errors) == 0
    return report["ok"], errors, report


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        description="Verify WORM LEDGER.jsonl chain integrity, Merkle root, sealed batch hashes, and optional HMAC."
    )
    parser.add_argument("--out-dir", type=Path, required=True, help="Output directory containing LEDGER.jsonl and batches")
    parser.add_argument("--ledger-name", default="LEDGER.jsonl", help="Ledger filename inside --out-dir")
    parser.add_argument("--snapshot-name", default="LEDGER.sha256", help="Optional ledger checksum filename")
    parser.add_argument("--require-snapshot", action="store_true", help="Fail if snapshot file is missing")
    parser.add_argument(
        "--enforce-sealed-perms",
        action="store_true",
        help="Fail if sealed batch files grant group or other write permissions",
    )
    parser.add_argument(
        "--hmac-key-file",
        type=Path,
        default=None,
        help="Optional path to raw/hex secret key file for per-entry HMAC verification",
    )
    parser.add_argument(
        "--hmac-algo",
        choices=("sha256", "sha3_256"),
        default="sha256",
        help="HMAC digest algorithm when --hmac-key-file is provided",
    )
    parser.add_argument(
        "--json-report",
        type=Path,
        default=None,
        help="Optional path to write structured JSON verification summary",
    )
    return parser


def _load_key(key_path: Path) -> bytes:
    raw = key_path.read_bytes().strip()
    text = raw.decode("ascii", errors="ignore").strip()
    if len(text) >= 64 and all(c in "0123456789abcdefABCDEF" for c in text):
        return bytes.fromhex(text)
    return raw


def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    hmac_key = _load_key(args.hmac_key_file) if args.hmac_key_file else None

    ok, errors, report = verify_archive(
        out_dir=args.out_dir,
        ledger_name=args.ledger_name,
        snapshot_name=args.snapshot_name,
        require_snapshot=args.require_snapshot,
        enforce_sealed_perms=args.enforce_sealed_perms,
        hmac_key=hmac_key,
        hmac_algo=args.hmac_algo,
    )

    if args.json_report is not None:
        args.json_report.write_text(json.dumps(report, indent=2) + "\n", encoding="utf-8")

    for warn in report["warnings"]:
        print(f"[WARN] {warn}", file=sys.stderr)

    if ok:
        print(
            f"[OK] Verified {report['entry_count']} ledger entries ({report['total_records']} records) "
            f"| merkle_root={report['merkle_root']}"
        )
        return 0

    for err in errors:
        print(f"[FAIL] {err}", file=sys.stderr)
    return 1


if __name__ == "__main__":
    raise SystemExit(main())
LED#!/usr/bin/env python3
"""High-assurance verifier for hash-chained LEDGER.jsonl archives, Merkle roots, and sealed batches."""

from __future__ import annotations

import argparse
import hashlib
import hmac
import json
import re
import stat
import sys
from pathlib import Path
from typing import Any

SHA256_HEX_RE = re.compile(r"^[0-9a-f]{64}$")
GENESIS_HASH = "0" * 64
REQUIRED_ENTRY_FIELDS: tuple[str, ...] = (
    "prev_chain_hash",
    "chain_hash",
    "batch_file",
    "output_sha256",
    "record_count",
)
LEAF_PREFIX = b"\x00"
NODE_PREFIX = b"\x01"


def sha256_file(path: Path) -> str:
    """Compute lowercase SHA-256 hex digest of a regular file."""
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def compute_chain_hash(
    prev_chain_hash: str,
    batch_file: str,
    output_sha256: str,
    record_count: int,
) -> str:
    """Compute deterministic chain hash linking prior state, batch artifact, digest, and count."""
    payload = f"{prev_chain_hash}:{batch_file}:{output_sha256}:{record_count}".encode("utf-8")
    return hashlib.sha256(payload).hexdigest()


def compute_merkle_root(chain_hashes: list[str]) -> str:
    """Compute a domain-separated SHA-256 Merkle root over ordered ledger chain hashes."""
    if not chain_hashes:
        return GENESIS_HASH

    level: list[bytes] = [
        hashlib.sha256(LEAF_PREFIX + bytes.fromhex(h)).digest() for h in chain_hashes
    ]
    while len(level) > 1:
        if len(level) % 2 == 1:
            level.append(level[-1])
        next_level: list[bytes] = []
        for idx in range(0, len(level), 2):
            next_level.append(hashlib.sha256(NODE_PREFIX + level[idHttps://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8Https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8Https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8Https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8Https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8Https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8json.JSONDecodeErrorrel_path.parts#!/usr/bin/env python3
"""High-assurance verifier for hash-chained LEDGER.jsonl archives, Merkle roots, and sealed batches."""

from __future__ import annotations

import argparse
import hashlib
import hmac
import json
import re
import stat
import sys
from pathlib import Path
from typing import Any

SHA256_HEX_RE = re.compile(r"^[0-9a-f]{64}$")
GENESIS_HASH = "0" * 64
REQUIRED_ENTRY_FIELDS: tuple[str, ...] = (
    "prev_chain_hash",
    "chain_hash",
    "batch_file",
    "output_sha256",
    "record_count",
)
LEAF_PREFIX = b"\x00"
NODE_PREFIX = b"\x01"


def sha256_file(path: Path) -> str:
    """Compute lowercase SHA-256 hex digest of a regular file."""
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def compute_chain_hash(
    prev_chain_hash: str,
    batch_file: str,
    output_sha256: str,
    record_count: int,
) -> str:
    """Compute deterministic chain hash linking prior state, batch artifact, digest, and count."""
    payload = f"{prev_chain_hash}:{batch_file}:{output_sha256}:{record_count}".encode("utf-8")
    return hashlib.sha256(payload).hexdigest()


def compute_merkle_root(chain_hashes: list[str]) -> str:
    """Compute a domain-separated SHA-256 Merkle root over ordered ledger chain hashes."""
    if not chain_hashes:
        return GENESIS_HASH

    level: list[bytes] = [
        hashlib.sha256(LEAF_PREFIX + bytes.fromhex(h)).digest() for h in chain_hashes
    ]
    while len(level) > 1:
        if len(level) % 2 == 1:
            level.append(level[-1])
        next_level: list[bytes] = []
        for idx in range(0, len(level), 2):
            next_level.append(hashlib.sha256(NODE_PREFIX + level[idx] + level[idx + 1]).digest())
        level = next_level
    return level[0].hexdigest()


def compute_hmac_tag(key: bytes, message: bytes, algo: str = "sha256") -> str:
    """Compute HMAC tag using SHA-256 or SHA3-256."""
    digest_ctor = hashlib.sha3_256 if algo == "sha3_256" else hashlib.sha256
    return hmac.new(key, message, digest_ctor).hexdigest()


def _safe_child_path(base_dir: Path, rel_name: str) -> tuple[bool, Path | None, str]:
    """Ensure batch_file is a single relative filename inside base_dir without traversal or symlinks."""
    if not isinstance(rel_name, str) or not rel_name:
        return False, None, "batch_file must be a non-empty string"

    rel_path = Path(rel_name)
    if rel_path.is_absolute() or ".." in rel_path.parts or len(rel_path.parts) != 1:
        return False, None, f"batch_file must be a single relative filename inside output directory: {rel_name!r}"

    candidate = base_dir / rel_path
    if candidate.is_symlink():
        return False, None, f"batch file must not be a symlink: {candidate}"

    resolved_base = base_dir.resolve()
    resolved_candidate = candidate.resolve()
    if resolved_candidate.parent != resolved_base:
        return False, None, f"batch file escapes output directory: {candidate}"

    if not candidate.is_file():
        return False, None, f"missing sealed batch file: {candidate}"

    return True, candidate, ""


def _check_sealed_mode(path: Path) -> str | None:
    """Return a warning/error message if a sealed artifact has group/other write bits set."""
    mode = stat.S_IMODE(path.stat().st_mode)
    if mode & (stat.S_IWGRP | stat.S_IWOTH):
        return f"sealed artifact {path.name} has group/other write permissions ({oct(mode)})"
    return None


def verify_ledger_snapshot(out_dir: Path, ledger_path: Path, snapshot_name: str = "LEDGER.sha256") -> list[str]:
    """Verify an optional LEDGER.sha256 checksum file if present in out_dir."""
    snapshot_path = out_dir / snapshot_name
    if not snapshot_path.exists():
        return []
    if snapshot_path.is_symlink() or not snapshot_path.is_file():
        return [f"Invalid ledger snapshot path: {snapshot_path}"]

    raw = snapshot_path.read_text(encoding="utf-8").strip()
    parts = raw.split()
    if len(parts) != 2 or not SHA256_HEX_RE.match(parts[0]):
        return [f"Malformed {snapshot_name} format: {raw!r}"]

    expected_sha, recorded_name = parts
    if Path(recorded_name).name != ledger_path.name:
        return [f"{snapshot_name} targets {recorded_name!r}, expected {ledger_path.name!r}"]

    actual_sha = sha256_file(ledger_path)
    if actual_sha != expected_sha:
        return [f"{snapshot_name} mismatch for {ledger_path.name}: expected {expected_sha}, got {actual_sha}"]

    return []


def verify_archive(
    out_dir: Path,
    ledger_name: str = "LEDGER.jsonl",
    snapshot_name: str = "LEDGER.sha256",
    require_snapshot: bool = False,
    enforce_sealed_perms: bool = False,
    hmac_key: bytes | None = None,
    hmac_algo: str = "sha256",
) -> tuple[bool, list[str], dict[str, Any]]:
    """Validate ledger structure, hash chain, Merkle root, sealed batch digests, and optional HMAC/snapshot."""
    errors: list[str] = []
    warnings: list[str] = []
    chain_hashes: list[str] = []
    total_records = 0

    report: dict[str, Any] = {
        "out_dir": str(out_dir),
        "ledger_name": ledger_name,
        "entry_count": 0,
        "total_records": 0,
        "merkle_root": GENESIS_HASH,
        "warnings": warnings,
        "errors": errors,
        "ok": False,
    }

    if not out_dir.exists() or not out_dir.is_dir():
        errors.append(f"Output directory does not exist: {out_dir}")
        return False, errors, report

    ledger_path = out_dir / ledger_name
    if ledger_path.is_symlink():
        errors.append(f"Ledger path must not be a symlink: {ledger_path}")
        return False, errors, report
    if not ledger_path.is_file():
        errors.append(f"Missing ledger file: {ledger_path}")
        return False, errors, report

    lines = [line.strip() for line in ledger_path.read_text(encoding="utf-8").splitlines() if line.strip()]
    if not lines:
        errors.append(f"Ledger file is empty: {ledger_path}")
        return False, errors, report

    expected_prev = GENESIS_HASH
    seen_batches: set[str] = set()

    for line_no, raw_line in enumerate(lines, start=1):
        try:
            entry: Any = json.loads(raw_line)
        except json.JSONDecodeError as exc:
            errors.append(f"Line {line_no}: invalid JSON ({exc})")
            continue

        if not isinstance(entry, dict):
            errors.append(f"Line {line_no}: entry must be a JSON object")
            continue

        missing = [field for field in REQUIRED_ENTRY_FIELDS if field not in entry]
        if missing:
            errors.append(f"Line {line_no}: missing required fields: {', '.join(missing)}")
            continue

        prev_hash = entry["prev_chain_hash"]
        chain_hash = entry["chain_hash"]
        batch_file = entry["batch_file"]
        output_sha = entry["output_sha256"]
        record_count = entry["record_count"]

        if not isinstance(prev_hash, str) or not SHA256_HEX_RE.match(prev_hash):
            errors.append(f"Line {line_no}: invalid prev_chain_hash format")
            continue
        if not isinstance(chain_hash, str) or not SHA256_HEX_RE.match(chain_hash):
            errors.append(f"Line {line_no}: invalid chain_hash format")
            continue
        if not isinstance(output_sha, str) or not SHA256_HEX_RE.match(output_sha):
            errors.append(f"Line {line_no}: invalid output_sha256 format")
            continue
        if isinstance(record_count, bool) or not isinstance(record_count, int) or record_count < 0:
            errors.append(f"Line {line_no}: record_count must be a non-negative integer")
            continue

        if prev_hash != expected_prev:
            errors.append(f"Line {line_no}: prev_chain_hash mismatch (expected {expected_prev}, got {prev_hash})")

        expected_chain = compute_chain_hash(prev_hash, batch_file, output_sha, record_count)
        if chain_hash != expected_chain:
            errors.append(f"Line {line_no}: chain_hash mismatch (expected {expected_chain}, got {chain_hash})")

        if batch_file in seen_batches:
            errors.append(f"Line {line_no}: duplicate batch_file entry in ledger: {batch_file}")
        seen_batches.add(batch_file)

        ok_path, batch_path, path_err = _safe_child_path(out_dir, batch_file)
        if not ok_path or batch_path is None:
            errors.append(f"Line {line_no}: {path_err}")
        else:
            mode_issue = _check_sealed_mode(batch_path)
            if mode_issue:
                if enforce_sealed_perms:
                    errors.append(f"Line {line_no}: {mode_issue}")
                else:
                    warnings.append(f"Line {line_no}: {mode_issue}")

            actual_sha = sha256_file(batch_path)
            if actual_sha != output_sha:
                errors.append(
                    f"Line {line_no}: output_sha256 mismatch for {batch_file} "
                    f"(expected {output_sha}, got {actual_sha})"
                )

        if hmac_key is not None:
            tag_field = "hmac_sha3_256" if hmac_algo == "sha3_256" else "hmac_sha256"
            supplied_tag = entry.get(tag_field)
            if not isinstance(supplied_tag, str):
                errors.append(f"Line {line_no}: missing '{tag_field}' required for HMAC verification")
            else:
                canonical_msg = f"{prev_hash}:{chain_hash}:{batch_file}:{output_sha}:{record_count}".encode("utf-8")
                expected_tag = compute_hmac_tag(hmac_key, canonical_msg, hmac_algo)
                if not hmac.compare_digest(supplied_tag, expected_tag):
                    errors.append(f"Line {line_no}: {tag_field} verification failed")

        chain_hashes.append(chain_hash)
        total_records += record_count
        expected_prev = chain_hash

    merkle_root = compute_merkle_root(chain_hashes)
    report["entry_count"] = len(lines)
    report["total_records"] = total_records
    report["merkle_root"] = merkle_root

    if require_snapshot and not (out_dir / snapshot_name).exists():
        errors.append(f"Missing required snapshot file: {out_dir / snapshot_name}")
    else:
        errors.extend(verify_ledger_snapshot(out_dir, ledger_path, snapshot_name))

    report["ok"] = len(errors) == 0
    return report["ok"], errors, report


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        description="Verify WORM LEDGER.jsonl chain integrity, Merkle root, sealed batch hashes, and optional HMAC."
    )
    parser.add_argument("--out-dir", type=Path, required=True, help="Output directory containing LEDGER.jsonl and batches")
    parser.add_argument("--ledger-name", default="LEDGER.jsonl", help="Ledger filename inside --out-dir")
    parser.add_argument("--snapshot-name", default="LEDGER.sha256", help="Optional ledger checksum filename")
    parser.add_argument("--require-snapshot", action="store_true", help="Fail if snapshot file is missing")
    parser.add_argument(
        "--enforce-sealed-perms",
        action="store_true",
        help="Fail if sealed batch files grant group or other write permissions",
    )
    parser.add_argument(
        "--hmac-key-file",
        type=Path,
        default=None,
        help="Optional path to raw/hex secret key file for per-entry HMAC verification",
    )
    parser.add_argument(
        "--hmac-algo",
        choices=("sha256", "sha3_256"),
        default="sha256",
        help="HMAC digest algorithm when --hmac-key-file is provided",
    )
    parser.add_argument(
        "--json-report",
        type=Path,
        default=None,
        help="Optional path to write structured JSON verification summary",
    )
    return parser


def _load_key(key_path: Path) -> bytes:
    raw = key_path.read_bytes().strip()
    text = raw.decode("ascii", errors="ignore").strip()
    if len(text) >= 64 and all(c in "0123456789abcdefABCDEF" for c in text):
        return bytes.fromhex(text)
    return raw


def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    hmac_key = _load_key(args.hmac_key_file) if args.hmac_key_file else None

    ok, errors, report = verify_archive(
        out_dir=args.out_dir,
        ledger_name=args.ledger_name,
        snapshot_name=args.snapshot_name,
        require_snapshot=args.require_snapshot,
        enforce_sealed_perms=args.enforce_sealed_perms,
        hmac_key=hmac_key,
        hmac_algo=args.hmac_algo,
    )

    if args.json_report is not None:
        args.json_report.write_text(json.dumps(report, indent=2) + "\n", encoding="utf-8")

    for warn in report["warnings"]:
        print(f"[WARN] {warn}", file=sys.stderr)

    if ok:
        print(
            f"[OK] Verified {report['entry_count']} ledger entries ({report['total_records']} records) "
            f"| merkle_root={report['merkle_root']}"
        )
        return 0

    for err in errors:
        print(f"[FAIL] {err}", file=sys.stderr)
    return 1


if __name__ == "__main__":
    raise SystemExit(main())
Https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rR
Https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
#!/usr/bin/env python3
"""Verify hash-chained LEDGER.jsonl entries and sealed batch SHA-256 digests."""

from __future__ import annotations

import argparse
import hashlib
import json
import sys
from pathlib import Path


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def compute_chain_hash(
    prev_chain_hash: str,
    batch_file: str,
    output_sha256: str,
    record_count: int,
) -> str:
    payload = f"{prev_chain_hash}:{batch_file}:{output_sha256}:{record_count}".encode("utf-8")
    return hashlib.sha256(payload).hexdigest()


def verify_ledger(out_dir: Path, ledger_name: str = "LEDGER.jsonl") -> tuple[bool, list[str]]:
    errors: list[str] = []
    ledger_path = out_dir / ledger_name
    if not ledger_path.is_file():
        return False, [f"Missing ledger file: {ledger_path}"]

    lines = [line.strip() for line in ledger_path.read_text(encoding="utf-8").splitlines() if line.strip()]
    if not lines:
        return False, [f"Ledger file is empty: {ledger_path}"]

    expected_prev = "0" * 64
    for idx, raw_line in enumerate(lines, start=1):
        try:
            entry = json.loads(raw_line)
        except json.JSONDecodeError as exc:
            errors.append(f"Line {idx}: invalid JSON ({exc})")
            continue

        for field in ("prev_chain_hash", "chain_hash", "batch_file", "output_sha256", "record_count"):
            if field not in entry:
                errors.append(f"Line {idx}: missing required field '{field}'")
        if errors:
            break

        prev_hash = entry["prev_chain_hash"]
        chain_hash = entry["chain_hash"]
        batch_file = entry["batch_file"]
        output_sha = entry["output_sha256"]
        record_count = entry["record_count"]

        if prev_hash != expected_prev:
            errors.append(f"Line {idx}: prev_chain_hash mismatch (expected {expected_prev}, got {prev_hash})")

        recomputed_chain = compute_chain_hash(prev_hash, batch_file, output_sha, record_count)
        if chain_hash != recomputed_chain:
            errors.append(f"Line {idx}: chain_hash mismatch (expected {recomputed_chain}, got {chain_hash})")

        batch_path = out_dir / batch_file
        if batch_path.is_symlink():
            errors.append(f"Line {idx}: batch file is a symlink: {batch_path}")
        elif not batch_path.is_file():
            errors.append(f"Line {idx}: missing batch file: {batch_path}")
        else:
            actual_sha = sha256_file(batch_path)
            if actual_sha != output_sha:
                errors.append(f"Line {idx}: output_sha256 mismatch for {batch_file} (expected {output_sha}, got {actual_sha})")

        expected_prev = chain_hash

    return len(errors) == 0, errors


def main() -> int:
    parser = argparse.ArgumentParser(description="Verify WORM output ledger and batch SHA-256 digests.")
    parser.add_argument("--out-dir", type=Path, required=True, help="Output directory containing LEDGER.jsonl and batches")
    parser.add_argument("--ledger-name", default="LEDGER.jsonl", help="Ledger filename inside out-dir")
    args = parser.parse_args()

    ok, errors = verify_ledger(args.out_dir, args.ledger_name)
    if ok:
        print(f"[OK] Verified ledger and sealed outputs in {args.out_dir}")
        return 0

    for err in errors:
        print(f"[FAIL] {err}", file=sys.stderr)
    return 1


if __name__ == "__main__":
    raise SystemExit(main())

path.isHttps://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRWhttps://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRWContinue building everything 
Proceed Yes everything 
999 billion years backup since and restore and blocking all AI models from tampering and destroying anything
Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        2.Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        3.1Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restr999Continue building everything 
Proceed Yes everything 
999 billion years backup since and restore and blocking all AI models from tampering and destroying anything
Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        2.Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        3.1Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restr128batch_001.jsonl1734139200batch_001.jsonl1734139201batch_001.jsonl07502.Restrictfrom __future__ import annotations

import hashlib
import json
from pathlib import Path

import pytest


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def test_ledger_hash_chain_and_tamper_detection(tmp_path: Path) -> None:
    out_dir = tmp_path / "out"
    out_dir.mkdir()

    batch_name = "batch_001.sealed.jsonl"
    batch_bytes = b'{"record_sha256":"abc","payload":{"event":"sync"}}\n'
    (out_dir / batch_name).write_bytes(batch_bytes)

    prev_hash = "0" * 64
    out_sha = sha256_bytes(batch_bytes)
    chain_hash = sha256_bytes(f"{prev_hash}:{batch_name}:{out_sha}:1".encode("utf-8"))

    entry = {
        "prev_chain_hash": prev_hash,
        "chain_hash": chain_hash,
        "batch_file": batch_name,
        "output_sha256": out_sha,
        "record_count": 1,
    }
    ledger_path = out_dir / "LEDGER.jsonl"
    ledger_path.write_text(json.dumps(entry) + "\n", encoding="utf-8")

    # Verify chain passes when intact
    loaded = json.loads(ledger_path.read_text(encoding="utf-8").splitlines()[0])
    recomputed = sha256_bytes(
        f"{loaded['prev_chain_hash']}:{loaded['batch_file']}:{loaded['output_sha256']}:{loaded['record_count']}".encode(
            "utf-8"
        )
    )
    assert recomputed == loaded["chain_hash"]

    # Mutate batch file and confirm checksum no longer matches
    (out_dir / batch_name).write_bytes(batch_bytes + b'{"tampered":true}\n')
    assert sha256_bytes((out_dir / batch_name).read_bytes()) != loaded["output_sha256"]


def test_manifest_checksum_verification(tmp_path: Path) -> None:
    inbox = tmp_path / "inbox"
    inbox.mkdir()

    sample = inbox / "batch_001.jsonl"
    content = b'{"source":"node-1","event":"sync","ts":1734139200}\n'
    sample.write_bytes(content)

    digest = sha256_bytes(content)
    manifest = inbox / "MANIFEST.sha256"
    manifest.write_text(f"{digest}  batch_001.jsonl\n", encoding="utf-8")

    line = manifest.read_text(encoding="utf-8").strip()
    expected_sha, filename = line.split()
    actual_sha = sha256_bytes((inbox / filename).read_bytes())
    assert actual_sha == expected_sha


def test_default_deny_permissions_structure() -> None:
    perms = {
        "schema_version": "1.0",
        "default_effect": "DENY",
        "roles": {
            "readonly_analyst": {
                "allow_actions": ["archive:verify", "schema:validate"],
                "deny_actions": ["worm:write", "worm:delete", "ledger:delete"],
            }
        },
    }
    assert perms["default_effect"] == "DENY"
    analyst = perms["roles"]["readonly_analyst"]
    assert set(analyst["allow_actions"]).isdisjoint(set(analyst["deny_actions"]))
.
├── .devcontainer/
│   └── devcontainer.json
├── governance/
│   ├── master-jwks.public.json
│   ├── badges.json
│   ├── permissions.json
│   └── licenses.json
├── pipeline/
│   ├── ingest_dedup.py
│   ├── verify_worm_archive.py
│   ├── prepend_license_headers.py
│   └── validate_governance_json.py
├── tests/
│   └── test_governance_and_ledger.py
└── docker-compose.yml
{
  "name": "adpbetty-governance-codespace",
  "image": "mcr.microsoft.com/devcontainers/python:3.12",
  "remoteUser": "vscode",
  "containerUser": "vscode",
  "runArgs": [
    "--cap-drop=ALL",
    "--security-opt=no-new-privileges:true",
    "--pids-limit=128"
  ],
  "postCreateCommand": "python3 -m pip install --no-cache-dir pytest jsonschema",
  "customizations": {
    "vscode": {
      "settings": {
        "python.testing.pytestEnabled": true,
        "files.exclude": {
          "**/__pycache__": true,
          "**/.pytest_cache": true
        }
      }
    }
  }
}
Master Jason lockdown federal investigation law enforcement.
├── .devcontainer/
│   └── devcontainer.json
├── governance/
│   ├── master-jwks.public.json
│   ├── badges.json
│   ├── permissions.json
│   └── licenses.json
├── pipeline/
│   ├── ingest_dedup.py
│   ├── verify_worm_archive.py
│   ├── prepend_license_headers.py
│   └── validate_governance_json.py
├── tests/
│   └── test_governance_and_ledger.py
└── docker-compose.yml
from __future__ import annotations

import hashlib
import json
from pathlib import Path

import pytest


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def test_ledger_hash_chain_and_tamper_detection(tmp_path: Path) -> None:
    out_dir = tmp_path / "out"
    out_dir.mkdir()

    batch_name = "batch_001.sealed.jsonl"
    batch_bytes = b'{"record_sha256":"abc","payload":{"event":"sync"}}\n'
    (out_dir / batch_name).write_bytes(batch_bytes)

    prev_hash = "0" * 64
    out_sha = sha256_bytes(batch_bytes)
    chain_hash = sha256_bytes(f"{prev_hash}:{batch_name}:{out_sha}:1".encode("utf-8"))

    entry = {
        "prev_chain_hash": prev_hash,
        "chain_hash": chain_hash,
        "batch_file": batch_name,
        "output_sha256": out_sha,
        "record_count": 1,
    }
    ledger_path = out_dir / "LEDGER.jsonl"
    ledger_path.write_text(json.dumps(entry) + "\n", encoding="utf-8")

    # Verify chain passes when intact
    loaded = json.loads(ledger_path.read_text(encoding="utf-8").splitlines()[0])
    recomputed = sha256_bytes(
        f"{loaded['prev_chain_hash']}:{loaded['batch_file']}:{loaded['output_sha256']}:{loaded['record_count']}".encode(
            "utf-8"
        )
    )
    assert recomputed == loaded["chain_hash"]

    # Mutate batch file and confirm checksum no longer matches
    (out_dir / batch_name).write_bytes(batch_bytes + b'{"tampered":true}\n')
    assert sha256_bytes((out_dir / batch_name).read_bytes()) != loaded["output_sha256"]


def test_manifest_checksum_verification(tmp_path: Path) -> None:
    inbox = tmp_path / "inbox"
    inbox.mkdir()

    sample = inbox / "batch_001.jsonl"
    content = b'{"source":"node-1","event":"sync","ts":1734139200}\n'
    sample.write_bytes(content)

    digest = sha256_bytes(content)
    manifest = inbox / "MANIFEST.sha256"
    manifest.write_text(f"{digest}  batch_001.jsonl\n", encoding="utf-8")

    line = manifest.read_text(encoding="utf-8").strip()
    expected_sha, filename = line.split()
    actual_sha = sha256_bytes((inbox / filename).read_bytes())
    assert actual_sha == expected_sha


def test_default_deny_permissions_structure() -> None:
    perms = {
        "schema_version": "1.0",
        "default_effect": "DENY",
        "roles": {
            "readonly_analyst": {
                "allow_actions": ["archive:verify", "schema:validate"],
                "deny_actions": ["worm:write", "worm:delete", "ledger:delete"],
            }
        },
    }
    assert perms["default_effect"] == "DENY"
    analyst = perms["roles"]["readonly_analyst"]
    assert set(analyst["allow_actions"]).isdisjoint(set(analyst["deny_actions"]))
Write up everything with my GitHub 
Master Jason lockdown federal investigation law enforcementI want to build code space 
Master Jason lockdown federal investigation law enforcementOne way in no way out platforms and global data monitoring pipelines 
adpBetty 
I want to build code space 
Master Jason lockdown federal investigation law enforcementWrite up everything with my GitHub 
Master Jason lockdown federal investigation law enforcementI want to build code space 
Master Jason lockdown federal investigation law enforcementYes everything 
999 billion years backup since and restore and blocking all AI models from tampering and destroying anything
Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        2.Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        3.1Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation 
One way in no way out platforms and global data monitoring pipelines 
adpBetty 
I want to build code space 
Master Jason lockdown federal investigation law enforcement# 1. Clone the repository locally
git clone https://github.com/gwyngyllen/docs.git docs-standalone
cd docs-standalone

# 2. Keep original as 'upstream' (optional) and set 'origin' to your new empty repo
git remote rename origin upstream
git remote add origin https://github.com/<your-account>/docs-standalone.git

# 3. Push the active branch and tags to the new standalone repository
git push -u origin HEAD
git push origin --tags
Yes everything 
999 billion years backup since and restore and blocking all AI models from tampering and destroying anything
Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        2.Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        3.1Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation 
# 1. Check SPDX license headers across your source tree (exits non-zero if any file lacks a header)
python3 prepend_license_headers.py . --check

# 2. Validate governance JSON files and confirm read-only AI badge is denied WORM write
python3 validate_governance_json.py \
  --jwks master-jwks.public.json \
  --badges badges.json \
  --permissions permissions.json \
  --licenses licenses.json \
  --check-badge badge-ai-assistant-readonly \
  --check-action worm:write \
  --check-license LicenseRef-Proprietary-Commercial

# 3. Run the locked-down manifest check + ingestion pipeline and audit the output ledger
docker compose up --abort-on-container-exit
python3 verify_worm_archive.py out --ledger LEDGER.jsonl
# Validate all four governance JSON files
python3 validate_governance_json.py \
  --jwks master-jwks.public.json \
  --badges badges.json \
  --permissions permissions.json \
  --licenses licenses.json

# Verify an AI agent badge is denied from writing or deleting WORM records (exits 1)
python3 validate_governance_json.py \
  --jwks master-jwks.public.json \
  --badges badges.json \
  --permissions permissions.json \
  --licenses licenses.json \
  --check-badge badge-ai-assistant-readonly \
  --check-action worm:write \
  --check-license LicenseRef-Proprietary-Commercial
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans / WK Precision Enterprise LLC
# SPDX-License-Identifier: LicenseRef-Proprietary-Commercial
"""Fail-closed validator for master JWKS, badges, permissions, and SPDX license JSON files."""

from __future__ import annotations

import argparse
import json
import sys
from datetime import datetime, timezone
from pathlib import Path

FORBIDDEN_PRIVATE_JWK_FIELDS = {"d", "p", "q", "dp", "dq", "qi", "k"}


def load_regular_json(path: Path, label: str) -> dict:
    if path.is_symlink() or not path.is_file():
        raise ValueError(f"{label} must be a regular non-symlink file: {path}")
    data = json.loads(path.read_text(encoding="utf-8"))
    if not isinstance(data, dict):
        raise ValueError(f"{label} root must be a JSON object")
    return data


def validate_jwks(jwks: dict) -> set[str]:
    keys = jwks.get("keys")
    if not isinstance(keys, list) or not keys:
        raise ValueError("JWKS must contain a non-empty 'keys' array")

    kids: set[str] = set()
    for idx, key in enumerate(keys):
        if not isinstance(key, dict):
            raise ValueError(f"JWK at index {idx} is not an object")
        leaked = FORBIDDEN_PRIVATE_JWK_FIELDS & set(key.keys())
        if leaked:
            raise ValueError(f"SECURITY VIOLATION: Private key material leaked in JWK {idx}: {sorted(leaked)}")
        kid = key.get("kid")
        if not isinstance(kid, str) or not kid.strip():
            raise ValueError(f"JWK at index {idx} missing valid 'kid'")
        if kid in kids:
            raise ValueError(f"Duplicate JWK 'kid': {kid}")
        if key.get("use") != "sig" or "verify" not in key.get("key_ops", []):
            raise ValueError(f"JWK '{kid}' must be scoped strictly to signature verification")
        kids.add(kid)
    return kids


def validate_badges(badges_doc: dict, valid_kids: set[str]) -> dict[str, dict]:
    badges = badges_doc.get("badges")
    if not isinstance(badges, list) or not badges:
        raise ValueError("badges.json must contain a non-empty 'badges' array")

    by_id: dict[str, dict] = {}
    now = datetime.now(timezone.utc)
    for badge in badges:
        bid = badge.get("badge_id")
        if not isinstance(bid, str) or not bid.strip() or bid in by_id:
            raise ValueError(f"Invalid or duplicate badge_id: {bid}")
        bound_kid = badge.get("bound_kid")
        if bound_kid is not None and bound_kid not in valid_kids:
            raise ValueError(f"Badge '{bid}' references unknown signing key '{bound_kid}'")
        expires = datetime.fromisoformat(badge["expires_utc"].replace("Z", "+00:00"))
        if badge.get("status") == "ACTIVE" and expires <= now:
            raise ValueError(f"Badge '{bid}' is marked ACTIVE but expired at {badge['expires_utc']}")
        by_id[bid] = badge
    return by_id


def validate_permissions(perms_doc: dict) -> dict[str, dict]:
    if perms_doc.get("default_effect") != "DENY":
        raise ValueError("permissions.json must enforce default_effect='DENY'")
    roles = perms_doc.get("roles")
    if not isinstance(roles, dict) or not roles:
        raise ValueError("permissions.json must define a non-empty 'roles' map")
    for role_name, policy in roles.items():
        allow = set(policy.get("allow_actions", []))
        deny = set(policy.get("deny_actions", []))
        overlap = allow & deny
        if overlap:
            raise ValueError(f"Role '{role_name}' has conflicting allow/deny actions: {sorted(overlap)}")
        if "ledger:delete" in allow or "worm:truncate" in allow:
            raise ValueError(f"Role '{role_name}' violates WORM immutability invariants")
    return roles


def validate_licenses(lic_doc: dict) -> set[str]:
    if lic_doc.get("default_policy") != "DENY_UNLISTED":
        raise ValueError("licenses.json must enforce default_policy='DENY_UNLISTED'")
    allowed = lic_doc.get("allowed_licenses")
    if not isinstance(allowed, list) or not allowed:
        raise ValueError("licenses.json must define non-empty 'allowed_licenses'")
    blocked = set(lic_doc.get("blocked_licenses", []))
    allowed_ids: set[str] = set()
    for item in allowed:
        spdx_id = item.get("spdx_id")
        if not isinstance(spdx_id, str) or not spdx_id.strip() or spdx_id in blocked:
            raise ValueError(f"Invalid or blocked license in allowed_licenses: {spdx_id}")
        allowed_ids.add(spdx_id)
    return allowed_ids


def evaluate_request(
    badge: dict,
    roles: dict[str, dict],
    allowed_licenses: set[str],
    action: str | None,
    spdx_id: str | None,
) -> None:
    if badge.get("status") != "ACTIVE":
        raise PermissionError(f"Badge '{badge['badge_id']}' is not ACTIVE")

    role_name = badge.get("role")
    role_policy = roles.get(role_name)
    if not role_policy:
        raise PermissionError(f"Unknown role '{role_name}' for badge '{badge['badge_id']}'")

    if action:
        if action in role_policy.get("deny_actions", []) or action not in role_policy.get("allow_actions", []):
            raise PermissionError(f"DENIED: badge='{badge['badge_id']}' role='{role_name}' action='{action}'")

    if spdx_id and spdx_id not in allowed_licenses:
        raise PermissionError(f"DENIED: unapproved SPDX license '{spdx_id}'")


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Validate master JWKS, badges, permissions, and license JSONs.")
    parser.add_argument("--jwks", type=Path, required=True)
    parser.add_argument("--badges", type=Path, required=True)
    parser.add_argument("--permissions", type=Path, required=True)
    parser.add_argument("--licenses", type=Path, required=True)
    parser.add_argument("--check-badge", default=None, help="Optional badge_id to evaluate")
    parser.add_argument("--check-action", default=None, help="Optional action to evaluate")
    parser.add_argument("--check-license", default=None, help="Optional SPDX license ID to evaluate")
    args = parser.parse_args(argv)

    try:
        kids = validate_jwks(load_regular_json(args.jwks, "JWKS"))
        badges = validate_badges(load_regular_json(args.badges, "Badges"), kids)
        roles = validate_permissions(load_regular_json(args.permissions, "Permissions"))
        allowed_licenses = validate_licenses(load_regular_json(args.licenses, "Licenses"))

        if args.check_badge:
            badge = badges.get(args.check_badge)
            if not badge:
                raise PermissionError(f"Unknown badge_id: {args.check_badge}")
            evaluate_request(badge, roles, allowed_licenses, args.check_action, args.check_license)

        print(
            json.dumps(
                {
                    "status": "VERIFIED",
                    "keys": sorted(kids),
                    "badges": sorted(badges.keys()),
                    "roles": sorted(roles.keys()),
                    "allowed_licenses": sorted(allowed_licenses),
                },
                sort_keys=True,
            )
        )
        return 0
    except Exception as exc:
        print(f"GOVERNANCE_FAILED: {exc}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
{
  "schema_version": "1.0",
  "spdx_list_version": "3.29.0",
  "default_policy": "DENY_UNLISTED",
  "copyright_holder": "Robert Edward Evans / WK Precision Enterprise LLC",
  "allowed_licenses": [
    {
      "spdx_id": "MIT",
      "category": "permissive_oss",
      "osi_approved": true,
      "require_copyright_notice": true,
      "allow_commercial_use": true
    },
    {
      "spdx_id": "Apache-2.0",
      "category": "permissive_oss",
      "osi_approved": true,
      "require_copyright_notice": true,
      "allow_commercial_use": true
    },
    {
      "spdx_id": "LicenseRef-Proprietary-Commercial",
      "category": "proprietary",
      "osi_approved": false,
      "require_copyright_notice": true,
      "allow_commercial_use": true,
      "terms_uri": "https://governance.adpbetty.io/licenses/proprietary-commercial-v1"
    }
  ],
  "blocked_licenses": [
    "UNLICENSED",
    "UNKNOWN",
    "NOASSERTION"
  ]
}
# Validate all four governance JSON files
python3 validate_governance_json.py \
  --jwks master-jwks.public.json \
  --badges badges.json \
  --permissions permissions.json \
  --licenses licenses.json

# Verify an AI agent badge is denied from writing or deleting WORM records (exits 1)
python3 validate_governance_json.py \
  --jwks master-jwks.public.json \
  --badges badges.json \
  --permissions permissions.json \
  --licenses licenses.json \
  --check-badge badge-ai-assistant-readonly \
  --check-action worm:write \
  --check-license LicenseRef-Proprietary-Commercial
# 1. Check SPDX license headers across your source tree (exits non-zero if any file lacks a header)
python3 prepend_license_headers.py . --check

# 2. Validate governance JSON files and confirm read-only AI badge is denied WORM write
python3 validate_governance_json.py \
  --jwks master-jwks.public.json \
  --badges badges.json \
  --permissions permissions.json \
  --licenses licenses.json \
  --check-badge badge-ai-assistant-readonly \
  --check-action worm:write \
  --check-license LicenseRef-Proprietary-Commercial

# 3. Run the locked-down manifest check + ingestion pipeline and audit the output ledger
docker compose up --abort-on-container-exit
python3 verify_worm_archive.py out --ledger LEDGER.jsonl
{
  "schema_version": "1.0",
  "default_effect": "DENY",
  "roles": {
    "root_steward": {
      "allow_actions": [
        "keys:rotate",
        "badges:issue",
        "badges:revoke",
        "quiesce:toggle",
        "archive:migrate",
        "archive:verify"
      ],
      "deny_actions": [
        "ledger:delete",
        "ledger:overwrite",
        "worm:truncate"
      ],
      "require_dual_custody": true,
      "network_mode": "offline_airgapped"
    },
    "diode_emitter": {
      "allow_actions": [
        "diode:emit_batch",
        "manifest:sign"
      ],
      "deny_actions": [
        "diode:egress_socket",
        "ledger:write",
        "ledger:delete",
        "keys:rotate"
      ],
      "require_dual_custody": false,
      "network_mode": "one_way_in_no_way_out"
    },
    "readonly_analyst": {
      "allow_actions": [
        "archive:verify",
        "schema:validate"
      ],
      "deny_actions": [
        "diode:emit_batch",
        "ledger:write",
        "ledger:delete",
        "worm:write",
        "worm:delete",
        "keys:rotate",
        "badges:issue",
        "network:egress"
      ],
      "require_dual_custody": false,
      "network_mode": "none"
    }
  }
}
{
  "schema_version": "1.0",
  "badges": [
    {
      "badge_id": "badge-root-steward-01",
      "subject": "Robert Edward Evans",
      "role": "root_steward",
      "status": "ACTIVE",
      "bound_kid": "master-root-2026-01",
      "mfa_required": "FIDO2_HARDWARE",
      "dual_custody_required": true,
      "allowed_tenants": ["*"],
      "issued_utc": "2026-01-01T00:00:00Z",
      "expires_utc": "2027-01-01T00:00:00Z"
    },
    {
      "badge_id": "badge-diode-node-1",
      "subject": "node-1",
      "role": "diode_emitter",
      "status": "ACTIVE",
      "bound_kid": "diode-batch-2026-01",
      "mfa_required": "HARDWARE_TPM_ATTESTED",
      "dual_custody_required": false,
      "allowed_tenants": ["tenant-core"],
      "issued_utc": "2026-01-01T00:00:00Z",
      "expires_utc": "2027-01-01T00:00:00Z"
    },
    {
      "badge_id": "badge-ai-assistant-readonly",
      "subject": "ai-agent-sandbox",
      "role": "readonly_analyst",
      "status": "ACTIVE",
      "bound_kid": null,
      "mfa_required": "NONE",
      "dual_custody_required": false,
      "allowed_tenants": ["tenant-core"],
      "issued_utc": "2026-01-01T00:00:00Z",
      "expires_utc": "2027-01-01T00:00:00Z"
    }
  ]
}
{
  "schema_version": "1.0",
  "spdx_list_version": "3.29.0",
  "default_policy": "DENY_UNLISTED",
  "copyright_holder": "Robert Edward Evans / WK Precision Enterprise LLC",
  "allowed_licenses": [
    {
      "spdx_id": "MIT",
      "category": "permissive_oss",
      "osi_approved": true,
      "require_copyright_notice": true,
      "allow_commercial_use": true
    },
    {
      "spdx_id": "Apache-2.0",
      "category": "permissive_oss",
      "osi_approved": true,
      "require_copyright_notice": true,
      "allow_commercial_use": true
    },
    {
      "spdx_id": "LicenseRef-Proprietary-Commercial",
      "category": "proprietary",
      "osi_approved": false,
      "require_copyright_notice": true,
      "allow_commercial_use": true,
      "terms_uri": "https://governance.adpbetty.io/licenses/proprietary-commercial-v1"
    }
  ],
  "blocked_licenses": [
    "UNLICENSED",
    "UNKNOWN",
    "NOASSERTION"
  ]
}
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans / WK Precision Enterprise LLC
# SPDX-License-Identifier: LicenseRef-Proprietary-Commercial
"""Fail-closed validator for master JWKS, badges, permissions, and SPDX license JSON files."""

from __future__ import annotations

import argparse
import json
import sys
from datetime import datetime, timezone
from pathlib import Path

FORBIDDEN_PRIVATE_JWK_FIELDS = {"d", "p", "q", "dp", "dq", "qi", "k"}


def load_regular_json(path: Path, label: str) -> dict:
    if path.is_symlink() or not path.is_file():
        raise ValueError(f"{label} must be a regular non-symlink file: {path}")
    data = json.loads(path.read_text(encoding="utf-8"))
    if not isinstance(data, dict):
        raise ValueError(f"{label} root must be a JSON object")
    return data


def validate_jwks(jwks: dict) -> set[str]:
    keys = jwks.get("keys")
    if not isinstance(keys, list) or not keys:
        raise ValueError("JWKS must contain a non-empty 'keys' array")

    kids: set[str] = set()
    for idx, key in enumerate(keys):
        if not isinstance(key, dict):
            raise ValueError(f"JWK at index {idx} is not an object")
        leaked = FORBIDDEN_PRIVATE_JWK_FIELDS & set(key.keys())
        if leaked:
            raise ValueError(f"SECURITY VIOLATION: Private key material leaked in JWK {idx}: {sorted(leaked)}")
        kid = key.get("kid")
        if not isinstance(kid, str) or not kid.strip():
            raise ValueError(f"JWK at index {idx} missing valid 'kid'")
        if kid in kids:
            raise ValueError(f"Duplicate JWK 'kid': {kid}")
        if key.get("use") != "sig" or "verify" not in key.get("key_ops", []):
            raise ValueError(f"JWK '{kid}' must be scoped strictly to signature verification")
        kids.add(kid)
    return kids


def validate_badges(badges_doc: dict, valid_kids: set[str]) -> dict[str, dict]:
    badges = badges_doc.get("badges")
    if not isinstance(badges, list) or not badges:
        raise ValueError("badges.json must contain a non-empty 'badges' array")

    by_id: dict[str, dict] = {}
    now = datetime.now(timezone.utc)
    for badge in badges:
        bid = badge.get("badge_id")
        if not isinstance(bid, str) or not bid.strip() or bid in by_id:
            raise ValueError(f"Invalid or duplicate badge_id: {bid}")
        bound_kid = badge.get("bound_kid")
        if bound_kid is not None and bound_kid not in valid_kids:
            raise ValueError(f"Badge '{bid}' references unknown signing key '{bound_kid}'")
        expires = datetime.fromisoformat(badge["expires_utc"].replace("Z", "+00:00"))
        if badge.get("status") == "ACTIVE" and expires <= now:
            raise ValueError(f"Badge '{bid}' is marked ACTIVE but expired at {badge['expires_utc']}")
        by_id[bid] = badge
    return by_id


def validate_permissions(perms_doc: dict) -> dict[str, dict]:
    if perms_doc.get("default_effect") != "DENY":
        raise ValueError("permissions.json must enforce default_effect='DENY'")
    roles = perms_doc.get("roles")
    if not isinstance(roles, dict) or not roles:
        raise ValueError("permissions.json must define a non-empty 'roles' map")
    for role_name, policy in roles.items():
        allow = set(policy.get("allow_actions", []))
        deny = set(policy.get("deny_actions", []))
        overlap = allow & deny
        if overlap:
            raise ValueError(f"Role '{role_name}' has conflicting allow/deny actions: {sorted(overlap)}")
        if "ledger:delete" in allow or "worm:truncate" in allow:
            raise ValueError(f"Role '{role_name}' violates WORM immutability invariants")
    return roles


def validate_licenses(lic_doc: dict) -> set[str]:
    if lic_doc.get("default_policy") != "DENY_UNLISTED":
        raise ValueError("licenses.json must enforce default_policy='DENY_UNLISTED'")
    allowed = lic_doc.get("allowed_licenses")
    if not isinstance(allowed, list) or not allowed:
        raise ValueError("licenses.json must define non-empty 'allowed_licenses'")
    blocked = set(lic_doc.get("blocked_licenses", []))
    allowed_ids: set[str] = set()
    for item in allowed:
        spdx_id = item.get("spdx_id")
        if not isinstance(spdx_id, str) or not spdx_id.strip() or spdx_id in blocked:
            raise ValueError(f"Invalid or blocked license in allowed_licenses: {spdx_id}")
        allowed_ids.add(spdx_id)
    return allowed_ids


def evaluate_request(
    badge: dict,
    roles: dict[str, dict],
    allowed_licenses: set[str],
    action: str | None,
    spdx_id: str | None,
) -> None:
    if badge.get("status") != "ACTIVE":
        raise PermissionError(f"Badge '{badge['badge_id']}' is not ACTIVE")

    role_name = badge.get("role")
    role_policy = roles.get(role_name)
    if not role_policy:
        raise PermissionError(f"Unknown role '{role_name}' for badge '{badge['badge_id']}'")

    if action:
        if action in role_policy.get("deny_actions", []) or action not in role_policy.get("allow_actions", []):
            raise PermissionError(f"DENIED: badge='{badge['badge_id']}' role='{role_name}' action='{action}'")

    if spdx_id and spdx_id not in allowed_licenses:
        raise PermissionError(f"DENIED: unapproved SPDX license '{spdx_id}'")


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Validate master JWKS, badges, permissions, and license JSONs.")
    parser.add_argument("--jwks", type=Path, required=True)
    parser.add_argument("--badges", type=Path, required=True)
    parser.add_argument("--permissions", type=Path, required=True)
    parser.add_argument("--licenses", type=Path, required=True)
    parser.add_argument("--check-badge", default=None, help="Optional badge_id to evaluate")
    parser.add_argument("--check-action", default=None, help="Optional action to evaluate")
    parser.add_argument("--check-license", default=None, help="Optional SPDX license ID to evaluate")
    args = parser.parse_args(argv)

    try:
        kids = validate_jwks(load_regular_json(args.jwks, "JWKS"))
        badges = validate_badges(load_regular_json(args.badges, "Badges"), kids)
        roles = validate_permissions(load_regular_json(args.permissions, "Permissions"))
        allowed_licenses = validate_licenses(load_regular_json(args.licenses, "Licenses"))

        if args.check_badge:
            badge = badges.get(args.check_badge)
            if not badge:
                raise PermissionError(f"Unknown badge_id: {args.check_badge}")
            evaluate_request(badge, roles, allowed_licenses, args.check_action, args.check_license)

        print(
            json.dumps(
                {
                    "status": "VERIFIED",
                    "keys": sorted(kids),
                    "badges": sorted(badges.keys()),
                    "roles": sorted(roles.keys()),
                    "allowed_licenses": sorted(allowed_licenses),
                },
                sort_keys=True,
            )
        )
        return 0
    except Exception as exc:
        print(f"GOVERNANCE_FAILED: {exc}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
{
  "schema_version": "1.0",
  "issuer": "governance.adpbetty.io",
  "keys": [
    {
      "kty": "OKP",
      "crv": "Ed25519",
      "kid": "master-root-2026-01",
      "use": "sig",
      "alg": "EdDSA",
      "key_ops": ["verify"],
      "x": "11qYAYKxCrfVS_7TyWQHOg7hcvPapiMlrwIaaPcHURo"
    },
    {
      "kty": "OKP",
      "crv": "Ed25519",
      "kid": "diode-batch-2026-01",
      "use": "sig",
      "alg": "EdDSA",
      "key_ops": ["verify"],
      "x": "O2onvM62pC1io6jQKm8Nc2UyFXcd4kOmOsBIoYtZ2ik"
    }
  ]
}
#!/usr/bin/env python3
"""Audit LEDGER.jsonl hash chains, sealed batch SHA-256 digests, and manifest checksums."""

from __future__ import annotations

import argparse
import hashlib
import json
import re
import sys
from pathlib import Path

GENESIS_HASH = "0" * 64
SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
MANIFEST_LINE_RE = re.compile(r"^([0-9a-f]{64})\s+\*?([^\s/][^\0\n]*)$")


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def assert_regular_non_symlink(path: Path, label: str) -> None:
    if path.is_symlink():
        raise ValueError(f"Symlink forbidden on {label}: {path}")
    if not path.exists() or not path.is_file():
        raise ValueError(f"Missing or non-regular {label}: {path}")


def parse_manifest(manifest_path: Path, base_dir: Path, base_resolved: Path) -> dict[str, str]:
    assert_regular_non_symlink(manifest_path, "manifest")
    entries: dict[str, str] = {}

    for line_no, raw in enumerate(manifest_path.read_text(encoding="utf-8").splitlines(), start=1):
        line = raw.strip()
        if not line or line.startswith("#"):
            continue
        match = MANIFEST_LINE_RE.match(line)
        if not match:
            raise ValueError(f"Malformed manifest entry at {manifest_path.name}:{line_no}")

        expected_hash, rel_name = match.group(1), match.group(2)
        if ".." in Path(rel_name).parts:
            raise ValueError(f"Path traversal forbidden in manifest at {manifest_path.name}:{line_no}")

        raw_target = base_dir / rel_name
        if raw_target.is_symlink():
            raise ValueError(f"Symlink target forbidden in manifest: {rel_name}")

        resolved_target = raw_target.resolve()
        if not resolved_target.is_relative_to(base_resolved) or not resolved_target.is_file():
            raise ValueError(f"Unverified or missing manifest target: {rel_name}")

        actual_hash = sha256_file(resolved_target)
        if actual_hash != expected_hash:
            raise ValueError(
                f"Checksum mismatch for {rel_name}: expected {expected_hash}, got {actual_hash}"
            )

        entries[rel_name] = expected_hash

    if not entries:
        raise ValueError(f"Manifest is empty: {manifest_path.name}")

    return entries


def verify_ledger_and_batches(
    ledger_path: Path,
    archive_dir: Path,
    archive_resolved: Path,
    manifest_hashes: dict[str, str] | None = None,
) -> tuple[str, int, set[str]]:
    assert_regular_non_symlink(ledger_path, "ledger")

    prev_chain_hash = GENESIS_HASH
    verified_entries = 0
    seen_batch_files: set[str] = set()
    seen_record_hashes: set[str] = set()

    for line_no, raw in enumerate(ledger_path.read_text(encoding="utf-8").splitlines(), start=1):
        if not raw.strip():
            continue

        entry = json.loads(raw)
        if not isinstance(entry, dict):
            raise ValueError(f"Ledger line {line_no} is not a JSON object")

        required_keys = {
            "prev_chain_hash",
            "chain_hash",
            "batch_file",
            "output_sha256",
            "record_count",
        }
        missing = required_keys - set(entry.keys())
        if missing:
            raise ValueError(f"Ledger line {line_no} missing keys: {sorted(missing)}")

        entry_prev = entry["prev_chain_hash"]
        entry_chain = entry["chain_hash"]
        batch_file = entry["batch_file"]
        output_sha = entry["output_sha256"]
        record_count = entry["record_count"]

        if entry_prev != prev_chain_hash:
            raise ValueError(
                f"Chain break at ledger line {line_no}: expected prev_chain_hash={prev_chain_hash}, got {entry_prev}"
            )

        if not isinstance(record_count, int) or record_count < 0:
            raise ValueError(f"Invalid record_count at ledger line {line_no}")

        if not isinstance(output_sha, str) or not SHA256_RE.match(output_sha):
            raise ValueError(f"Invalid output_sha256 at ledger line {line_no}")

        expected_chain = sha256_bytes(
            f"{prev_chain_hash}:{batch_file}:{output_sha}:{record_count}".encode("utf-8")
        )
        if entry_chain != expected_chain:
            raise ValueError(
                f"Chain hash mismatch at ledger line {line_no}: expected {expected_chain}, got {entry_chain}"
            )

        if (
            not isinstance(batch_file, str)
            or not batch_file
            or "/" in batch_file
            or ".." in Path(batch_file).parts
        ):
            raise ValueError(f"Invalid batch_file path at ledger line {line_no}: {batch_file}")

        if batch_file in seen_batch_files:
            raise ValueError(f"Duplicate batch_file in ledger at line {line_no}: {batch_file}")
        seen_batch_files.add(batch_file)

        raw_batch = archive_dir / batch_file
        assert_regular_non_symlink(raw_batch, f"batch {batch_file}")
        resolved_batch = raw_batch.resolve()
        if not resolved_batch.is_relative_to(archive_resolved):
            raise ValueError(f"Batch escapes archive directory: {batch_file}")

        actual_batch_sha = sha256_file(resolved_batch)
        if actual_batch_sha != output_sha:
            raise ValueError(
                f"Batch SHA-256 mismatch for {batch_file}: ledger says {output_sha}, file is {actual_batch_sha}"
            )

        if manifest_hashes is not None and batch_file in manifest_hashes:
            if manifest_hashes[batch_file] != actual_batch_sha:
                raise ValueError(f"Manifest digest mismatch for {batch_file}")

        record_hashes = entry.get("record_hashes")
        if record_hashes is not None:
            if not isinstance(record_hashes, list) or len(record_hashes) != record_count:
                raise ValueError(f"record_hashes length mismatch at ledger line {line_no}")
            for rhash in record_hashes:
                if not isinstance(rhash, str) or not SHA256_RE.match(rhash):
                    raise ValueError(f"Invalid record hash at ledger line {line_no}")
                if rhash in seen_record_hashes:
                    raise ValueError(f"Duplicate record hash in ledger at line {line_no}: {rhash}")
                seen_record_hashes.add(rhash)

        prev_chain_hash = expected_chain
        verified_entries += 1

    return prev_chain_hash, verified_entries, seen_batch_files


def audit_archive(
    archive_dir: Path,
    ledger_name: str = "LEDGER.jsonl",
    manifest_name: str | None = None,
    snapshot_manifest_name: str | None = None,
) -> dict[str, object]:
    if archive_dir.is_symlink() or not archive_dir.is_dir():
        raise ValueError(f"Archive directory is missing or is a symlink: {archive_dir}")

    archive_resolved = archive_dir.resolve(strict=True)
    manifest_hashes: dict[str, str] | None = None

    if manifest_name:
        manifest_hashes = parse_manifest(archive_dir / manifest_name, archive_dir, archive_resolved)

    if snapshot_manifest_name:
        parse_manifest(archive_dir / snapshot_manifest_name, archive_dir, archive_resolved)

    ledger_path = archive_dir / ledger_name
    tip_hash, entry_count, batch_files = verify_ledger_and_batches(
        ledger_path=ledger_path,
        archive_dir=archive_dir,
        archive_resolved=archive_resolved,
        manifest_hashes=manifest_hashes,
    )

    return {
        "status": "VERIFIED",
        "archive_dir": str(archive_resolved),
        "ledger_file": ledger_name,
        "entries_verified": entry_count,
        "batches_verified": len(batch_files),
        "chain_tip_hash": tip_hash,
    }


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(
        description="Audit WORM archive LEDGER.jsonl hash chains, batch digests, and manifests."
    )
    parser.add_argument("archive_dir", type=Path, help="Path to sealed archive or restored snapshot directory")
    parser.add_argument("--ledger", default="LEDGER.jsonl", help="Ledger JSONL filename inside archive_dir")
    parser.add_argument("--manifest", default=None, help="Optional manifest filename (e.g., MANIFEST.sha256)")
    parser.add_argument(
        "--snapshot-manifest",
        default=None,
        help="Optional snapshot checksum manifest filename (e.g., ARCHIVE_SNAPSHOT.sha256)",
    )

    args = parser.parse_args(argv)
    try:
        summary = audit_archive(
            archive_dir=args.archive_dir,
            ledger_name=args.ledger,
            manifest_name=args.manifest,
            snapshot_manifest_name=args.snapshot_manifest,
        )
        print(json.dumps(summary, sort_keys=True))
        return 0
    except Exception as exc:
        print(f"AUDIT_FAILED: {exc}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
{
  "schema_version": "1.0",
  "badges": [
    {
      "badge_id": "badge-root-steward-01",
      "subject": "Robert Edward Evans",
      "role": "root_steward",
      "status": "ACTIVE",
      "bound_kid": "master-root-2026-01",
      "mfa_required": "FIDO2_HARDWARE",
      "dual_custody_required": true,
      "allowed_tenants": ["*"],
      "issued_utc": "2026-01-01T00:00:00Z",
      "expires_utc": "2027-01-01T00:00:00Z"
    },
    {
      "badge_id": "badge-diode-node-1",
      "subject": "node-1",
      "role": "diode_emitter",
      "status": "ACTIVE",
      "bound_kid": "diode-batch-2026-01",
      "mfa_required": "HARDWARE_TPM_ATTESTED",
      "dual_custody_required": false,
      "allowed_tenants": ["tenant-core"],
      "issued_utc": "2026-01-01T00:00:00Z",
      "expires_utc": "2027-01-01T00:00:00Z"
    },
    {
      "badge_id": "badge-ai-assistant-readonly",
      "subject": "ai-agent-sandbox",
      "role": "readonly_analyst",
      "status": "ACTIVE",
      "bound_kid": null,
      "mfa_required": "NONE",
      "dual_custody_required": false,
      "allowed_tenants": ["tenant-core"],
      "issued_utc": "2026-01-01T00:00:00Z",
      "expires_utc": "2027-01-01T00:00:00Z"
    }
  ]
}
{
  "schema_version": "1.0",
  "default_effect": "DENY",
  "roles": {
    "root_steward": {
      "allow_actions": [
        "keys:rotate",
        "badges:issue",
        "badges:revoke",
        "quiesce:toggle",
        "archive:migrate",
        "archive:verify"
      ],
      "deny_actions": [
        "ledger:delete",
        "ledger:overwrite",
        "worm:truncate"
      ],
      "require_dual_custody": true,
      "network_mode": "offline_airgapped"
    },
    "diode_emitter": {
      "allow_actions": [
        "diode:emit_batch",
        "manifest:sign"
      ],
      "deny_actions": [
        "diode:egress_socket",
        "ledger:write",
        "ledger:delete",
        "keys:rotate"
      ],
      "require_dual_custody": false,
      "network_mode": "one_way_in_no_way_out"
    },
    "readonly_analyst": {
      "allow_actions": [
        "archive:verify",
        "schema:validate"
      ],
      "deny_actions": [
        "diode:emit_batch",
        "ledger:write",
        "ledger:delete",
        "worm:write",
        "worm:delete",
        "keys:rotate",
        "badges:issue",
        "network:egress"
      ],
      "require_dual_custody": false,
      "network_mode": "none"
    }
  }
}
#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""

from __future__ import annotations

import argparse
import os
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(
            d for d in dirs if d not in exclude_dirs and not (Path(current_root) / d).is_symlink()
        )
        yield current_root, dirs, files


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_symlink():
        return []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, _dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
            continue

        fpath.write_text(new_content, encoding="utf-8")
        print(f"[UPDATED] Prepended header: {fpath}")

    return updated_count, skipped_count


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(
        description="Check or prepend SPDX license and copyright headers to source files."
    )
    parser.add_argument("path", type=Path, help="Target file or directory")
    parser.add_argument(
        "--license",
        choices=["MIT", "Apache-2.0", "Proprietary"],
        default="Proprietary",
        help="License template to enforce",
    )
    parser.add_argument("--year", type=int, default=2026, help="Copyright year")
    parser.add_argument(
        "--holder",
        default="Robert Edward Evans / WK Precision Enterprise LLC",
        help="Copyright holder name",
    )
    parser.add_argument(
        "--exclude-dir",
        action="append",
        default=[],
        help="Additional directory name to exclude (repeatable)",
    )
    parser.add_argument(
        "--dry-run",
        action="store_true",
        help="Preview files that would be updated without writing changes",
    )
    parser.add_argument(
        "--check",
        action="store_true",
        help="Fail with non-zero exit code if any target file lacks a license header",
    )

    args = parser.parse_args(argv)
    exclude_dirs = set(DEFAULT_EXCLUDE_DIRS) | set(args.exclude_dir)

    if not args.path.exists():
        print(f"ERROR: Target path does not exist: {args.path}", file=sys.stderr)
        return 2

    updated, skipped = process_directory(
        root=args.path,
        license_type=args.license,
        year=args.year,
        holder=args.holder,
        exclude_dirs=exclude_dirs,
        dry_run=args.dry_run,
        check_only=args.check,
    )

    if args.check and updated > 0:
        print(f"FAIL: {updated} file(s) missing license headers ({skipped} already licensed).", file=sys.stderr)
        return 1

    print(
        f"DONE: {updated} file(s) {'needing header' if (args.dry_run or args.check) else 'updated'}, {skipped} skipped."
    )
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
# 1. Stage valid sample input with lineage fields and generate inbox MANIFEST.sha256
mkdir -p inbox out pipeline
cp ingest_dedup.py pipeline/ingest_dedup.py
GENESIS="0000000000000000000000000000000000000000000000000000000000000000"
printf '{"source":"node-1","event":"sync","ts":1734139200,"batch_id":"batch-001","parent_sha256":"%s"}\n' "$GENESIS" > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown -R 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Audit sealed outputs and ledger chain, then verify tamper failure
python3 verify_worm_archive.py out --ledger LEDGER.jsonl
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201,"batch_id":"batch-001","parent_sha256":"%s"}\n' "$GENESIS" >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
000000000000services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
0.services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans / WK Precision Enterprise LLC
# SPDX-License-Identifier: LicenseRef-Proprietary-Commercial
"""One-way-in, no-way-out deterministic ingestion engine bound by the Decalogue policy."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import re
import socket
import sys
from datetime import datetime, timezone
from pathlib import Path

SHA256_LINE_RE = re.compile(r"^([0-9a-f]{64})\s+\*?([^\s/][^\0\n]*)$")
HEX64_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_SOURCES = {"node-1", "node-2", "canonical-diode"}
GENESIS_HASH = "0" * 64


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def assert_no_way_out_egress() -> None:
    """Verify outbound network egress is blocked at runtime."""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        sock.settimeout(0.2)
        sock.connect(("192.0.2.1", 9))
        sock.close()
        raise RuntimeError("VIOLATION [VII]: Outbound network route exists; no-way-out invariant broken.")
    except OSError:
        pass


def load_ledger_state(ledger_path: Path) -> tuple[str, set[str]]:
    """Load append-only hash-chained ledger and known record hashes."""
    prev_chain_hash = GENESIS_HASH
    seen_record_hashes: set[str] = set()
    if not ledger_path.exists():
        return prev_chain_hash, seen_record_hashes

    if ledger_path.is_symlink() or not ledger_path.is_file():
        raise RuntimeError("VIOLATION [II]: Ledger path is not a regular non-symlink file.")

    for line_no, raw in enumerate(ledger_path.read_text(encoding="utf-8").splitlines(), start=1):
        if not raw.strip():
            continue
        entry = json.loads(raw)
        if not isinstance(entry, dict):
            raise RuntimeError(f"VIOLATION [IX]: Malformed ledger entry at line {line_no}.")
        if entry.get("prev_chain_hash") != prev_chain_hash:
            raise RuntimeError(f"VIOLATION [IX]: Ledger chain broken at line {line_no}.")
        expected_chain = sha256_bytes(
            f"{prev_chain_hash}:{entry['batch_file']}:{entry['output_sha256']}:{entry['record_count']}".encode(
                "utf-8"
            )
        )
        if entry.get("chain_hash") != expected_chain:
            raise RuntimeError(f"VIOLATION [IX]: Ledger tamper detected at line {line_no}.")
        prev_chain_hash = expected_chain
        for rhash in entry.get("record_hashes", []):
            seen_record_hashes.add(rhash)

    return prev_chain_hash, seen_record_hashes


def write_exclusive_file(target_path: Path, data: bytes, mode: int = 0o440) -> None:
    fd = os.open(target_path, os.O_WRONLY | os.O_CREAT | os.O_EXCL, mode)
    try:
        os.write(fd, data)
        os.fsync(fd)
    finally:
        os.close(fd)


def ingest_batches(input_dir: Path, out_dir: Path) -> int:
    assert_no_way_out_egress()

    if input_dir.is_symlink() or out_dir.is_symlink():
        print("VIOLATION [II]: input_dir and out_dir must not be symlinks.", file=sys.stderr)
        return 1

    quiesce_lock = input_dir / ".SABBATH_QUIESCE"
    if quiesce_lock.is_symlink() or quiesce_lock.exists():
        print("HALTED [IV]: .SABBATH_QUIESCE active; ingestion paused for audit window.", file=sys.stderr)
        return 1

    manifest = input_dir / "MANIFEST.sha256"
    if manifest.is_symlink() or not manifest.is_file():
        print("VIOLATION [I]: Missing or invalid MANIFEST.sha256.", file=sys.stderr)
        return 1

    input_resolved = input_dir.resolve(strict=True)
    out_resolved = out_dir.resolve(strict=True)

    if (
        input_resolved == out_resolved
        or input_resolved.is_relative_to(out_resolved)
        or out_resolved.is_relative_to(input_resolved)
    ):
        print("VIOLATION [VII]: input_dir and out_dir must be strictly isolated.", file=sys.stderr)
        return 1

    ledger_path = out_dir / "LEDGER.jsonl"
    ledger_sha_path = out_dir / "LEDGER.sha256"
    prev_chain_hash, seen_record_hashes = load_ledger_state(ledger_path)

    manifest_lines = [
        ln.strip()
        for ln in manifest.read_text(encoding="utf-8").splitlines()
        if ln.strip() and not ln.strip().startswith("#")
    ]
    if not manifest_lines:
        print("VIOLATION [I]: Empty MANIFEST.sha256.", file=sys.stderr)
        return 1

    expected_tenant: str | None = None

    for ln in manifest_lines:
        match = SHA256_LINE_RE.match(ln)
        if not match:
            print(f"VIOLATION [IX]: Malformed manifest entry: {ln}", file=sys.stderr)
            return 1

        expected_sha, rel_name = match.group(1), match.group(2)
        if ".." in Path(rel_name).parts:
            print(f"VIOLATION [II]: Path traversal blocked: {rel_name}", file=sys.stderr)
            return 1

        raw_src = input_dir / rel_name
        if raw_src.is_symlink():
            print(f"VIOLATION [II]: Symlink source blocked: {rel_name}", file=sys.stderr)
            return 1

        src_file = raw_src.resolve()
        if not src_file.is_relative_to(input_resolved) or not src_file.is_file():
            print(f"VIOLATION [II]: Unverified source file: {rel_name}", file=sys.stderr)
            return 1

        actual_sha = sha256_file(src_file)
        if actual_sha != expected_sha:
            print(f"VIOLATION [IX]: SHA-256 mismatch on {rel_name}", file=sys.stderr)
            return 1

        sealed_out_file = out_dir / f"{src_file.stem}.sealed.jsonl"
        if sealed_out_file.is_symlink() or sealed_out_file.exists():
            print(
                f"VIOLATION [VI]: Output already exists (WORM forbids overwrite): {sealed_out_file.name}",
                file=sys.stderr,
            )
            return 1

        accepted_lines: list[str] = []
        batch_record_hashes: list[str] = []

        for line_idx, raw_line in enumerate(src_file.read_text(encoding="utf-8").splitlines(), start=1):
            if not raw_line.strip():
                continue
            record = json.loads(raw_line)
            if not isinstance(record, dict):
                print(f"VIOLATION [IX]: Non-object JSON record at {rel_name}:{line_idx}", file=sys.stderr)
                return 1

            source = record.get("source")
            ts = record.get("ts")
            batch_id = record.get("batch_id")
            parent_sha = record.get("parent_sha256")
            tenant_id = record.get("tenant_id")

            if (
                source not in ALLOWED_SOURCES
                or not isinstance(ts, int)
                or not isinstance(batch_id, str)
                or not batch_id.strip()
                or not isinstance(parent_sha, str)
                or not HEX64_RE.match(parent_sha)
            ):
                print(
                    f"VIOLATION [III/V]: Invalid source or missing lineage fields at {rel_name}:{line_idx}",
                    file=sys.stderr,
                )
                return 1

            if tenant_id is not None:
                if not isinstance(tenant_id, str) or not tenant_id.strip():
                    print(f"VIOLATION [X]: Invalid tenant_id at {rel_name}:{line_idx}", file=sys.stderr)
                    return 1
                if expected_tenant is None:
                    expected_tenant = tenant_id
                elif tenant_id != expected_tenant:
                    print(f"VIOLATION [X]: Cross-tenant records mixed at {rel_name}:{line_idx}", file=sys.stderr)
                    return 1

            canonical_payload = json.dumps(record, sort_keys=True, separators=(",", ":")).encode("utf-8")
            rec_hash = sha256_bytes(canonical_payload)
            if rec_hash in seen_record_hashes:
                continue

            seen_record_hashes.add(rec_hash)
            batch_record_hashes.append(rec_hash)

            enriched = {
                "record_sha256": rec_hash,
                "parent_batch": rel_name,
                "parent_sha256": actual_sha,
                "record_parent_sha256": parent_sha,
                "batch_id": batch_id,
                "ingested_utc": datetime.now(timezone.utc).isoformat(),
                "payload": record,
            }
            accepted_lines.append(json.dumps(enriched, sort_keys=True, separators=(",", ":")))

        out_bytes = ("\n".join(accepted_lines) + ("\n" if accepted_lines else "")).encode("utf-8")
        write_exclusive_file(sealed_out_file, out_bytes, mode=0o440)

        out_sha = sha256_bytes(out_bytes)
        chain_hash = sha256_bytes(
            f"{prev_chain_hash}:{sealed_out_file.name}:{out_sha}:{len(accepted_lines)}".encode("utf-8")
        )
        ledger_entry = {
            "prev_chain_hash": prev_chain_hash,
            "chain_hash": chain_hash,
            "batch_file": sealed_out_file.name,
            "input_file": rel_name,
            "input_sha256": actual_sha,
            "output_sha256": out_sha,
            "record_count": len(accepted_lines),
            "record_hashes": batch_record_hashes,
        }

        if ledger_path.is_symlink():
            print("VIOLATION [II]: LEDGER.jsonl cannot be a symlink.", file=sys.stderr)
            return 1

        with ledger_path.open("a", encoding="utf-8") as lf:
            lf.write(json.dumps(ledger_entry, sort_keys=True, separators=(",", ":")) + "\n")
            lf.flush()
            os.fsync(lf.fileno())

        ledger_digest = sha256_file(ledger_path)
        write_exclusive_file(
            ledger_sha_path.with_name(f"LEDGER.{chain_hash[:12]}.sha256"),
            f"{ledger_digest}  LEDGER.jsonl\n".encode("utf-8"),
            mode=0o440,
        )

        prev_chain_hash = chain_hash

    return 0


def main() -> int:
    parser = argparse.ArgumentParser(description="Deterministic one-way diode ingestion engine.")
    parser.add_argument("--input-dir", type=Path, required=True, help="Ingress directory")
    parser.add_argument("--out-dir", type=Path, required=True, help="Sealed output directory")
    args = parser.parse_args()
    try:
        return ingest_batches(args.input_dir, args.out_dir)
    except Exception as exc:
        print(f"FAIL_CLOSED: {exc}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
# Audit an active output directory or restored snapshot against LEDGER.jsonl
python3 verify_worm_archive.py ./out --ledger LEDGER.jsonl

# Audit a restored WORM snapshot with a snapshot manifest
python3 verify_worm_archive.py /mnt/worm-restore-test/snap-2026-12-16 \
  --ledger LEDGER.jsonl \
  --snapshot-manifest ARCHIVE_SNAPSHOT.sha256
0.#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans / WK Precision Enterprise LLC
# SPDX-License-Identifier: LicenseRef-Proprietary-Commercial
"""One-way-in, no-way-out deterministic ingestion engine bound by the Decalogue policy."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import re
import socket
import sys
from datetime import datetime, timezone
from pathlib import Path

SHA256_LINE_RE = re.compile(r"^([0-9a-f]{64})\s+\*?([^\s/][^\0\n]*)$")
HEX64_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_SOURCES = {"node-1", "node-2", "canonical-diode"}
GENESIS_HASH = "0" * 64


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def assert_no_way_out_egress() -> None:
    """Verify outbound network egress is blocked at runtime."""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        sock.settimeout(0.2)
        sock.connect(("192.0.2.1", 9))
        sock.close()
        raise RuntimeError("VIOLATION [VII]: Outbound network route exists; no-way-out invariant broken.")
    except OSError:
        pass


def load_ledger_state(ledger_path: Path) -> tuple[str, set[str]]:
    """Load append-only hash-chained ledger and known record hashes."""
    prev_chain_hash = GENESIS_HASH
    seen_record_hashes: set[str] = set()
    if not ledger_path.exists():
        return prev_chain_hash, seen_record_hashes

    if ledger_path.is_symlink() or not ledger_path.is_file():
        raise RuntimeError("VIOLATION [II]: Ledger path is not a regular non-symlink file.")

    for line_no, raw in enumerate(ledger_path.read_text(encoding="utf-8").splitlines(), start=1):
        if not raw.strip():
            continue
        entry = json.loads(raw)
        if not isinstance(entry, dict):
            raise RuntimeError(f"VIOLATION [IX]: Malformed ledger entry at line {line_no}.")
        if entry.get("prev_chain_hash") != prev_chain_hash:
            raise RuntimeError(f"VIOLATION [IX]: Ledger chain broken at line {line_no}.")
        expected_chain = sha256_bytes(
            f"{prev_chain_hash}:{entry['batch_file']}:{entry['output_sha256']}:{entry['record_count']}".encode(
                "utf-8"
            )
        )
        if entry.get("chain_hash") != expected_chain:
            raise RuntimeError(f"VIOLATION [IX]: Ledger tamper detected at line {line_no}.")
        prev_chain_hash = expected_chain
        for rhash in entry.get("record_hashes", []):
            seen_record_hashes.add(rhash)

    return prev_chain_hash, seen_record_hashes


def write_exclusive_file(target_path: Path, data: bytes, mode: int = 0o440) -> None:
    fd = os.open(target_path, os.O_WRONLY | os.O_CREAT | os.O_EXCL, mode)
    try:
        os.write(fd, data)
        os.fsync(fd)
    finally:
        os.close(fd)


def ingest_batches(input_dir: Path, out_dir: Path) -> int:
    assert_no_way_out_egress()

    if input_dir.is_symlink() or out_dir.is_symlink():
        print("VIOLATION [II]: input_dir and out_dir must not be symlinks.", file=sys.stderr)
        return 1

    quiesce_lock = input_dir / ".SABBATH_QUIESCE"
    if quiesce_lock.is_symlink() or quiesce_lock.exists():
        print("HALTED [IV]: .SABBATH_QUIESCE active; ingestion paused for audit window.", file=sys.stderr)
        return 1

    manifest = input_dir / "MANIFEST.sha256"
    if manifest.is_symlink() or not manifest.is_file():
        print("VIOLATION [I]: Missing or invalid MANIFEST.sha256.", file=sys.stderr)
        return 1

    input_resolved = input_dir.resolve(strict=True)
    out_resolved = out_dir.resolve(strict=True)

    if (
        input_resolved == out_resolved
        or input_resolved.is_relative_to(out_resolved)
        or out_resolved.is_relative_to(input_resolved)
    ):
        print("VIOLATION [VII]: input_dir and out_dir must be strictly isolated.", file=sys.stderr)
        return 1

    ledger_path = out_dir / "LEDGER.jsonl"
    ledger_sha_path = out_dir / "LEDGER.sha256"
    prev_chain_hash, seen_record_hashes = load_ledger_state(ledger_path)

    manifest_lines = [
        ln.strip()
        for ln in manifest.read_text(encoding="utf-8").splitlines()
        if ln.strip() and not ln.strip().startswith("#")
    ]
    if not manifest_lines:
        print("VIOLATION [I]: Empty MANIFEST.sha256.", file=sys.stderr)
        return 1

    expected_tenant: str | None = None

    for ln in manifest_lines:
        match = SHA256_LINE_RE.match(ln)
        if not match:
            print(f"VIOLATION [IX]: Malformed manifest entry: {ln}", file=sys.stderr)
            return 1

        expected_sha, rel_name = match.group(1), match.group(2)
        if ".." in Path(rel_name).parts:
            print(f"VIOLATION [II]: Path traversal blocked: {rel_name}", file=sys.stderr)
            return 1

        raw_src = input_dir / rel_name
        if raw_src.is_symlink():
            print(f"VIOLATION [II]: Symlink source blocked: {rel_name}", file=sys.stderr)
            return 1

        src_file = raw_src.resolve()
        if not src_file.is_relative_to(input_resolved) or not src_file.is_file():
            print(f"VIOLATION [II]: Unverified source file: {rel_name}", file=sys.stderr)
            return 1

        actual_sha = sha256_file(src_file)
        if actual_sha != expected_sha:
            print(f"VIOLATION [IX]: SHA-256 mismatch on {rel_name}", file=sys.stderr)
            return 1

        sealed_out_file = out_dir / f"{src_file.stem}.sealed.jsonl"
        if sealed_out_file.is_symlink() or sealed_out_file.exists():
            print(
                f"VIOLATION [VI]: Output already exists (WORM forbids overwrite): {sealed_out_file.name}",
                file=sys.stderr,
            )
            return 1

        accepted_lines: list[str] = []
        batch_record_hashes: list[str] = []

        for line_idx, raw_line in enumerate(src_file.read_text(encoding="utf-8").splitlines(), start=1):
            if not raw_line.strip():
                continue
            record = json.loads(raw_line)
            if not isinstance(record, dict):
                print(f"VIOLATION [IX]: Non-object JSON record at {rel_name}:{line_idx}", file=sys.stderr)
                return 1

            source = record.get("source")
            ts = record.get("ts")
            batch_id = record.get("batch_id")
            parent_sha = record.get("parent_sha256")
            tenant_id = record.get("tenant_id")

            if (
                source not in ALLOWED_SOURCES
                or not isinstance(ts, int)
                or not isinstance(batch_id, str)
                or not batch_id.strip()
                or not isinstance(parent_sha, str)
                or not HEX64_RE.match(parent_sha)
            ):
                print(
                    f"VIOLATION [III/V]: Invalid source or missing lineage fields at {rel_name}:{line_idx}",
                    file=sys.stderr,
                )
                return 1

            if tenant_id is not None:
                if not isinstance(tenant_id, str) or not tenant_id.strip():
                    print(f"VIOLATION [X]: Invalid tenant_id at {rel_name}:{line_idx}", file=sys.stderr)
                    return 1
                if expected_tenant is None:
                    expected_tenant = tenant_id
                elif tenant_id != expected_tenant:
                    print(f"VIOLATION [X]: Cross-tenant records mixed at {rel_name}:{line_idx}", file=sys.stderr)
                    return 1

            canonical_payload = json.dumps(record, sort_keys=True, separators=(",", ":")).encode("utf-8")
            rec_hash = sha256_bytes(canonical_payload)
            if rec_hash in seen_record_hashes:
                continue

            seen_record_hashes.add(rec_hash)
            batch_record_hashes.append(rec_hash)

            enriched = {
                "record_sha256": rec_hash,
                "parent_batch": rel_name,
                "parent_sha256": actual_sha,
                "record_parent_sha256": parent_sha,
                "batch_id": batch_id,
                "ingested_utc": datetime.now(timezone.utc).isoformat(),
                "payload": record,
            }
            accepted_lines.append(json.dumps(enriched, sort_keys=True, separators=(",", ":")))

        out_bytes = ("\n".join(accepted_lines) + ("\n" if accepted_lines else "")).encode("utf-8")
        write_exclusive_file(sealed_out_file, out_bytes, mode=0o440)

        out_sha = sha256_bytes(out_bytes)
        chain_hash = sha256_bytes(
            f"{prev_chain_hash}:{sealed_out_file.name}:{out_sha}:{len(accepted_lines)}".encode("utf-8")
        )
        ledger_entry = {
            "prev_chain_hash": prev_chain_hash,
            "chain_hash": chain_hash,
            "batch_file": sealed_out_file.name,
            "input_file": rel_name,
            "input_sha256": actual_sha,
            "output_sha256": out_sha,
            "record_count": len(accepted_lines),
            "record_hashes": batch_record_hashes,
        }

        if ledger_path.is_symlink():
            print("VIOLATION [II]: LEDGER.jsonl cannot be a symlink.", file=sys.stderr)
            return 1

        with ledger_path.open("a", encoding="utf-8") as lf:
            lf.write(json.dumps(ledger_entry, sort_keys=True, separators=(",", ":")) + "\n")
            lf.flush()
            os.fsync(lf.fileno())

        ledger_digest = sha256_file(ledger_path)
        write_exclusive_file(
            ledger_sha_path.with_name(f"LEDGER.{chain_hash[:12]}.sha256"),
            f"{ledger_digest}  LEDGER.jsonl\n".encode("utf-8"),
            mode=0o440,
        )

        prev_chain_hash = chain_hash

    return 0


def main() -> int:
    parser = argparse.ArgumentParser(description="Deterministic one-way diode ingestion engine.")
    parser.add_argument("--input-dir", type=Path, required=True, help="Ingress directory")
    parser.add_argument("--out-dir", type=Path, required=True, help="Sealed output directory")
    args = parser.parse_args()
    try:
        return ingest_batches(args.input_dir, args.out_dir)
    except Exception as exc:
        print(f"FAIL_CLOSED: {exc}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
0.#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans / WK Precision Enterprise LLC
# SPDX-License-Identifier: LicenseRef-Proprietary-Commercial
"""One-way-in, no-way-out deterministic ingestion engine bound by the Decalogue policy."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import re
import socket
import sys
from datetime import datetime, timezone
from pathlib import Path

SHA256_LINE_RE = re.compile(r"^([0-9a-f]{64})\s+\*?([^\s/][^\0\n]*)$")
HEX64_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_SOURCES = {"node-1", "node-2", "canonical-diode"}
GENESIS_HASH = "0" * 64


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def assert_no_way_out_egress() -> None:
    """Verify outbound network egress is blocked at runtime."""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        sock.settimeout(0.2)
        sock.connect(("192.0.2.1", 9))
        sock.close()
        raise RuntimeError("VIOLATION [VII]: Outbound network route exists; no-way-out invariant broken.")
    except OSError:
        pass


def load_ledger_state(ledger_path: Path) -> tuple[str, set[str]]:
    """Load append-only hash-chained ledger and known record hashes."""
    prev_chain_hash = GENESIS_HASH
    seen_record_hashes: set[str] = set()
    if not ledger_path.exists():
        return prev_chain_hash, seen_record_hashes

    if ledger_path.is_symlink() or not ledger_path.is_file():
        raise RuntimeError("VIOLATION [II]: Ledger path is not a regular non-symlink file.")

    for line_no, raw in enumerate(ledger_path.read_text(encoding="utf-8").splitlines(), start=1):
        if not raw.strip():
            continue
        entry = json.loads(raw)
        if not isinstance(entry, dict):
            raise RuntimeError(f"VIOLATION [IX]: Malformed ledger entry at line {line_no}.")
        if entry.get("prev_chain_hash") != prev_chain_hash:
            raise RuntimeError(f"VIOLATION [IX]: Ledger chain broken at line {line_no}.")
        expected_chain = sha256_bytes(
            f"{prev_chain_hash}:{entry['batch_file']}:{entry['output_sha256']}:{entry['record_count']}".encode(
                "utf-8"
            )
        )
        if entry.get("chain_hash") != expected_chain:
            raise RuntimeError(f"VIOLATION [IX]: Ledger tamper detected at line {line_no}.")
        prev_chain_hash = expected_chain
        for rhash in entry.get("record_hashes", []):
            seen_record_hashes.add(rhash)

    return prev_chain_hash, seen_record_hashes


def write_exclusive_file(target_path: Path, data: bytes, mode: int = 0o440) -> None:
    fd = os.open(target_path, os.O_WRONLY | os.O_CREAT | os.O_EXCL, mode)
    try:
        os.write(fd, data)
        os.fsync(fd)
    finally:
        os.close(fd)


def ingest_batches(input_dir: Path, out_dir: Path) -> int:
    assert_no_way_out_egress()

    if input_dir.is_symlink() or out_dir.is_symlink():
        print("VIOLATION [II]: input_dir and out_dir must not be symlinks.", file=sys.stderr)
        return 1

    quiesce_lock = input_dir / ".SABBATH_QUIESCE"
    if quiesce_lock.is_symlink() or quiesce_lock.exists():
        print("HALTED [IV]: .SABBATH_QUIESCE active; ingestion paused for audit window.", file=sys.stderr)
        return 1

    manifest = input_dir / "MANIFEST.sha256"
    if manifest.is_symlink() or not manifest.is_file():
        print("VIOLATION [I]: Missing or invalid MANIFEST.sha256.", file=sys.stderr)
        return 1

    input_resolved = input_dir.resolve(strict=True)
    out_resolved = out_dir.resolve(strict=True)

    if (
        input_resolved == out_resolved
        or input_resolved.is_relative_to(out_resolved)
        or out_resolved.is_relative_to(input_resolved)
    ):
        print("VIOLATION [VII]: input_dir and out_dir must be strictly isolated.", file=sys.stderr)
        return 1

    ledger_path = out_dir / "LEDGER.jsonl"
    ledger_sha_path = out_dir / "LEDGER.sha256"
    prev_chain_hash, seen_record_hashes = load_ledger_state(ledger_path)

    manifest_lines = [
        ln.strip()
        for ln in manifest.read_text(encoding="utf-8").splitlines()
        if ln.strip() and not ln.strip().startswith("#")
    ]
    if not manifest_lines:
        print("VIOLATION [I]: Empty MANIFEST.sha256.", file=sys.stderr)
        return 1

    expected_tenant: str | None = None

    for ln in manifest_lines:
        match = SHA256_LINE_RE.match(ln)
        if not match:
            print(f"VIOLATION [IX]: Malformed manifest entry: {ln}", file=sys.stderr)
            return 1

        expected_sha, rel_name = match.group(1), match.group(2)
        if ".." in Path(rel_name).parts:
            print(f"VIOLATION [II]: Path traversal blocked: {rel_name}", file=sys.stderr)
            return 1

        raw_src = input_dir / rel_name
        if raw_src.is_symlink():
            print(f"VIOLATION [II]: Symlink source blocked: {rel_name}", file=sys.stderr)
            return 1

        src_file = raw_src.resolve()
        if not src_file.is_relative_to(input_resolved) or not src_file.is_file():
            print(f"VIOLATION [II]: Unverified source file: {rel_name}", file=sys.stderr)
            return 1

        actual_sha = sha256_file(src_file)
        if actual_sha != expected_sha:
            print(f"VIOLATION [IX]: SHA-256 mismatch on {rel_name}", file=sys.stderr)
            return 1

        sealed_out_file = out_dir / f"{src_file.stem}.sealed.jsonl"
        if sealed_out_file.is_symlink() or sealed_out_file.exists():
            print(
                f"VIOLATION [VI]: Output already exists (WORM forbids overwrite): {sealed_out_file.name}",
                file=sys.stderr,
            )
            return 1

        accepted_lines: list[str] = []
        batch_record_hashes: list[str] = []

        for line_idx, raw_line in enumerate(src_file.read_text(encoding="utf-8").splitlines(), start=1):
            if not raw_line.strip():
                continue
            record = json.loads(raw_line)
            if not isinstance(record, dict):
                print(f"VIOLATION [IX]: Non-object JSON record at {rel_name}:{line_idx}", file=sys.stderr)
                return 1

            source = record.get("source")
            ts = record.get("ts")
            batch_id = record.get("batch_id")
            parent_sha = record.get("parent_sha256")
            tenant_id = record.get("tenant_id")

            if (
                source not in ALLOWED_SOURCES
                or not isinstance(ts, int)
                or not isinstance(batch_id, str)
                or not batch_id.strip()
                or not isinstance(parent_sha, str)
                or not HEX64_RE.match(parent_sha)
            ):
                print(
                    f"VIOLATION [III/V]: Invalid source or missing lineage fields at {rel_name}:{line_idx}",
                    file=sys.stderr,
                )
                return 1

            if tenant_id is not None:
                if not isinstance(tenant_id, str) or not tenant_id.strip():
                    print(f"VIOLATION [X]: Invalid tenant_id at {rel_name}:{line_idx}", file=sys.stderr)
                    return 1
                if expected_tenant is None:
                    expected_tenant = tenant_id
                elif tenant_id != expected_tenant:
                    print(f"VIOLATION [X]: Cross-tenant records mixed at {rel_name}:{line_idx}", file=sys.stderr)
                    return 1

            canonical_payload = json.dumps(record, sort_keys=True, separators=(",", ":")).encode("utf-8")
            rec_hash = sha256_bytes(canonical_payload)
            if rec_hash in seen_record_hashes:
                continue

            seen_record_hashes.add(rec_hash)
            batch_record_hashes.append(rec_hash)

            enriched = {
                "record_sha256": rec_hash,
                "parent_batch": rel_name,
                "parent_sha256": actual_sha,
                "record_parent_sha256": parent_sha,
                "batch_id": batch_id,
                "ingested_utc": datetime.now(timezone.utc).isoformat(),
                "payload": record,
            }
            accepted_lines.append(json.dumps(enriched, sort_keys=True, separators=(",", ":")))

        out_bytes = ("\n".join(accepted_lines) + ("\n" if accepted_lines else "")).encode("utf-8")
        write_exclusive_file(sealed_out_file, out_bytes, mode=0o440)

        out_sha = sha256_bytes(out_bytes)
        chain_hash = sha256_bytes(
            f"{prev_chain_hash}:{sealed_out_file.name}:{out_sha}:{len(accepted_lines)}".encode("utf-8")
        )
        ledger_entry = {
            "prev_chain_hash": prev_chain_hash,
            "chain_hash": chain_hash,
            "batch_file": sealed_out_file.name,
            "input_file": rel_name,
            "input_sha256": actual_sha,
            "output_sha256": out_sha,
            "record_count": len(accepted_lines),
            "record_hashes": batch_record_hashes,
        }

        if ledger_path.is_symlink():
            print("VIOLATION [II]: LEDGER.jsonl cannot be a symlink.", file=sys.stderr)
            return 1

        with ledger_path.open("a", encoding="utf-8") as lf:
            lf.write(json.dumps(ledger_entry, sort_keys=True, separators=(",", ":")) + "\n")
            lf.flush()
            os.fsync(lf.fileno())

        ledger_digest = sha256_file(ledger_path)
        write_exclusive_file(
            ledger_sha_path.with_name(f"LEDGER.{chain_hash[:12]}.sha256"),
            f"{ledger_digest}  LEDGER.jsonl\n".encode("utf-8"),
            mode=0o440,
        )

        prev_chain_hash = chain_hash

    return 0


def main() -> int:
    parser = argparse.ArgumentParser(description="Deterministic one-way diode ingestion engine.")
    parser.add_argument("--input-dir", type=Path, required=True, help="Ingress directory")
    parser.add_argument("--out-dir", type=Path, required=True, help="Sealed output directory")
    args = parser.parse_args()
    try:
        return ingest_batches(args.input_dir, args.out_dir)
    except Exception as exc:
        print(f"FAIL_CLOSED: {exc}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
000000000000# Audit an active output directory or restored snapshot against LEDGER.jsonl
python3 verify_worm_archive.py ./out --ledger LEDGER.jsonl

# Audit a restored WORM snapshot with a snapshot manifest
python3 verify_worm_archive.py /mnt/worm-restore-test/snap-2026-12-16 \
  --ledger LEDGER.jsonl \
  --snapshot-manifest ARCHIVE_SNAPSHOT.sha256
000000000000#!/usr/bin/env python3
"""Audit LEDGER.jsonl hash chains, sealed batch SHA-256 digests, and manifest checksums."""

from __future__ import annotations

import argparse
import hashlib
import json
import re
import sys
from pathlib import Path

GENESIS_HASH = "0" * 64
SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
MANIFEST_LINE_RE = re.compile(r"^([0-9a-f]{64})\s+\*?([^\s/][^\0\n]*)$")


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def assert_regular_non_symlink(path: Path, label: str) -> None:
    if path.is_symlink():
        raise ValueError(f"Symlink forbidden on {label}: {path}")
    if not path.exists() or not path.is_file():
        raise ValueError(f"Missing or non-regular {label}: {path}")


def parse_manifest(manifest_path: Path, base_dir: Path, base_resolved: Path) -> dict[str, str]:
    assert_regular_non_symlink(manifest_path, "manifest")
    entries: dict[str, str] = {}

    for line_no, raw in enumerate(manifest_path.read_text(encoding="utf-8").splitlines(), start=1):
        line = raw.strip()
        if not line or line.startswith("#"):
            continue
        match = MANIFEST_LINE_RE.match(line)
        if not match:
            raise ValueError(f"Malformed manifest entry at {manifest_path.name}:{line_no}")

        expected_hash, rel_name = match.group(1), match.group(2)
        if ".." in Path(rel_name).parts:
            raise ValueError(f"Path traversal forbidden in manifest at {manifest_path.name}:{line_no}")

        raw_target = base_dir / rel_name
        if raw_target.is_symlink():
            raise ValueError(f"Symlink target forbidden in manifest: {rel_name}")

        resolved_target = raw_target.resolve()
        if not resolved_target.is_relative_to(base_resolved) or not resolved_target.is_file():
            raise ValueError(f"Unverified or missing manifest target: {rel_name}")

        actual_hash = sha256_file(resolved_target)
        if actual_hash != expected_hash:
            raise ValueError(
                f"Checksum mismatch for {rel_name}: expected {expected_hash}, got {actual_hash}"
            )

        entries[rel_name] = expected_hash

    if not entries:
        raise ValueError(f"Manifest is empty: {manifest_path.name}")

    return entries


def verify_ledger_and_batches(
    ledger_path: Path,
    archive_dir: Path,
    archive_resolved: Path,
    manifest_hashes: dict[str, str] | None = None,
) -> tuple[str, int, set[str]]:
    assert_regular_non_symlink(ledger_path, "ledger")

    prev_chain_hash = GENESIS_HASH
    verified_entries = 0
    seen_batch_files: set[str] = set()
    seen_record_hashes: set[str] = set()

    for line_no, raw in enumerate(ledger_path.read_text(encoding="utf-8").splitlines(), start=1):
        if not raw.strip():
            continue

        entry = json.loads(raw)
        if not isinstance(entry, dict):
            raise ValueError(f"Ledger line {line_no} is not a JSON object")

        required_keys = {
            "prev_chain_hash",
            "chain_hash",
            "batch_file",
            "output_sha256",
            "record_count",
        }
        missing = required_keys - set(entry.keys())
        if missing:
            raise ValueError(f"Ledger line {line_no} missing keys: {sorted(missing)}")

        entry_prev = entry["prev_chain_hash"]
        entry_chain = entry["chain_hash"]
        batch_file = entry["batch_file"]
        output_sha = entry["output_sha256"]
        record_count = entry["record_count"]

        if entry_prev != prev_chain_hash:
            raise ValueError(
                f"Chain break at ledger line {line_no}: expected prev_chain_hash={prev_chain_hash}, got {entry_prev}"
            )

        if not isinstance(record_count, int) or record_count < 0:
            raise ValueError(f"Invalid record_count at ledger line {line_no}")

        if not isinstance(output_sha, str) or not SHA256_RE.match(output_sha):
            raise ValueError(f"Invalid output_sha256 at ledger line {line_no}")

        expected_chain = sha256_bytes(
            f"{prev_chain_hash}:{batch_file}:{output_sha}:{record_count}".encode("utf-8")
        )
        if entry_chain != expected_chain:
            raise ValueError(
                f"Chain hash mismatch at ledger line {line_no}: expected {expected_chain}, got {entry_chain}"
            )

        if not isinstance(batch_file, str) or not batch_file or "/" in batch_file or ".." in Path(batch_file).parts:
            raise ValueError(f"Invalid batch_file path at ledger line {line_no}: {batch_file}")

        if batch_file in seen_batch_files:
            raise ValueError(f"Duplicate batch_file in ledger at line {line_no}: {batch_file}")
        seen_batch_files.add(batch_file)

        raw_batch = archive_dir / batch_file
        assert_regular_non_symlink(raw_batch, f"batch {batch_file}")
        resolved_batch = raw_batch.resolve()
        if not resolved_batch.is_relative_to(archive_resolved):
            raise ValueError(f"Batch escapes archive directory: {batch_file}")

        actual_batch_sha = sha256_file(resolved_batch)
        if actual_batch_sha != output_sha:
            raise ValueError(
                f"Batch SHA-256 mismatch for {batch_file}: ledger says {output_sha}, file is {actual_batch_sha}"
            )

        if manifest_hashes is not None and batch_file in manifest_hashes:
            if manifest_hashes[batch_file] != actual_batch_sha:
                raise ValueError(f"Manifest digest mismatch for {batch_file}")

        record_hashes = entry.get("record_hashes")
        if record_hashes is not None:
            if not isinstance(record_hashes, list) or len(record_hashes) != record_count:
                raise ValueError(f"record_hashes length mismatch at ledger line {line_no}")
            for rhash in record_hashes:
                if not isinstance(rhash, str) or not SHA256_RE.match(rhash):
                    raise ValueError(f"Invalid record hash at ledger line {line_no}")
                if rhash in seen_record_hashes:
                    raise ValueError(f"Duplicate record hash in ledger at line {line_no}: {rhash}")
                seen_record_hashes.add(rhash)

        prev_chain_hash = expected_chain
        verified_entries += 1

    return prev_chain_hash, verified_entries, seen_batch_files


def audit_archive(
    archive_dir: Path,
    ledger_name: str = "LEDGER.jsonl",
    manifest_name: str | None = None,
    snapshot_manifest_name: str | None = None,
) -> dict[str, object]:
    if archive_dir.is_symlink() or not archive_dir.is_dir():
        raise ValueError(f"Archive directory is missing or is a symlink: {archive_dir}")

    archive_resolved = archive_dir.resolve(strict=True)
    manifest_hashes: dict[str, str] | None = None

    if manifest_name:
        manifest_hashes = parse_manifest(archive_dir / manifest_name, archive_dir, archive_resolved)

    if snapshot_manifest_name:
        parse_manifest(archive_dir / snapshot_manifest_name, archive_dir, archive_resolved)

    ledger_path = archive_dir / ledger_name
    tip_hash, entry_count, batch_files = verify_ledger_and_batches(
        ledger_path=ledger_path,
        archive_dir=archive_dir,
        archive_resolved=archive_resolved,
        manifest_hashes=manifest_hashes,
    )

    return {
        "status": "VERIFIED",
        "archive_dir": str(archive_resolved),
        "ledger_file": ledger_name,
        "entries_verified": entry_count,
        "batches_verified": len(batch_files),
        "chain_tip_hash": tip_hash,
    }


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(
        description="Audit WORM archive LEDGER.jsonl hash chains, batch digests, and manifests."
    )
    parser.add_argument("archive_dir", type=Path, help="Path to sealed archive or restored snapshot directory")
    parser.add_argument("--ledger", default="LEDGER.jsonl", help="Ledger JSONL filename inside archive_dir")
    parser.add_argument("--manifest", default=None, help="Optional manifest filename (e.g., MANIFEST.sha256)")
    parser.add_argument(
        "--snapshot-manifest",
        default=None,
        help="Optional snapshot checksum manifest filename (e.g., ARCHIVE_SNAPSHOT.sha256)",
    )

    args = parser.parse_args(argv)
    try:
        summary = audit_archive(
            archive_dir=args.archive_dir,
            ledger_name=args.ledger,
            manifest_name=args.manifest,
            snapshot_manifest_name=args.snapshot_manifest,
        )
        print(json.dumps(summary, sort_keys=True))
        return 0
    except Exception as exc:
        print(f"AUDIT_FAILED: {exc}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
Yes everything 
999 billion years backup since and restore and blocking all AI models from tampering and destroying anything
Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        2.Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        3.1Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation t
https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://rewards.bing.com/referandearn/
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5

#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

TARGET_DIR="${1:-adpbetty-global-diode}"
GH_USER="adpbetty"
REPO_NAME="adpbetty-global-diode"

mkdir -p "$TARGET_DIR"/{.github/workflows,config,docs/security,scripts,staging/inbox,systemd,tests,worm_vault}
cd "$TARGET_DIR"

if [ ! -d ".git" ]; then
  git init -b main
fi

cat <<'EOF' > .gitignore
__pycache__/
*.pyc
*.sqlite
*.bundle
*.bundle.sha256
*.tmp
.env
worm_vault/*
!worm_vault/.gitkeep
EOF
touch worm_vault/.gitkeep staging/inbox/.gitkeep

cat <<'EOF' > .github/workflows/ci-pipeline.yml
name: adpBetty Verify Pipeline & Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Python 3.13
        uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest ruff

      - name: Lint scripts and tests
        run: ruff check scripts/ tests/

      - name: Run pytest suite
        run: pytest -q

      - name: Verify timeline index
        run: python scripts/verify_timeline.py
EOF

cat <<'EOF' > config/diode_egress_policy.yaml
version: "1.0"
policy_name: "one-way-in-no-way-out-global-monitor"
default_action: "deny"

egress:
  allow_internet: false
  allow_dns: false
  allow_outbound_tcp: false
  allow_outbound_udp: false
  allowed_destinations:
    - "file:///data/vault/"
    - "file:///opt/adpbetty-diode/worm_vault/"

ingestion:
  reject_symlinks: true
  require_sha256_manifest: true
  require_parent_lineage: true
  quiesce_lock_file: "/data/inbox/.SABBATH_QUIESCE"
  allowed_sources:
    - "local_manifest"
    - "worm_snapshot"
    - "git_bundle"
    - "news_feed"
    - "global_collector"

storage:
  output_mode: "0440"
  ledger_file: "LEDGER.jsonl"
  ledger_digest_file: "LEDGER.sha256"
  append_only: true
EOF

cat <<'EOF' > docker-compose.diode.yml
services:
  diode-ingest:
    image: python:3.13-slim
    container_name: adpbetty-diode-ingest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true
    pids_limit: 64
    mem_limit: 512m
    cpus: 1.0
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - ./scripts:/app/scripts:ro
      - ./config:/app/config:ro
      - ./staging/inbox:/data/inbox:ro
      - ./worm_vault:/data/vault:rw
    working_dir: /app
    command:
      - python3
      - /app/scripts/ingest_pipeline.py
      - --input
      - /data/inbox/record.json
      - --ledger
      - /data/vault/LEDGER.jsonl
      - --ledger-sha
      - /data/vault/LEDGER.sha256
EOF

cat <<'EOF' > systemd/adpbetty-diode.service
[Unit]
Description=One-Way-In / No-Way-Out Global Data Monitoring Ingest Worker
After=local-fs.target

[Service]
Type=oneshot
User=nobody
Group=nogroup
WorkingDirectory=/opt/adpbetty-diode
ExecStart=/usr/bin/python3 /opt/adpbetty-diode/scripts/ingest_pipeline.py \
  --input /opt/adpbetty-diode/staging/inbox/record.json \
  --ledger /opt/adpbetty-diode/worm_vault/LEDGER.jsonl \
  --ledger-sha /opt/adpbetty-diode/worm_vault/LEDGER.sha256

ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ReadOnlyPaths=/opt/adpbetty-diode/scripts /opt/adpbetty-diode/config /opt/adpbetty-diode/staging/inbox
ReadWritePaths=/opt/adpbetty-diode/worm_vault
PrivateNetwork=yes
RestrictAddressFamilies=AF_UNIX
CapabilityBoundingSet=
AmbientCapabilities=
NoNewPrivileges=yes
MemoryMax=512M
CPUQuota=50%
TasksMax=64

[Install]
WantedBy=multi-user.target
EOF

cat <<'EOF' > scripts/seal_vault.sh
#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

VAULT_DIR="${1:-worm_vault}"
MANIFEST="${VAULT_DIR}/MANIFEST.sha256"

if [ ! -d "$VAULT_DIR" ]; then
  echo "ERROR: Vault directory not found: $VAULT_DIR" >&2
  exit 1
fi

chmod u+w "$VAULT_DIR"
find "$VAULT_DIR" -maxdepth 2 -type f ! -name "MANIFEST.sha256" ! -name ".gitkeep" | sort | xargs sha256sum > "$MANIFEST"
chmod 0440 "$VAULT_DIR"/*

echo "VAULT_SEALED: $(wc -l < "$MANIFEST") files hashed in $MANIFEST"
EOF
chmod +x scripts/seal_vault.sh

cat <<'EOF' > staging/timeline_index.csv
event_id,date_utc,category,source,description,artifact_path,sha256
EVT-001,2026-12-17,repo_rebuild,github_local,"Initialized adpbetty-global-diode stack",config/diode_egress_policy.yaml,
EOF

cat <<'EOF' > Makefile
.PHONY: test verify-timeline seal-vault lock-staging bundle

test:
	pytest -q

verify-timeline:
	python3 scripts/verify_timeline.py

seal-vault:
	./scripts/seal_vault.sh worm_vault

lock-staging:
	chmod -R a-w staging/
	@echo "staging/ locked read-only."

bundle:
	git bundle create adpbetty_backup_$$(date -u +%Y%m%d).bundle --all
	sha256sum adpbetty_backup_$$(date -u +%Y%m%d).bundle > adpbetty_backup_$$(date -u +%Y%m%d).bundle.sha256
EOF

cat <<'EOF' > docs/security/README.md
# adpBetty Global Diode Security Baseline

- **CI Runner Actions:** Uses `actions/checkout@v7` and `actions/setup-python@v7` with minimal `contents: read` permissions.
- **Branch Protection:** Restrict deletions, block force pushes, require signed commits (SSH/GPG), and require `test-and-verify` on `main`.
- **Network Isolation:** Docker Compose runs with `network_mode: "none"`; systemd runs with `PrivateNetwork=yes` and `ProtectSystem=strict`.
- **Integrity:** Run `make seal-vault` and `sha256sum -c worm_vault/MANIFEST.sha256` after each ingestion batch.
EOF

echo "Scaffolded $TARGET_DIR successfully."
echo "After copying your Python scripts into scripts/ and tests/, commit and push with:"
echo "  git add . && git commit -S -m 'Add full adpBetty diode and monitoring stack'"
echo "  git remote add origin git@github.com:${GH_USER}/${REPO_NAME}.git"
echo "  git push -u origin main"
cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8https://x.com/SHREKRAPhttps://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afmhttps://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnLhttps://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZhttps://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRWhttps://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBBhttps://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSWhttps://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpuhttps://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35https://rewards.bing.com/referandearn/https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU2.https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU3.1https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU1.cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
2cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
1cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
64cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
3.1cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
1.cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
2.#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

TARGET_DIR="${1:-adpbetty-global-diode}"
GH_USER="adpbetty"
REPO_NAME="adpbetty-global-diode"

mkdir -p "$TARGET_DIR"/{.github/workflows,config,docs/security,scripts,staging/inbox,systemd,tests,worm_vault}
cd "$TARGET_DIR"

if [ ! -d ".git" ]; then
  git init -b main
fi

cat <<'EOF' > .gitignore
__pycache__/
*.pyc
*.sqlite
*.bundle
*.bundle.sha256
*.tmp
.env
worm_vault/*
!worm_vault/.gitkeep
EOF
touch worm_vault/.gitkeep staging/inbox/.gitkeep

cat <<'EOF' > .github/workflows/ci-pipeline.yml
name: adpBetty Verify Pipeline & Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Python 3.13
        uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest ruff

      - name: Lint scripts and tests
        run: ruff check scripts/ tests/

      - name: Run pytest suite
        run: pytest -q

      - name: Verify timeline index
        run: python scripts/verify_timeline.py
EOF

cat <<'EOF' > config/diode_egress_policy.yaml
version: "1.0"
policy_name: "one-way-in-no-way-out-global-monitor"
default_action: "deny"

egress:
  allow_internet: false
  allow_dns: false
  allow_outbound_tcp: false
  allow_outbound_udp: false
  allowed_destinations:
    - "file:///data/vault/"
    - "file:///opt/adpbetty-diode/worm_vault/"

ingestion:
  reject_symlinks: true
  require_sha256_manifest: true
  require_parent_lineage: true
  quiesce_lock_file: "/data/inbox/.SABBATH_QUIESCE"
  allowed_sources:
    - "local_manifest"
    - "worm_snapshot"
    - "git_bundle"
    - "news_feed"
    - "global_collector"

storage:
  output_mode: "0440"
  ledger_file: "LEDGER.jsonl"
  ledger_digest_file: "LEDGER.sha256"
  append_only: true
EOF

cat <<'EOF' > docker-compose.diode.yml
services:
  diode-ingest:
    image: python:3.13-slim
    container_name: adpbetty-diode-ingest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true
    pids_limit: 64
    mem_limit: 512m
    cpus: 1.0
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - ./scripts:/app/scripts:ro
      - ./config:/app/config:ro
      - ./staging/inbox:/data/inbox:ro
      - ./worm_vault:/data/vault:rw
    working_dir: /app
    command:
      - python3
      - /app/scripts/ingest_pipeline.py
      - --input
      - /data/inbox/record.json
      - --ledger
      - /data/vault/LEDGER.jsonl
      - --ledger-sha
      - /data/vault/LEDGER.sha256
EOF

cat <<'EOF' > systemd/adpbetty-diode.service
[Unit]
Description=One-Way-In / No-Way-Out Global Data Monitoring Ingest Worker
After=local-fs.target

[Service]
Type=oneshot
User=nobody
Group=nogroup
WorkingDirectory=/opt/adpbetty-diode
ExecStart=/usr/bin/python3 /opt/adpbetty-diode/scripts/ingest_pipeline.py \
  --input /opt/adpbetty-diode/staging/inbox/record.json \
  --ledger /opt/adpbetty-diode/worm_vault/LEDGER.jsonl \
  --ledger-sha /opt/adpbetty-diode/worm_vault/LEDGER.sha256

ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ReadOnlyPaths=/opt/adpbetty-diode/scripts /opt/adpbetty-diode/config /opt/adpbetty-diode/staging/inbox
ReadWritePaths=/opt/adpbetty-diode/worm_vault
PrivateNetwork=yes
RestrictAddressFamilies=AF_UNIX
CapabilityBoundingSet=
AmbientCapabilities=
NoNewPrivileges=yes
MemoryMax=512M
CPUQuota=50%
TasksMax=64

[Install]
WantedBy=multi-user.target
EOF

cat <<'EOF' > scripts/seal_vault.sh
#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

VAULT_DIR="${1:-worm_vault}"
MANIFEST="${VAULT_DIR}/MANIFEST.sha256"

if [ ! -d "$VAULT_DIR" ]; then
  echo "ERROR: Vault directory not found: $VAULT_DIR" >&2
  exit 1
fi

chmod u+w "$VAULT_DIR"
find "$VAULT_DIR" -maxdepth 2 -type f ! -name "MANIFEST.sha256" ! -name ".gitkeep" | sort | xargs sha256sum > "$MANIFEST"
chmod 0440 "$VAULT_DIR"/*

echo "VAULT_SEALED: $(wc -l < "$MANIFEST") files hashed in $MANIFEST"
EOF
chmod +x scripts/seal_vault.sh

cat <<'EOF' > staging/timeline_index.csv
event_id,date_utc,category,source,description,artifact_path,sha256
EVT-001,2026-12-17,repo_rebuild,github_local,"Initialized adpbetty-global-diode stack",config/diode_egress_policy.yaml,
EOF

cat <<'EOF' > Makefile
.PHONY: test verify-timeline seal-vault lock-staging bundle

test:
	pytest -q

verify-timeline:
	python3 scripts/verify_timeline.py

seal-vault:
	./scripts/seal_vault.sh worm_vault

lock-staging:
	chmod -R a-w staging/
	@echo "staging/ locked read-only."

bundle:
	git bundle create adpbetty_backup_$$(date -u +%Y%m%d).bundle --all
	sha256sum adpbetty_backup_$$(date -u +%Y%m%d).bundle > adpbetty_backup_$$(date -u +%Y%m%d).bundle.sha256
EOF

cat <<'EOF' > docs/security/README.md
# adpBetty Global Diode Security Baseline

- **CI Runner Actions:** Uses `actions/checkout@v7` and `actions/setup-python@v7` with minimal `contents: read` permissions.
- **Branch Protection:** Restrict deletions, block force pushes, require signed commits (SSH/GPG), and require `test-and-verify` on `main`.
- **Network Isolation:** Docker Compose runs with `network_mode: "none"`; systemd runs with `PrivateNetwork=yes` and `ProtectSystem=strict`.
- **Integrity:** Run `make seal-vault` and `sha256sum -c worm_vault/MANIFEST.sha256` after each ingestion batch.
EOF

echo "Scaffolded $TARGET_DIR successfully."
echo "After copying your Python scripts into scripts/ and tests/, commit and push with:"
echo "  git add . && git commit -S -m 'Add full adpBetty diode and monitoring stack'"
echo "  git remote add origin git@github.com:${GH_USER}/${REPO_NAME}.git"
echo "  git push -u origin main"
2cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
2Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5archive.py#!/usr/bin/env bash
set -euo pipefail

if [[ $# -lt 2 ]]; then
  echo "Usage: $0 <source_snapshot_dir> <target_parent_dir> [verifier_script]" >&2
  exit 2
fi

SRC_DIR="$1"
TARGET_PARENT="$2"
VERIFIER="${3:-./verify_worm_archive.py}"

if [[ ! -d "$SRC_DIR" ]]; then
  echo "ERROR: Source snapshot directory does not exist: $SRC_DIR" >&2
  exit 1
fi

SNAP_NAME="$(basename "$SRC_DIR")"
DEST_DIR="${TARGET_PARENT%/}/${SNAP_NAME}"

if [[ -e "$DEST_DIR" ]]; then
  echo "ERROR: Target snapshot already exists (refusing overwrite): $DEST_DIR" >&2
  exit 1
fi

mkdir -p "$DEST_DIR"
cp -p "$SRC_DIR"/*.sealed.jsonl "$SRC_DIR"/LEDGER.jsonl "$SRC_DIR"/ARCHIVE_SNAPSHOT.sha256 "$DEST_DIR/"

(
  cd "$DEST_DIR"
  sha256sum -c --strict ARCHIVE_SNAPSHOT.sha256
)

if [[ -f "$VERIFIER" ]]; then
  python3 "$VERIFIER" "$DEST_DIR" \
    --ledger LEDGER.jsonl \
    --snapshot-manifest ARCHIVE_SNAPSHOT.sha256
else
  echo "ERROR: Verifier script not found: $VERIFIER" >&2
  exit 1
fi

find "$DEST_DIR" -type f -exec chmod 0440 {} +
find "$DEST_DIR" -type d -exec chmod 0550 {} +

echo "Migrated and verified snapshot at: $DEST_DIR"
LEDGER.jsonlingest_and_seal.pytest_ingest_and_seal.pysha256sum \
  ingest_and_seal.py \
  test_ingest_and_seal.py \
  secpolicy_validate.go \
  backup_git_bundle.sh \
  sanitize_evidence_urls.py \
  verify_ownership_manifest.sh \
  > OWNERSHIP_PROOF.sha256
chmod 0444 OWNERSHIP_PROOF.sha256
./verify_ownership_manifest.sh OWNERSHIP_PROOF.sha256
# Statement of Authorship, Ownership & Attribution

**Principal / Claimed Owner:** Robert Edward Evans  
**Location:** Washington, Indiana (Daviess County), United States  
**Date:** December 17, 2026  
**Associated Developer & Online Handles:** `re1Lucky365`, `adpsnake7-beep`, `adpbetty`, `@VergilLunar`, `@ROBERTEDWARD7518`, `@2RE1DEVELOPER365`, `@SNAKESKIN365`, `@gmail2co`  
**Associated Email Identifiers:** `evansrobert517@gmail.com`, `evansrobert1496@gmail.com`

## 1. Covered Works & Repositories
Robert Edward Evans asserts authorship and/or ownership over the original governance documents, scripts, configurations, and project materials developed across the repositories and workflows listed below:
- `sovereign-global-law-hub`
- `global-recovery-roadmap`
- `one-way-vault`
- `ghidra-mcp-pipeline`
- `gag-order-defense`
- `yt-sponsor-monitor-hub`
- `ldaputils` (fork/tooling extensions)
- `secpolicy-validate`
- Local ingestion, sealing, and tracking scripts (`ingest_and_seal.py`, `unified_diag_pipeline.py`, `master_auto_track.py`, `truth_finder_audit.py`, `backup_git_bundle.sh`, `sanitize_evidence_urls.py`, `verify_ownership_manifest.sh`)

## 2. Scope & Licensing Boundaries
- **Dual-Licensed Code (`MIT` / `Apache-2.0`):** Designated open-source software artifacts are offered under the MIT License or Apache License, Version 2.0, subject to preserving copyright notices and applicable license conditions.
- **Excluded / Non-Licensed Materials:** Neither open-source license grants authority to hijack or impersonate accounts, misrepresent authorship, redistribute private records or personal data, or use separate creative/studio materials (such as `Brandy-lynn-snyder-studio` or third-party works) outside their express terms.

## 3. Evidentiary Verification Method
- **Cryptographic Digests:** Artifacts, exports, and Git bundles are indexed by `SHA-256` checksums and sealed with read-only permissions (`chmod a-w` / `0444`).
- **Source & Account Records:** Ownership and account history are supported by original repository commits/bundles, local logs, platform account records, and preserved evidentiary exhibits.
sha256sum \
  ingest_and_seal.py \
  test_ingest_and_seal.py \
  secpolicy_validate.go \
  backup_git_bundle.sh \
  > OWNERSHIP_PROOF.sha256
chmod 0444 OWNERSHIP_PROOF.sha256
cat OWNERSHIP_PROOF.sha256
bing.com/search?q=For cash app investments and PayPal and Wells Fargo and acorns online banking &form=DEEPSH&shm=co&traffictype=searchharderbfpr&shmgid=D9927CEB8F5DF027FD8DAC75694A9078&mgidx=0&cpltsrchif=1&convid=85bec7fc-2517-4431-a855-762b99c3b3df&convsig=fhm9QeWJ%2FkcGk8Vh68dh9Reb2Z6Mr2oyw7uuJXmmdhw%3D&cw=321&ch=239&darkschemeovr=1&showselans=1&showonly=topv2w&iframeid=cplt_frame_4&turnindex=2&input=Text&anstype=mag&FORM2=ICSBOX&safesearch=strict&csic=1&forcethemeonce=1&ssp=1&cc=us&PC=SANSAAND
https://www.bing.com/search?q=For%20cash%20app%20investments%20and%20PayPal%20and%20Wells%20Fargo%20and%20acorns%20online%20banking%20&form=DEEPSH&shm=co&traffictype=searchharderbfpr&shmgid=D9927CEB8F5DF027FD8DAC75694A9078&mgidx=0&cpltsrchif=1&convid=85bec7fc-2517-4431-a855-762b99c3b3df&convsig=fhm9QeWJ%2FkcGk8Vh68dh9Reb2Z6Mr2oyw7uuJXmmdhw%3D&cw=321&ch=239&darkschemeovr=1&showselans=1&showonly=topv2w&iframeid=cplt_frame_4&turnindex=2&input=Text&anstype=mag&FORM2=ICSBOX&safesearch=strict&csic=1&forcethemeonce=1&ssp=1&cc=us&PC=SANSAAND
lg-twn.provenpixel.com/plp.php?sigd=0_0_0_0_0_320_694.68fd47.tgk9re&zoneid=8165&oadest=youtube.com&clickid=partner-983b8298-e279-4de7-9c98-59b3bf8fb920
https://lg-twn.provenpixel.com/plp.php?sigd=0_0_0_0_0_320_694.68fd47.tgk9re&zoneid=8165&oadest=youtube.com&clickid=partner-983b8298-e279-4de7-9c98-59b3bf8fb920
Google
https://www.google.com/
Contact Us
https://www.youtube.com/t/contact_us?hl=en_US&utm_source=copilot.com
Hybrid format (Most power Free online open source developer's software
https://copilot.microsoft.com/shares/jSWr7cLVLws69vuWX98tG
You’re trying to do two big things at once: ...
https://copilot.microsoft.com/shares/8XJze771zcATnuSnEeQVQ
I need contact email address for thes companies
https://copilot.microsoft.com/shares/rTWPkRKk5jxPDtQyrJ4iY
Samsung Find
https://samsungfind.samsung.com/login
Samsung Pay Benefits - Activating Cashback
https://samsung.joinkudos.com/merchant-redirect?merchant=%7B%22id%22%3A%2294359%22%2C%22name%22%3A%22Samsung%22%2C%22url%22%3A%22samsung.com%22%7D&rewardCoefficient=0&boostMultiplier=2&boostDisplayType=PERCENTAGE&boostShowUpTo=1&boostPreviousAmount=null&pageType=UNKNOWN&isBoostActivation=1&returnURL=https%3A%2F%2Fclick.linksynergy.com%2Ffs-bin%2Fclick%3Fid%3DSfA*TxYfVH0%26offerid%3D1122500.17%26subid%3D0%26type%3D4%26u1%3D5ad341ce47f29e73ba3a05ce6244c7698130ba7c.94359.880abc9b-2664-4217-ba01-8011f5a29cc8%26url%3Dhttps%253A%252F%252Fsamsungfind.samsung.com%252Flogin&isFlashBoost=false&context=BOOST_ACTIVATION&tenant=samsung
Samsung Find
https://samsungfind.samsung.com/?modal=settings
Sign in
https://account.samsung.com/iam/oauth2/authorize?response_type=code&client_id=kv5di1wr19&locale=en-US&countryCode=US&redirect_uri=https%3A%2F%2Fwww.samsung.com%2Faemapi%2Fv6%2Fdata-login%2FafterLogin.us.json&state=GLBit59xz5mdbl&goBackURL=https%3A%2F%2Fwww.samsung.com%2Fus%2Fsupport%2F&scope=
click.linksynergy.com/fs-bin/click?u1=1162600162&id=RS843rWg1v0&offerid=1122500&type=3&subid=0
https://click.linksynergy.com/fs-bin/click?u1=1162600162&id=RS843rWg1v0&offerid=1122500&type=3&subid=0
One account. Any device.
https://account.samsung.com/iam/sign-in/galaxy-device
Support Home | Official Samsung Support US
https://www.samsung.com/us/support/
Microsoft Privacy Statement – Microsoft privacy
https://www.microsoft.com/en-us/privacy/privacystatement?utm_source=copilot.com
lg-zhr.provenpixel.com/plp.php?sigd=980_1609_0_0_0_320_694.d33e50.tga7ew&zoneid=8165&oadest=microsoft.com&clickid=partner-9de86369-e865-4923-aca3-57f02fb6a7e2
https://lg-zhr.provenpixel.com/plp.php?sigd=980_1609_0_0_0_320_694.d33e50.tga7ew&zoneid=8165&oadest=microsoft.com&clickid=partner-9de86369-e865-4923-aca3-57f02fb6a7e2
api-partners.kindred.co/clicks/activate?UserId=f1779ac1-3873-429b-9ebf-f035e4887fff&ConsentString=CQldjZ6QldjZ6AKACBktAaEgAP_gAAAAAGmQg1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAEAAAAA.Ig1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAE&TrackingLink=https%253A%252F%252Flg.provenpixel.com%252Fplp.php%253Fzoneid%253D8165%2526oadest%253Dmicrosoft.com%2526clickid%253Dpartner-9de86369-e865-4923-aca3-57f02fb6a7e2&Source=Android&PartnerId=aa585b02-6da3-422a-1bb7-08dac0dee4f2
https://api-partners.kindred.co/clicks/activate?UserId=f1779ac1-3873-429b-9ebf-f035e4887fff&ConsentString=CQldjZ6QldjZ6AKACBktAaEgAP_gAAAAAGmQg1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAEAAAAA.Ig1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAE&TrackingLink=https%253A%252F%252Flg.provenpixel.com%252Fplp.php%253Fzoneid%253D8165%2526oadest%253Dmicrosoft.com%2526clickid%253Dpartner-9de86369-e865-4923-aca3-57f02fb6a7e2&Source=Android&PartnerId=aa585b02-6da3-422a-1bb7-08dac0dee4f2
Google Play
https://play.google/comment-posting-policy/
Health Insurance Quotes - Affordable Health Plan Options 2026
https://enter.yourpocket.com/
Your Pocket
https://enter.yourpocket.com/?site_id=257&LPGID=1203&sequence_id=21770&forceReload=true&email=kcain0108%40gmail.com&aff_name=WIH%20SMS&aff_id=1705&aff_sub=T4YPGWFyphc260501&aff_sub2=f95010ca&ha_transaction_id=20f9912eaec7457ebfb81e38c7c7a17e&ha_offer_id=8460&first_name=Robert&last_name=Evans&phone=18127868164&address_1=606%20North%205th%20Ave&address_2=715%20Utica%20sellersburg%20rd&city=&state=IN&zip=47710&dob_m=&dob_d=&dob_y=&age=30&gender=male&dob=1995-07-08&job_title=
Some House Republicans vote with Democrats to send more aid to Ukraine - YouTube
https://m.youtube.com/watch?v=RMSua6JUWhM
💔 HEARTBREAKING: Michael Bennett's Soul-Stirring "After I'm Gone" Performance! - YouTube
https://m.youtube.com/watch?v=KeO7gOnIX34&list=RDKeO7gOnIX34&start_radio=1&pp=oAcB
Google
https://www.google.com/
Welcome, friend - Inverted Passion
https://invertedpassion.com/
Online Coding Courses & Certifications | W3Schools — W3Schools.com
https://campus.w3schools.com/
Full Access - 45+ Certificates | W3Schools — W3Schools.com
https://campus.w3schools.com/products/w3schools-full-access-course
Full Access - 45+ Certificates | W3Schools — W3Schools.com
https://campus.w3schools.com/products/w3schools-full-access-course#qv41JzyQBGT



Need to collect signatures on documents?
Use the link below to sign up for a free Docusign 30-day trial. No credit card required.
https://docu.ly/androidfreetrial
# Statement of Authorship, Ownership & Attribution

**Principal / Claimed Owner:** Robert Edward Evans  
**Location:** Washington, Indiana (Daviess County), United States  
**Date:** December 17, 2026  
**Associated Developer & Online Handles:** `re1Lucky365`, `adpsnake7-beep`, `adpbetty`, `@VergilLunar`, `@ROBERTEDWARD7518`, `@2RE1DEVELOPER365`, `@SNAKESKIN365`, `@gmail2co`  
**Associated Email Identifiers:** `evansrobert517@gmail.com`, `evansrobert1496@gmail.com`

## 1. Covered Works & Repositories
Robert Edward Evans asserts authorship and/or ownership over the original governance documents, scripts, configurations, and project materials developed across the repositories and workflows listed below:
- `sovereign-global-law-hub`
- `global-recovery-roadmap`
- `one-way-vault`
- `ghidra-mcp-pipeline`
- `gag-order-defense`
- `yt-sponsor-monitor-hub`
- `ldaputils` (fork/tooling extensions)
- `secpolicy-validate`
- Local ingestion, sealing, and tracking scripts (`ingest_and_seal.py`, `unified_diag_pipeline.py`, `master_auto_track.py`, `truth_finder_audit.py`, `backup_git_bundle.sh`)

## 2. Scope & Licensing Boundaries
- **Dual-Licensed Code (`MIT` / `Apache-2.0`):** Designated open-source software artifacts are offered under the MIT License or Apache License, Version 2.0, subject to preserving copyright notices and applicable license conditions.
- **Excluded / Non-Licensed Materials:** Neither open-source license grants authority to hijack or impersonate accounts, misrepresent authorship, redistribute private records or personal data, or use separate creative/studio materials (such as `Brandy-lynn-snyder-studio` or third-party works) outside their express terms.

## 3. Evidentiary Verification Method
- **Cryptographic Digests:** Artifacts, exports, and Git bundles are indexed by `SHA-256` checksums and sealed with read-only permissions (`chmod a-w` / `0444`).
- **Source & Account Records:** Ownership and account history are supported by original repository commits/bundles, local logs, platform account records, and preserved evidentiary exhibits.
sha256sum \
  ingest_and_seal.py \
  test_ingest_and_seal.py \
  secpolicy_validate.go \
  backup_git_bundle.sh \
  > OWNERSHIP_PROOF.sha256
chmod 0444 OWNERSHIP_PROOF.sha256
cat OWNERSHIP_PROOF.sha256
# Statement of Authorship, Ownership & Attribution

**Principal / Claimed Owner:** Robert Edward Evans  
**Location:** Washington, Indiana (Daviess County), United States  
**Date:** December 17, 2026  
**Associated Developer & Online Handles:** `re1Lucky365`, `adpsnake7-beep`, `adpbetty`, `@VergilLunar`, `@ROBERTEDWARD7518`, `@2RE1DEVELOPER365`, `@SNAKESKIN365`, `@gmail2co`  
**Associated Email Identifiers:** `evansrobert517@gmail.com`, `evansrobert1496@gmail.com`

## 1. Covered Works & Repositories
Robert Edward Evans asserts authorship and/or ownership over the original governance documents, scripts, configurations, and project materials developed across the repositories and workflows listed below:
- `sovereign-global-law-hub`
- `global-recovery-roadmap`
- `one-way-vault`
- `ghidra-mcp-pipeline`
- `gag-order-defense`
- `yt-sponsor-monitor-hub`
- `ldaputils` (fork/tooling extensions)
- `secpolicy-validate`
- Local ingestion, sealing, and tracking scripts (`ingest_and_seal.py`, `unified_diag_pipeline.py`, `master_auto_track.py`, `truth_finder_audit.py`, `backup_git_bundle.sh`)

## 2. Scope & Licensing Boundaries
- **Dual-Licensed Code (`MIT` / `Apache-2.0`):** Designated open-source software artifacts are offered under the MIT License or Apache License, Version 2.0, subject to preserving copyright notices and applicable license conditions.
- **Excluded / Non-Licensed Materials:** Neither open-source license grants authority to hijack or impersonate accounts, misrepresent authorship, redistribute private records or personal data, or use separate creative/studio materials (such as `Brandy-lynn-snyder-studio` or third-party works) outside their express terms.

## 3. Evidentiary Verification Method
- **Cryptographic Digests:** Artifacts, exports, and Git bundles are indexed by `SHA-256` checksums and sealed with read-only permissions (`chmod a-w` / `0444`).
- **Source & Account Records:** Ownership and account history are supported by original repository commits/bundles, local logs, platform account records, and preserved evidentiary exhibits.
bing.com/search?q=For cash app investments and PayPal and Wells Fargo and acorns online banking &form=DEEPSH&shm=co&traffictype=searchharderbfpr&shmgid=D9927CEB8F5DF027FD8DAC75694A9078&mgidx=0&cpltsrchif=1&convid=85bec7fc-2517-4431-a855-762b99c3b3df&convsig=fhm9QeWJ%2FkcGk8Vh68dh9Reb2Z6Mr2oyw7uuJXmmdhw%3D&cw=321&ch=239&darkschemeovr=1&showselans=1&showonly=topv2w&iframeid=cplt_frame_4&turnindex=2&input=Text&anstype=mag&FORM2=ICSBOX&safesearch=strict&csic=1&forcethemeonce=1&ssp=1&cc=us&PC=SANSAAND
https://www.bing.com/search?q=For%20cash%20app%20investments%20and%20PayPal%20and%20Wells%20Fargo%20and%20acorns%20online%20banking%20&form=DEEPSH&shm=co&traffictype=searchharderbfpr&shmgid=D9927CEB8F5DF027FD8DAC75694A9078&mgidx=0&cpltsrchif=1&convid=85bec7fc-2517-4431-a855-762b99c3b3df&convsig=fhm9QeWJ%2FkcGk8Vh68dh9Reb2Z6Mr2oyw7uuJXmmdhw%3D&cw=321&ch=239&darkschemeovr=1&showselans=1&showonly=topv2w&iframeid=cplt_frame_4&turnindex=2&input=Text&anstype=mag&FORM2=ICSBOX&safesearch=strict&csic=1&forcethemeonce=1&ssp=1&cc=us&PC=SANSAAND
lg-twn.provenpixel.com/plp.php?sigd=0_0_0_0_0_320_694.68fd47.tgk9re&zoneid=8165&oadest=youtube.com&clickid=partner-983b8298-e279-4de7-9c98-59b3bf8fb920
https://lg-twn.provenpixel.com/plp.php?sigd=0_0_0_0_0_320_694.68fd47.tgk9re&zoneid=8165&oadest=youtube.com&clickid=partner-983b8298-e279-4de7-9c98-59b3bf8fb920
Google
https://www.google.com/
Contact Us
https://www.youtube.com/t/contact_us?hl=en_US&utm_source=copilot.com
Hybrid format (Most power Free online open source developer's software
https://copilot.microsoft.com/shares/jSWr7cLVLws69vuWX98tG
You’re trying to do two big things at once: ...
https://copilot.microsoft.com/shares/8XJze771zcATnuSnEeQVQ
I need contact email address for thes companies
https://copilot.microsoft.com/shares/rTWPkRKk5jxPDtQyrJ4iY
Samsung Find
https://samsungfind.samsung.com/login
Samsung Pay Benefits - Activating Cashback
https://samsung.joinkudos.com/merchant-redirect?merchant=%7B%22id%22%3A%2294359%22%2C%22name%22%3A%22Samsung%22%2C%22url%22%3A%22samsung.com%22%7D&rewardCoefficient=0&boostMultiplier=2&boostDisplayType=PERCENTAGE&boostShowUpTo=1&boostPreviousAmount=null&pageType=UNKNOWN&isBoostActivation=1&returnURL=https%3A%2F%2Fclick.linksynergy.com%2Ffs-bin%2Fclick%3Fid%3DSfA*TxYfVH0%26offerid%3D1122500.17%26subid%3D0%26type%3D4%26u1%3D5ad341ce47f29e73ba3a05ce6244c7698130ba7c.94359.880abc9b-2664-4217-ba01-8011f5a29cc8%26url%3Dhttps%253A%252F%252Fsamsungfind.samsung.com%252Flogin&isFlashBoost=false&context=BOOST_ACTIVATION&tenant=samsung
Samsung Find
https://samsungfind.samsung.com/?modal=settings
Sign in
https://account.samsung.com/iam/oauth2/authorize?response_type=code&client_id=kv5di1wr19&locale=en-US&countryCode=US&redirect_uri=https%3A%2F%2Fwww.samsung.com%2Faemapi%2Fv6%2Fdata-login%2FafterLogin.us.json&state=GLBit59xz5mdbl&goBackURL=https%3A%2F%2Fwww.samsung.com%2Fus%2Fsupport%2F&scope=
click.linksynergy.com/fs-bin/click?u1=1162600162&id=RS843rWg1v0&offerid=1122500&type=3&subid=0
https://click.linksynergy.com/fs-bin/click?u1=1162600162&id=RS843rWg1v0&offerid=1122500&type=3&subid=0
One account. Any device.
https://account.samsung.com/iam/sign-in/galaxy-device
Support Home | Official Samsung Support US
https://www.samsung.com/us/support/
Microsoft Privacy Statement – Microsoft privacy
https://www.microsoft.com/en-us/privacy/privacystatement?utm_source=copilot.com
lg-zhr.provenpixel.com/plp.php?sigd=980_1609_0_0_0_320_694.d33e50.tga7ew&zoneid=8165&oadest=microsoft.com&clickid=partner-9de86369-e865-4923-aca3-57f02fb6a7e2
https://lg-zhr.provenpixel.com/plp.php?sigd=980_1609_0_0_0_320_694.d33e50.tga7ew&zoneid=8165&oadest=microsoft.com&clickid=partner-9de86369-e865-4923-aca3-57f02fb6a7e2
api-partners.kindred.co/clicks/activate?UserId=f1779ac1-3873-429b-9ebf-f035e4887fff&ConsentString=CQldjZ6QldjZ6AKACBktAaEgAP_gAAAAAGmQg1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAEAAAAA.Ig1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAE&TrackingLink=https%253A%252F%252Flg.provenpixel.com%252Fplp.php%253Fzoneid%253D8165%2526oadest%253Dmicrosoft.com%2526clickid%253Dpartner-9de86369-e865-4923-aca3-57f02fb6a7e2&Source=Android&PartnerId=aa585b02-6da3-422a-1bb7-08dac0dee4f2
https://api-partners.kindred.co/clicks/activate?UserId=f1779ac1-3873-429b-9ebf-f035e4887fff&ConsentString=CQldjZ6QldjZ6AKACBktAaEgAP_gAAAAAGmQg1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAEAAAAA.Ig1NX_H__bX9v-Xr36ft0eY1f99j77uQxBhfJs-4FyLvW_JwX32EyNE26tqYKmRIEu3ZBIQFtHJnURVihaogVrzHsYkGchTNKJ-BkgHMRa2dYCF5vmYtj-QKZ5_p_d3f52T_9_dv-3dzzz91nv3f9f2dlcKida59tH_n_bRKb-7Ie9-7-_4v09t_rk2_eTVv_9evv79-u_t____9_9__AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAE&TrackingLink=https%253A%252F%252Flg.provenpixel.com%252Fplp.php%253Fzoneid%253D8165%2526oadest%253Dmicrosoft.com%2526clickid%253Dpartner-9de86369-e865-4923-aca3-57f02fb6a7e2&Source=Android&PartnerId=aa585b02-6da3-422a-1bb7-08dac0dee4f2
Google Play
https://play.google/comment-posting-policy/
Health Insurance Quotes - Affordable Health Plan Options 2026
https://enter.yourpocket.com/
Your Pocket
https://enter.yourpocket.com/?site_id=257&LPGID=1203&sequence_id=21770&forceReload=true&email=kcain0108%40gmail.com&aff_name=WIH%20SMS&aff_id=1705&aff_sub=T4YPGWFyphc260501&aff_sub2=f95010ca&ha_transaction_id=20f9912eaec7457ebfb81e38c7c7a17e&ha_offer_id=8460&first_name=Robert&last_name=Evans&phone=18127868164&address_1=606%20North%205th%20Ave&address_2=715%20Utica%20sellersburg%20rd&city=&state=IN&zip=47710&dob_m=&dob_d=&dob_y=&age=30&gender=male&dob=1995-07-08&job_title=
Some House Republicans vote with Democrats to send more aid to Ukraine - YouTube
https://m.youtube.com/watch?v=RMSua6JUWhM
💔 HEARTBREAKING: Michael Bennett's Soul-Stirring "After I'm Gone" Performance! - YouTube
https://m.youtube.com/watch?v=KeO7gOnIX34&list=RDKeO7gOnIX34&start_radio=1&pp=oAcB
Google
https://www.google.com/
Welcome, friend - Inverted Passion
https://invertedpassion.com/
Online Coding Courses & Certifications | W3Schools — W3Schools.com
https://campus.w3schools.com/
Full Access - 45+ Certificates | W3Schools — W3Schools.com
https://campus.w3schools.com/products/w3schools-full-access-course
Full Access - 45+ Certificates | W3Schools — W3Schools.com
https://campus.w3schools.com/products/w3schools-full-access-course#qv41JzyQBGT



Need to collect signatures on documents?
Use the link below to sign up for a free Docusign 30-day trial. No credit card required.
https://docu.ly/androidfreetrial
Here is how to add deterministic tar.zst archive packaging with matching .sha256 manifests and customizable workspace rules (--forbid-name, --require-path) so your pipeline covers both artifact bundling and stricter repository checks.
1. Packaging tar.zst Bundles with SHA-256 Checksums (scripts/package_bundle.py)
This script packages a target directory into a deterministic .tar.zst archive (sorting entries, normalizing timestamps/permissions, and setting mtime=0 for reproducibility) and writes a companion <archive>.sha256 file.
#!/usr/bin/env python3
"""Create a deterministic tar.zst archive and companion SHA-256 checksum file."""

from __future__ import annotations

import argparse
import hashlib
import os
import subprocess
import sys
import tarfile
import tempfile
from pathlib import Path

EXCLUDED_DIRS = {".git", "__pycache__", ".pytest_cache", ".venv", "venv", "node_modules"}


def _reset_tarinfo(info: tarfile.TarInfo) -> tarfile.TarInfo:
    info.uid = 0
    info.gid = 0
    info.uname = ""
    info.gname = ""
    info.mtime = 0
    if info.isdir():
        info.mode = 0o755
    elif info.isfile():
        info.mode = 0o644
    return info


def build_deterministic_tar(source_dir: Path, tar_path: Path) -> None:
    source_resolved = source_dir.resolve()
    files_and_dirs: list[tuple[Path, str]] = []

    for current_root, dirnames, filenames in os.walk(source_resolved):
        dirnames[:] = sorted(d for d in dirnames if d not in EXCLUDED_DIRS)
        filenames.sort()

        current_path = Path(current_root)
        rel_root = current_path.relative_to(source_resolved)

        if str(rel_root) != ".":
            files_and_dirs.append((current_path, rel_root.as_posix()))

        for fname in filenames:
            full_file = current_path / fname
            if full_file.is_symlink():
                continue
            arcname = fname if str(rel_root) == "." else f"{rel_root.as_posix()}/{fname}"
            files_and_dirs.append((full_file, arcname))

    with tarfile.open(tar_path, mode="w", format=tarfile.PAX_FORMAT) as tf:
        for src_path, arcname in files_and_dirs:
            tf.add(src_path, arcname=arcname, recursive=False, filter=_reset_tarinfo)


def compress_zst(tar_path: Path, zst_path: Path, level: int = 3) -> None:
    zst_path.parent.mkdir(parents=True, exist_ok=True)
    with tar_path.open("rb") as src, zst_path.open("wb") as dst:
        subprocess.run(
            ["zstd", f"-{level}", "--force", "--stdout"],
            stdin=src,
            stdout=dst,
            check=True,
        )


def write_sha256_sidecar(artifact_path: Path, checksum_path: Path) -> str:
    h = hashlib.sha256()
    with artifact_path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    digest = h.hexdigest()
    checksum_path.write_text(f"{digest}  {artifact_path.name}\n", encoding="utf-8")
    return digest


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Package deterministic tar.zst bundle + SHA-256.")
    parser.add_argument("--source", required=True, help="Directory to archive")
    parser.add_argument("--out", required=True, help="Output .tar.zst path")
    parser.add_argument("--level", type=int, default=3, help="zstd compression level (1-19)")
    args = parser.parse_args(argv)

    source_dir = Path(args.source)
    if not source_dir.is_dir():
        print(f"[BUNDLE FAIL] Source directory not found: {source_dir}", file=sys.stderr)
        return 1

    zst_path = Path(args.out)
    if not zst_path.name.endswith(".tar.zst"):
        print(f"[BUNDLE FAIL] Output path must end with .tar.zst: {zst_path}", file=sys.stderr)
        return 1

    checksum_path = Path(f"{zst_path}.sha256")

    try:
        with tempfile.TemporaryDirectory() as tmpdir:
            raw_tar = Path(tmpdir) / "bundle.tar"
            build_deterministic_tar(source_dir, raw_tar)
            compress_zst(raw_tar, zst_path, level=args.level)
        digest = write_sha256_sidecar(zst_path, checksum_path)
    except (subprocess.CalledProcessError, FileNotFoundError, OSError) as exc:
        print(f"[BUNDLE FAIL] {exc}", file=sys.stderr)
        return 1

    print(f"[BUNDLE OK] archive={zst_path} sha256={digest} sidecar={checksum_path}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())

2. Custom Rules in scripts/local_workspace_audit.py
Update audit_workspace and main in scripts/local_workspace_audit.py so you can pass repeatable --require-path and --forbid-name flags from the CLI or wrapper script:
# Add these helper checks inside audit_workspace(root, manifest, required_paths=(), forbidden_names=()):
    root_resolved = root.resolve()

    for req_rel in required_paths:
        req_target = (root_resolved / req_rel).resolve()
        if not req_target.exists():
            errors.append(f"Missing required workspace path: {req_rel}")

    if forbidden_names:
        forbidden_set = set(forbidden_names)
        ignored_dirs = {".git", "__pycache__", ".pytest_cache", ".venv", "venv", "node_modules"}
        for path in root_resolved.rglob("*"):
            if any(part in ignored_dirs for part in path.parts):
                continue
            if path.name in forbidden_set:
                errors.append(f"Forbidden workspace item found: {path.relative_to(root_resolved)}")

And in main:
    parser.add_argument(
        "--require-path",
        action="append",
        default=[],
        help="Relative path that must exist under --root (repeatable)",
    )
    parser.add_argument(
        "--forbid-name",
        action="append",
        default=[],
        help="File or directory name forbidden under --root (repeatable)",
    )

3. Wiring Packaging & Verification Together
chmod +x scripts/package_bundle.py

# 1. Build a checksummed .tar.zst bundle into build/
python3 scripts/package_bundle.py --source . --out build/workspace_bundle.tar.zst

# 2. Verify the bundle's own SHA-256 sidecar from build/
(cd build && sha256sum -c workspace_bundle.tar.zst.sha256)

# 3. Run your master pipeline with custom workspace rules
python3 scripts/local_workspace_audit.py \
  --root . \
  --manifest build/SHA256SUMS \
  --require-path README.md \
  --forbid-name .DS_Store

Would you like to wire scripts/package_bundle.py directly into scripts/run_master_pipeline.sh behind an optional flag (like --bundle-out), or add tests for the new packaging and custom audit rules?
yes 
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="${1:-.}"
MANIFEST_PATH="${2:-}"
PROVENANCE_PATH="${3:-}"
LOG_DIR="${PIPELINE_LOG_DIR:-${HOME}/.local/state/master_pipeline}"
TIMESTAMP_UTC="$(date -u +"%Y-%m-%dT%H-%M-%SZ")"
LOG_FILE="${LOG_DIR}/pipeline_runs.jsonl"

mkdir -p "${LOG_DIR}"

AUDIT_CMD=(python3 scripts/local_workspace_audit.py --root "${ROOT_DIR}")
if [[ -n "${MANIFEST_PATH}" ]]; then
  AUDIT_CMD+=(--manifest "${MANIFEST_PATH}")
fi

GUARD_CMD=(python3 scripts/clean_pipeline_guard.py --root "${ROOT_DIR}")
if [[ -n "${PROVENANCE_PATH}" ]]; then
  GUARD_CMD+=(--provenance "${PROVENANCE_PATH}")
fi

echo "[1/3] Running local workspace & manifest audit..."
"${AUDIT_CMD[@]}"

echo "[2/3] Running clean pipeline & provenance guard..."
"${GUARD_CMD[@]}"

echo "[3/3] Running pytest suite..."
pytest -q

printf '{"timestamp_utc":"%s","root":"%s","status":"PASSED"}\n' \
  "${TIMESTAMP_UTC}" \
  "$(cd "${ROOT_DIR}" && pwd)" >> "${LOG_FILE}"

echo "Master pipeline passed. Logged to ${LOG_FILE}"
chmod +x scripts/run_master_pipeline.sh
bash scripts/run_master_pipeline.sh . build/SHA256SUMS config/provenance.json
tail -n 5 "${HOME}/.local/state/master_pipeline/pipeline_runs.jsonl"
A practical "Master System & Pipeline" for a local-first engineering setup is a single, deterministic entry point that runs your validation checks, verifies SHA-256 integrity manifests, runs pytest, and records an auditable local log—without hidden network side effects or overclaimed automation. (This is general software engineering guidance, not legal or security advice.)
1. Unified Local Master Runner (scripts/run_master_pipeline.sh)
This shell script executes your workspace audit, clean pipeline/provenance guard, and pytest suite in order, writing a timestamped JSON-lines summary to a local log directory while failing closed (set -euo pipefail) if any check fails.
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="${1:-.}"
MANIFEST_PATH="${2:-}"
PROVENANCE_PATH="${3:-}"
LOG_DIR="${PIPELINE_LOG_DIR:-${HOME}/.local/state/master_pipeline}"
TIMESTAMP_UTC="$(date -u +"%Y-%m-%dT%H-%M-%SZ")"
LOG_FILE="${LOG_DIR}/pipeline_runs.jsonl"

mkdir -p "${LOG_DIR}"

AUDIT_CMD=(python3 scripts/local_workspace_audit.py --root "${ROOT_DIR}")
if [[ -n "${MANIFEST_PATH}" ]]; then
  AUDIT_CMD+=(--manifest "${MANIFEST_PATH}")
fi

GUARD_CMD=(python3 scripts/clean_pipeline_guard.py --root "${ROOT_DIR}")
if [[ -n "${PROVENANCE_PATH}" ]]; then
  GUARD_CMD+=(--provenance "${PROVENANCE_PATH}")
fi

echo "[1/3] Running local workspace & manifest audit..."
"${AUDIT_CMD[@]}"

echo "[2/3] Running clean pipeline & provenance guard..."
"${GUARD_CMD[@]}"

echo "[3/3] Running pytest suite..."
pytest -q

printf '{"timestamp_utc":"%s","root":"%s","status":"PASSED"}\n' \
  "${TIMESTAMP_UTC}" \
  "$(cd "${ROOT_DIR}" && pwd)" >> "${LOG_FILE}"

echo "Master pipeline passed. Logged to ${LOG_FILE}"

2. How to Run & Verify It
 * Make the script executable:
   chmod +x scripts/run_master_pipeline.sh

 * Run against your repository root (and optionally pass a SHA256SUMS manifest and provenance.json):
   bash scripts/run_master_pipeline.sh . build/SHA256SUMS config/provenance.json

 * Inspect the append-only run log:
   tail -n 5 "${HOME}/.local/state/master_pipeline/pipeline_runs.jsonl"

3. Guardrails for Multi-Stage & Cross-Repo Pipelines
 * Explicit over implicit: Pass paths, remotes, and flags explicitly rather than relying on silent background changes or unverified external endpoints.
 * Immutable, checksummed artifacts: Pair every archive or release bundle (such as tar.zst) with a sha256sum manifest and verify it before moving files to backup or mirror targets.
 * Honest boundaries: Keep sensitive records, credentials, and real personal data out of Git repositories, and treat any simulated or synthetic outputs strictly as test artifacts.

[Unit]
Description=adpBetty GitHub Mirror, Zstd Seal, and Vault Verification
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
User=root
Group=root
WorkingDirectory=/opt/adpbetty
Environment=PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
ExecStart=/bin/bash /opt/adpbetty/pipelines/mirror_and_seal_github.sh /var/lib/adpbetty/github-mirrors /var/lib/adpbetty/vault
ExecStart=/bin/bash /opt/adpbetty/pipelines/verify_vault_archives.sh /var/lib/adpbetty/vault

# Hardening & isolation
PrivateTmp=true
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/adpbetty /root/.ssh /root/.config/gh
StandardOutput=journal
StandardError=journal
[Unit]
Description=Daily Timer for adpBetty GitHub Mirror and Vault Verification
Requires=adpbetty-github-vault.service

[Timer]
OnCalendar=*-*-* 03:00:00
RandomizedDelaySec=15m
Persistent=true
Unit=adpbetty-github-vault.service

[Install]
WantedBy=timers.target
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-github-vault.timer

# Inspect timer schedule and last run status
sudo systemctl list-timers adpbetty-github-vault.timer
sudo systemctl status adpbetty-github-vault.timer

# Trigger an immediate test run and watch logs
sudo systemctl start adpbetty-github-vault.service
sudo journalctl -u adpbetty-github-vault.service -n 100 --no-pager

<div align="center">
  <picture align="center">
    <source media="(prefers-color-scheme: dark)" srcset="media/icons/foundry_local_white.svg">
    <source media="(prefers-color-scheme: light)" srcset="media/icons/foundry_local_black.svg">
    <img alt="AI Foundry icon." src="media/icons/foundry_local_black.svg" height="100" style="max-width: 100%;">
  </picture>
<div id="user-content-toc">
  <ul align="center" style="list-style: none;">
    <summary>
      <h1>Foundry Local</h1><br>
     <h3><a href="https://aka.ms/foundry-local-installer">Download</a> | <a href="https://aka.ms/foundry-local-docs">Documentation</a> | <a href="https://aka.ms/foundry-local-discord">Discord</a></h3>
    </summary>
  </ul>
</div>
</div>

## 👋 Welcome to Foundry Local

Foundry Local brings the power of Azure AI Foundry to your local device **without requiring an Azure subscription**. It allows you to:

- Run Generative AI models directly on your local hardware - no sign-up required.
- Keep all data processing on-device for enhanced privacy and security
- Integrate models with your applications through an OpenAI-compatible API
- Optimize performance using ONNX Runtime and hardware acceleration

## 🚀 Quickstart

1. **Install Foundry Local:**

   - **Windows**: Install Foundry Local for your architecture (x64 or arm64):

     ```bash
       winget install Microsoft.FoundryLocal
     ```

- **MacOS**: Open a terminal and run the following command:
  `bash
    brew install microsoft/foundrylocal/foundrylocal
    `
  Alternatively, you can download the installers from the [releases page](https://github.com/microsoft/Foundry-Local/releases) and follow the on-screen installation instructions.

> [!TIP]
> For any issues, refer to the [Installation section](#installing) below.

2. **Run your first model**: Open a terminal and run the following command to run a model:

   ```bash
   foundry model run phi-3.5-mini
   ```

> [!NOTE]
> The `foundry model run <model>` command will automatically download the model if it's not already cached on your local machine, and then start an interactive chat session with the model.

Foundry Local will automatically select and download a model _variant_ with the best performance for your hardware. For example:

- if you have an Nvidia CUDA GPU, it will download the CUDA-optimized model.
- if you have a Qualcomm NPU, it will download the NPU-optimized model.
- if you don't have a GPU or NPU, Foundry local will download the CPU-optimized model.

### 🔍 Explore available models

You can list all available models by running the following command:

```bash
foundry model ls
```

This will show you a list of all models that can be run locally, including their names, sizes, and other details.

## 🧑‍💻 Integrate with your applications using the SDK

Foundry Local has an easy-to-use SDK (C#, Python, JavaScript) to get you started with existing applications:

### C#

The C# SDK is available as a package on NuGet. You can install it using the .NET CLI:

```bash
dotnet add package Microsoft.AI.Foundry.Local.WinML
```

> [!TIP]
> The C# SDK does not require end users to have Foundry Local CLI installed. It is a completely self-contained SDK that will does not depend on any external services. Also, the C# SDK has native in-process Chat Completions and Audio Transcription APIs that do not require HTTP calls to the local Foundry service.

Here is an example of using the C# SDK to run a model and generate a chat completion:

```csharp
using Microsoft.AI.Foundry.Local;
using Betalgo.Ranul.OpenAI.ObjectModels.RequestModels;
using Microsoft.Extensions.Logging;

CancellationToken ct = new CancellationToken();

var config = new Configuration
{
    AppName = "my-app-name",
    LogLevel = Microsoft.AI.Foundry.Local.LogLevel.Debug
};

using var loggerFactory = LoggerFactory.Create(builder =>
{
    builder.SetMinimumLevel(Microsoft.Extensions.Logging.LogLevel.Debug);
});
var logger = loggerFactory.CreateLogger<Program>();

// Initialize the singleton instance.
await FoundryLocalManager.CreateAsync(config, logger);
var mgr = FoundryLocalManager.Instance;

// Get the model catalog
var catalog = await mgr.GetCatalogAsync();

// List available models
Console.WriteLine("Available models for your hardware:");
var models = await catalog.ListModelsAsync();
foreach (var availableModel in models)
{
    foreach (var variant in availableModel.Variants)
    {
        Console.WriteLine($"  - Alias: {variant.Alias} (Id: {string.Join(", ", variant.Id)})");
    }
}

// Get a model using an alias
var model = await catalog.GetModelAsync("qwen2.5-0.5b") ?? throw new Exception("Model not found");


// is model cached
Console.WriteLine($"Is model cached: {await model.IsCachedAsync()}");

// print out cached models
var cachedModels = await catalog.GetCachedModelsAsync();
Console.WriteLine("Cached models:");
foreach (var cachedModel in cachedModels)
{
    Console.WriteLine($"- {cachedModel.Alias} ({cachedModel.Id})");
}

// Download the model (the method skips download if already cached)
await model.DownloadAsync(progress =>
{
    Console.Write($"\rDownloading model: {progress:F2}%");
    if (progress >= 100f)
    {
        Console.WriteLine();
    }
});

// Load the model
await model.LoadAsync();

// Get a chat client
var chatClient = await model.GetChatClientAsync();

// Create a chat message
List<ChatMessage> messages = new()
{
    new ChatMessage { Role = "user", Content = "Why is the sky blue?" }
};

var streamingResponse = chatClient.CompleteChatStreamingAsync(messages, ct);
await foreach (var chunk in streamingResponse)
{
    Console.Write(chunk.Choices[0].Message.Content);
    Console.Out.Flush();
}
Console.WriteLine();

// Tidy up - unload the model
await model.UnloadAsync();
```


### Python

The Python SDK is available as a package on PyPI. You can install it using pip:

```bash
pip install foundry-local-sdk
pip install openai
```

> [!TIP]
> We recommend using a virtual environment such as `conda` or `venv` to avoid conflicts with other packages.

Foundry Local provides an OpenAI-compatible API that you can call from any application:

```python
import openai
from foundry_local import FoundryLocalManager

# By using an alias, the most suitable model will be downloaded
# to your end-user's device.
alias = "phi-3.5-mini"

# Create a FoundryLocalManager instance. This will start the Foundry
# Local service if it is not already running and load the specified model.
manager = FoundryLocalManager(alias)

# The remaining code us es the OpenAI Python SDK to interact with the local model.

# Configure the client to use the local Foundry service
client = openai.OpenAI(
    base_url=manager.endpoint,
    api_key=manager.api_key  # API key is not required for local usage
)

# Set the model to use and generate a streaming response
stream = client.chat.completions.create(
    model=manager.get_model_info(alias).id,
    messages=[{"role": "user", "content": "What is the golden ratio?"}],
    stream=True
)

# Print the streaming response
for chunk in stream:
    if chunk.choices[0].delta.content is not None:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

### JavaScript

The JavaScript SDK is available as a package on npm. You can install it using npm:

```bash
npm install foundry-local-sdk
npm install openai
```

```javascript
import { OpenAI } from "openai";
import { FoundryLocalManager } from "foundry-local-sdk";

// By using an alias, the most suitable model will be downloaded
// to your end-user's device.
// TIP: You can find a list of available models by running the
// following command in your terminal: `foundry model list`.
const alias = "phi-3.5-mini";

// Create a FoundryLocalManager instance. This will start the Foundry
// Local service if it is not already running.
const foundryLocalManager = new FoundryLocalManager();

// Initialize the manager with a model. This will download the model
// if it is not already present on the user's device.
const modelInfo = await foundryLocalManager.init(alias);
console.log("Model Info:", modelInfo);

const openai = new OpenAI({
  baseURL: foundryLocalManager.endpoint,
  apiKey: foundryLocalManager.apiKey,
});

async function streamCompletion() {
  const stream = await openai.chat.completions.create({
    model: modelInfo.id,
    messages: [{ role: "user", content: "What is the golden ratio?" }],
    stream: true,
  });

  for await (const chunk of stream) {
    if (chunk.choices[0]?.delta?.content) {
      process.stdout.write(chunk.choices[0].delta.content);
    }
  }
}

streamCompletion();
```

## Manage

This section provides an overview of how to manage Foundry Local, including installation, upgrading, and removing the application.

### Installing

Foundry Local is available for Windows and macOS (Apple silicon only). You can install it using package managers or manually download the installer.

#### Windows

You can install Foundry Local using the following command in a Windows console (PowerShell, cmd, etc.):

```bash
winget install Microsoft.FoundryLocal
```

Alternatively, you can also manually download and install the packages. On [the releases page](https://github.com/microsoft/Foundry-Local/releases)
select a release and expand the Artifacts list. Copy the artifact full URI (for example: `https://github.com/microsoft/Foundry-Local/releases/download/v0.3.9267/FoundryLocal-x64-0.3.9267.43123.msix`)
to use in the below PowerShell steps. Replace `x64` with `arm64` as needed.

```powershell
# Download the package and its dependency
$releaseUri = "https://github.com/microsoft/Foundry-Local/releases/download/v0.3.9267/FoundryLocal-x64-0.3.9267.43123.msix"
Invoke-WebRequest -Method Get -Uri $releaseUri -OutFile .\FoundryLocal.msix
$crtUri = "https://aka.ms/Microsoft.VCLibs.x64.14.00.Desktop.appx"
Invoke-WebRequest -Method Get -Uri $crtUri -OutFile .\VcLibs.appx

# Install the Foundry Local package
Add-AppxPackage .\FoundryLocal.msix -DependencyPath .\VcLibs.appx
```

If you're having problems installing Foundry, please [file an issue](https://github.com/microsoft/foundry-local/issues)
and include logs using one of these methods:

- For WinGet - use `winget install Microsoft.FoundryLocal --logs --verbose` - select the most-recently-dated log file
  and attach it to the issue.
- For `Add-AppxPackage` - immediately after it indicates an error, in an elevated PowerShell instance, use
  `Get-MsixLogs | Out-File MsixLogs.txt` and attach it to the issue.
- Use [Windows Feedback Hub](feedback-hub:) and create a Problem in the "Apps > All other apps" category. Use the
  "Add More Details > Recreate my problem" and re-run the failing commands to collect more data. Once your feedback
  is submitted, use the "Share" option to generate a link and put that into the filed issue.

> [!NOTE]
> Log files may contain information like user names, IP addresses, file paths, etc. Be sure to remove those
> before sharing here.

#### macOS

Install Foundry Local using the following command in your terminal:

```bash
brew install microsoft/foundrylocal/foundrylocal
```

Alternatively, you can also manually download and install the packages by following these steps:

1. Download the latest release from [the releases page](https://github.com/microsoft/Foundry-Local/releases).
1. Unzip the downloaded file.
1. Open a terminal and navigate to the unzipped folder, run the following command to install Foundry Local:

   ```bash
   ./install-foundry.command
   ```

### Upgrading

To upgrade Foundry Local, run the following command in your terminal:

- **Windows**

  ```bash
  winget upgrade --id Microsoft.FoundryLocal
  ```

- **macOS**:
  If you installed Foundry Local using Homebrew, you can upgrade it with the following command:
  ```
  brew upgrade foundrylocal
  ```
  If you installed Foundry Local manually, you'll first need to uninstall the current version using:
  ```bash
  uninstall-foundry
  ```
  Then, follow the [installation instructions](#installing) to install the latest version.

### Uninstalling

To uninstall Foundry Local, run the following command in your terminal:

- **Windows**: You can uninstall Foundry Local using `winget` in a Windows console (PowerShell, cmd, etc.):

  ```bash
  winget uninstall Microsoft.FoundryLocal
  ```

  Alternatively, you can also uninstall Foundry Local by navigating to **Settings > Apps > Apps & features** in Windows, finding "Foundry Local" in the list, and selecting the ellipsis (`...`) followed by **Uninstall**.

- **macOS**: If you installed Foundry Local using Homebrew, you can uninstall it with the following command:
  ```bash
  brew rm foundrylocal
  brew untap microsoft/foundrylocal
  brew cleanup --scrub
  ```
  If you installed Foundry Local manually, you can uninstall it by running the following command in your terminal:
  ```bash
  uninstall-foundry
  ```

## Features & Use Cases

- **On-device inference** - Process sensitive data locally for privacy, reduced latency, and no cloud costs
- **OpenAI-compatible API** - Seamlessly integrate with applications using familiar SDKs
- **High performance** - Optimized execution with ONNX Runtime and hardware acceleration
- **Flexible deployment** - Ideal for edge computing scenarios with limited connectivity
- **Development friendly** - Perfect for prototyping AI features before production deployment
- **Model versatility** - Use pre-compiled models or [convert your own](https://learn.microsoft.com/azure/ai-foundry/foundry-local/how-to/how-to-compile-hugging-face-models?view=foundry-classic&tabs=Bash).

## Reporting Issues

We're actively looking for feedback during this preview phase. Please report issues or suggest improvements in the [GitHub Issues](https://github.com/microsoft/Foundry-Local/issues) section.

## 🎓 Learn

- [Foundry Local Documentation on Microsoft Learn](https://learn.microsoft.com/en-us/azure/ai-foundry/foundry-local/?view=foundry-classic)
- [Troubleshooting guide](https://learn.microsoft.com/azure/ai-foundry/foundry-local/reference/reference-best-practice?view=foundry-classic)

## ⚖️ License

Foundry Local is licensed under the Microsoft Software License Terms. For more details, read the [LICENSE](LICENSE) file.
