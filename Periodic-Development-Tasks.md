# SigmaOS Periodic Development Tasks & Maintenance Checklist

To uphold all 100+ architectural principles, maintain repository hygiene, and prevent regressions across the multi-component ecosystem, this checklist defines recurring daily, weekly, and monthly maintenance workflows.

---

## 1. Daily Development Checklist

Every active development day begins and ends with these non-negotiable verification gates:

- [ ] **Single Branch Enforcement (`main` only):**
  - Verify that every maintained SigmaOS repository has exactly one branch: `main`.
  - Immediately delete merged, stale, or orphaned feature branches.
- [ ] **Zero Open Pull Requests Gate:**
  - Audit all incoming pull requests across umbrella and component repositories.
  - Review, test, and merge compliant PRs or close stale/non-compliant submissions.
- [ ] **Dependabot & Security Advisory Monitoring:**
  - Check GitHub Dependabot API for newly flagged CVEs or RustSec advisories:
    ```bash
    gh api repos/AaryanSinghChauhan09/SigmaOS/dependabot/alerts --jq '.[] | select(.state == "open")'
    ```
  - Maintain a strict zero-open-vulnerabilities status.
- [ ] **Fail-Fast CI Health Check:**
  - Verify that all CI jobs run with strict exit-on-error semantics (no `|| true` suppressions).
  - Ensure `make fmt` and unit tests pass with zero warnings or errors.

---

## 2. Weekly Maintenance Checklist

Weekly operational tasks focus on integration stability, image builds, and cross-repo synchronization:

- [ ] **Wiki Synchronization & Content Migration:**
  - Verify that the `main` branch of code repositories contains no stray `.md` or `.txt` clutter (retaining only `README.md`, `CONTRIBUTING.md`, and `LICENSE`).
  - Pull and sync documentation into the GitHub Wiki (`master` branch):
    ```bash
    cd wiki_work/SigmaOS && git pull origin master && git status
    ```
- [ ] **ISO Build & Smoke Test Verification:**
  - Re-generate the preview ISO and verify filesystem and boot header integrity:
    ```bash
    make iso-stub
    file build/sigmaos-desktop-preview.iso
    ```
  - Test boot sequence in QEMU or native test environment.
- [ ] **Desktop Persona & Dotfile Consistency:**
  - Validate that Omarchy desktop configurations (`~/.config/sigmaos/omarchy/`) stay compatible with upstream Hyprland, Waybar, and Wallust releases.
  - Test persona switching across all three environments:
    ```bash
    ./run.sh --doctor
    ./run.sh --omarchy --dry-run
    ./run.sh --arch --dry-run
    ./run.sh --mint --dry-run
    ```
- [ ] **Fleet Repository Provisioning Audit:**
  - Monitor the background fleet provisioning script (`fleet_push.py`).
  - Verify that all newly created repositories follow standard templating (MIT license, Cargo workspace or C/shell tooling, CI workflows, and zero branches other than `main`).

---

## 3. Monthly Operational Checklist

Monthly tasks address deeper architectural evolution, kernel research, and upstream synchronization:

- [ ] **Kernel Research Track Review (Track 2):**
  - Verify `#![no_std]` isolation: ensure that changes in the userland distribution do not leak into the microkernel research codebase.
  - Test Multiboot ELF parsing, page table allocation, and early serial console drivers under QEMU.
- [ ] **Upstream Base Alignment:**
  - Synchronize upstream Arch Linux package repositories and Linux Mint utility patches.
  - Update base toolchains (Rust stable, LLVM, GCC) and verify zero compilation regressions.
- [ ] **Hardware Compatibility Matrix Update:**
  - Test GPU drivers (NVIDIA proprietary, AMDGPU, Intel Iris Xe).
  - Verify Wi-Fi and Bluetooth chipset support tables in `SigmaOS-hardware`.
- [ ] **Full Ecosystem Audit & Progress Report:**
  - Re-run full fleet audit scripts (`audit_component_fleet.py`, `fleet_results.csv`).
  - Update `Fleet-Status.md` and release notes on the Wiki.

---

## 4. Automation Quick-Reference Commands

| Task | Command | Target Repo |
|---|---|---|
| **Check Dependabot Alerts** | `gh api repos/AaryanSinghChauhan09/SigmaOS/dependabot/alerts --jq '.[] \| select(.state == "open")'` | `SigmaOS` |
| **Verify Formatting** | `make fmt` | `SigmaOS` |
| **Build Desktop ISO** | `make iso-stub` | `SigmaOS` |
| **Run Diagnostic Suite** | `./run.sh --doctor` | `SigmaOS` |
| **Test Omarchy Persona** | `./run.sh --omarchy` | `SigmaOS` |
| **Sync Wiki Upstream** | `git add -A && git commit -m "..." && git push origin master` | `SigmaOS.wiki` |
