# Scenario 02: Windows logon brute force

**Goal:** check whether Wazuh and my own tools detect repeated failed logons.
**Attack (lab only):** command used, from the host to win-srv01.
**Expected events:** 4625 (x8), then 4624.
**What Wazuh showed:** screenshot, rule.id, rule.description, rule.level.
**My tooling:** output of windows-event-analyzer; link to the Sigma rule.
**Observations:** false positives, what was missed, what I would change.