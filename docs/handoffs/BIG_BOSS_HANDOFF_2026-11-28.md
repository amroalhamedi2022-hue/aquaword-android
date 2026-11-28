# AquaWord — Big Boss handoff

Snapshot: 2026-11-28. Documentation only; README/open PR metadata reviewed, not full code audit or fresh CI/device certification.

## Product and constraints
Offline Android native document editor using Collabora/LibreOfficeKit, not legacy WebView. Real native APK editing not confirmed by main README.

## Observed development checkpoint
PR #7 956cbf77a9cbd4c56c08de3a80da7e8a47570fa4 (SAF recovery/FileProvider).

## Authoritative plans and evidence
README.md; PR #7; existing native overlay and acceptance harness.

## Execution sequence and acceptance
1. Restore reproducible native dependency/build path; pin Collabora and license notices. 2. Validate SAF read-only grants, recovery copies, writeback failures, restore-as-new. 3. Real DOCX/ODT/RTF round-trip incl Arabic RTL, tables, images, styles, review and PDF export. 4. Test tablet/phone and neutral page with glass toolbars; never label desktop tests native acceptance.

## Build and test
Use branch-specific native CI; run full LibreOffice round-trip and Android emulator acceptance harness; no release before installed editing passes.

## Resume procedure
Read AGENTS.md if present, original plans, current default branch, open PR heads/base/ancestry, exact SHA Actions and artifacts; compare against this snapshot. Choose the newest compatible cumulative implementation, never overwrite newer changes. Record completed / remaining / blocked with exact commit and test evidence. Work in substantial nonduplicate batches; build at meaningful milestones, not each change. Before publishing, check package/version/signing continuity, licenses, offline/privacy policy and real-device acceptance where applicable. Do not infer completion from PR title or CI alone.

## Private handoff boundary
Owner-only material (keys, passwords, private data, ROMs, personal documents, original restricted assets) stays outside GitHub in access-restricted owner storage. Consult the private Big Boss Drive register. No secret values or private links are included here. If missing, record blocker; do not generate replacement keys for installed apps.

## Cross-project law
A lot of work to reach our goal as perfect as possible and as masterpiece as possible at best time. Master functionality in a masterpiece app. Evidence over claims; optimize time/cost; no duplicated work.
