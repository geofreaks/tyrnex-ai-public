# Features and walkthroughs

[Install and prepare the runtime](INSTALL.md) · [Defensive Tools](../DEFENSIVE_TOOLS.md)

| Area | What to use it for | Boundary |
| --- | --- | --- |
| Discover and Findings | Review authorized asset and service evidence and prioritize findings | Coverage varies by profile, tool readiness, and scope. `Not assessed` is not a clean result. |
| Validation Center and Remediate | Compare saved evidence before and after a change, then document the verdict | The standalone ZIP cannot run an assessment or change the source database. |
| Cyber Triage and Host Exam | Review saved logs, capture artifacts, configuration exports, and host evidence | Report what was supplied, not what wasn't observed. Preserve original evidence. |
| Timeline, Topology, and Reports | Correlate case events, visualize relationships, and export the review | Graph and time correlations are evidence context, not proof of attacker activity. Review exports before sharing. |
| Defensive Tools and Threat Intel | Check local reference data and optionally review public exposure information | Check opt-in status before any online lookup. Offline analysis uses local files or already available references. |
| Schedules | Run supported HTTP/TLS configuration or local Windows posture policies from the dashboard | Schedules require explicit setup and authorization. Pause them before a no-assessment smoke test on an existing database. |

## Saved-evidence remediation review without scans

1. Close the full dashboard. Keep the case database with its original case artifact folder, and extract the [standalone Validation Center](../downloads/UniThorn-Validation-Center.zip).
2. Open `Start Validation Center.cmd`, select the database and case, then choose a baseline finding and later assessment that cover the same scope.
3. Select **Retest saved evidence** for the chosen pair. **Retest latest pair** chooses the newest assessment and its preceding matching finding; it does not reuse a prior successful result.
4. Review outcome, artifact integrity, and coverage. Missing or changed evidence can make a result inconclusive. Expected detection context does not prove that a sensor emitted an alert.
5. Export the Markdown comparison. This is a review of collected evidence, not a new scan or proof of exploitability.

## Offline evidence intake and reporting

Use a prepared runtime with a test case and a synthetic or sanitized file. Import the file in Cyber Triage, verify the selected source and context, then open its report or timeline. Compare the exported report with the case view and check that no secrets or unrelated records are included before sharing. See [troubleshooting](TROUBLESHOOTING.md) if the evidence path, tool or report is unavailable.
