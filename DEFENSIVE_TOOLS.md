# Defensive Tools update

Available in the updated private/source edition. The protected runtime ZIP
currently hosted here is unchanged and does not contain this update.

- CyberChef runs on the dashboard PC from a verified local bundle, with no
  automatic transfer of case evidence.
- SpiderFoot and BBOT exports can be imported offline as attributed observations.
- CloudFox AWS inventory is import-only and does not require cloud credentials.
- Sherlock supports offline CSV import. The separate online check is optional
  and requires approval for an organization-owned handle.
- Import-only reports mark risk as **Not assessed** and give evidence-specific
  follow-up. Imported observations are not counted as vulnerability findings.

Release qualification: 90 checks passed on the offline defensive gate. The
gate covered local browser operation, imports, case isolation, report integrity
and exports, and a simulated Sherlock lookup. It did not run live scans.
