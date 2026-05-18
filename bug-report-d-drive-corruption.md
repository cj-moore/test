# Bug Report: D: Drive Recurring "Scanning and Repairing" on Boot

**Date:** 2026-05-18
**System:** Windows 11 Pro 25H2 (Build 26200)
**Drive:** Samsung SSD 870 QVO 4TB (Serial: S5VYNG0R402056F) — assigned D:
**Interface:** SATA/600 via Standard SATA AHCI Controller

---

## Problem

On nearly every boot, Windows displayed "Scanning and repairing drive D:" before reaching the desktop, causing slow boot times and user concern about data loss.

---

## Root Cause

**3,212,342 SATA CRC transmission errors (S.M.A.R.T. attribute C7)** caused by a faulty or loose SATA cable/connection between the Samsung 870 QVO and the motherboard.

Each CRC error represents a moment where data written to the drive was silently corrupted in transit. Over time these errors accumulated into severe NTFS filesystem metadata damage, which caused Windows to set the dirty bit on the volume and trigger autocheck (chkdsk) on every boot.

The drive's internal health was unaffected: 0 reallocated sectors, 0 bad blocks, 0 uncorrectable errors, wear level 17/100.

---

## Timeline

1. SATA cable/connection degraded → CRC errors began accumulating
2. Silent write corruption damaged NTFS metadata (MFT and directory structures)
3. Windows set dirty bit on D: → triggered boot-time "Scanning and repairing"
4. Filesystem eventually became unmountable (RAW/Unknown partition type in Windows)
5. Interrupted chkdsk run worsened the metadata damage
6. diskpart `delete partition override` failed with "fatal device hardware error" — writes rejected due to ongoing CRC errors
7. CrystalDiskInfo revealed CRC Error Count of 3,212,342 — confirmed interface fault

---

## Fix Applied

1. Reseated SATA data and power connectors on the Samsung 870 QVO 4TB
2. Ran `diskpart` to clean and reformat the drive:
   - `clean` — wiped partition table
   - `convert gpt` — initialized as GPT
   - `create partition primary` — created single partition
   - `format fs=ntfs label="EVO 4TB" quick` — formatted NTFS
   - `assign letter=D` — restored drive letter
3. Confirmed `fsutil dirty query D:` returns "Volume - D: is NOT Dirty"

---

## Verification

- `Get-Volume` shows D: as NTFS, Healthy, 4.0 TB
- `fsutil dirty query D:` — NOT Dirty
- Drive letter D: restored and accessible

---

## Follow-up Action Required

Monitor **CRC Error Count (C7)** in CrystalDiskInfo after 1–2 weeks of normal use. The current baseline is **3,212,342**.

- If the count stays flat → reseat fixed the issue permanently
- If the count climbs → move the drive to a different SATA port on the motherboard

---

## Affected Components

| Component | Status |
|---|---|
| Samsung SSD 870 QVO 4TB (drive hardware) | Healthy — not at fault |
| SATA data cable | Suspected faulty — reseated |
| NTFS filesystem on D: | Destroyed and rebuilt |
| Data on D: | Lost — drive was reformatted |
