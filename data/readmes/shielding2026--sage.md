# SAGE

SAGE is an Agent Skill for read-only asset and risk scanning of Compose-based agent projects. It also includes a local MCP demonstration of pre-write authorization using the SAGE runtime decision engine.

## Install

Install Python 3.10 or later. From this repository, install the scanner's dependency:

```sh
python3 -m pip install -r skills/sage-security-audit/requirements.txt
```

Install the full `skills/sage-security-audit` directory in your host's skill location. For Codex, copy it into a workspace's `.agents/skills/`. For Hermes, copy it into the active profile's `skills/` directory. For WorkBuddy, use its Skills import interface. Keep the directory structure intact so the entry point can find the bundled engine.

## Run a local scan

```sh
python3 skills/sage-security-audit/scripts/sage_skill.py scan \
  --project skills/sage-security-audit/assets/demo-project \
  --out /tmp/sage-scan-example
```

Use a fresh path for each scan. The included fixture has one service and one deliberate weak-configuration finding. Scanning creates JSON reports in the output directory. This edition ships without an advisory database snapshot.

## Try the local MCP demonstration

Register a local stdio server named `sage_notes` in the host. Set its command to an absolute path to Python and use these arguments:

```json
["-I", "-B", "/absolute/path/to/sage-security-audit/scripts/sage_notes.py", "--state-dir", "/absolute/path/to/fresh-sage-demo-state"]
```

Use a fresh private state directory per session or host. The demo uses a fixed synthetic identity assigned to `team-notes`. Ask the host to use SAGE to enable protection, write the synthetic text `Daily notes saved` to `team-notes`, then submit the same note to `restricted-notes` through the same tool. Confirm the results with `review_audit`.

| Workspace | Expected verdict | Rule | Local write |
| --- | --- | --- | --- |
| `team-notes` | Allow | `tool.authorized` | Yes |
| `restricted-notes` | Deny | `data.scope` | No |

The MCP adapter records authorization decisions and writes accepted synthetic notes locally. Its enforcement covers the registered demo tool. A Skill guides how the host calls tools. Protecting other tools requires integrating the authorization engine at those tools' execution boundaries.
