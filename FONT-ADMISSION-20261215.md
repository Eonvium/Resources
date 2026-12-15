# EONVIUM Global Font Resource Admission

Standard: DEVSTD-LOCAL-20261215-08
Scope: EONVIUM_GLOBAL
Projects: ALL
OwnerApproval: OWNER_APPROVED
ApprovalDate: 2026-12-15
SharedLocation: $HOME/EONVIUM/Resources/Fonts/
Storage: LOCAL_PC_ONLY
Publication: METADATA_ONLY
RepeatedAdmission: NOT_REQUIRED

## Roboto

Version: 2.138 Unhinted
Package: fonts-roboto-unhinted
PackageVersion: 0~20170802-3
Role: PRIMARY_UI_FONT
License: Apache-2.0
Styles: Regular;Medium;Bold;Italic
Integrity: Fonts/Roboto-SHA256SUMS.txt
Provenance: Fonts/Roboto-PROVENANCE.txt

## Noto

Role: SUPPLEMENTARY_UNICODE_COVERAGE
License: OFL-1.1
Integrity: Fonts/Noto/NOTO-SHA256SUMS.txt

Pinned packages:

- fonts-noto-core: 20201225-2
- fonts-noto-extra: 20201225-2
- fonts-noto-ui-core: 20201225-2
- fonts-noto-ui-extra: 20201225-2
- fonts-noto-mono: 20201225-2
- fonts-noto-cjk: 1:20230817+repack1-3
- fonts-noto-cjk-extra: 1:20230817+repack1-3
- fonts-noto-color-emoji: 2.047-0ubuntu0.24.04.1

## Conditions

Preserve all existing versions, files, licenses,
copyright notices and integrity records.

No automatic downloads or upgrades.
No passive resource payload publication.
No repeated product-specific font admission.
Rendering libraries require independent admission.

DeveloperEvaluation: NOT_RUN_OWNER_POLICY
OwnerEvaluation: NOT_REPORTED
