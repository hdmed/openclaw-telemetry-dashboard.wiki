# Installation

> 🇫🇷 Version française · 🇬🇧 [English](#english)

## FR

### Prerequis
Windows 10/11 + PowerShell 5.1+ · Navigateur · OpenClaw installe (recommande) · Node.js 18+

### Etapes
1. `git clone https://github.com/hdmed/openclaw-telemetry-dashboard.git`
2. `cd openclaw-telemetry-dashboard`
3. `powershell -File scripts\install.ps1` (menu interactif : mode de rafraichissement)
4. `powershell -File tests\smoke-test.ps1` (11 PASS attendus)
5. Double-cliquer `openclaw-tdb\collect.bat`

### Modes de rafraichissement
| Mode | Declencheur | Tokens LLM |
|---|---|---|
| manual (defaut) | double-clic collect.bat | 0 |
| taskScheduler | Planificateur Windows | 0 |
| openclawCron | cron OpenClaw (peut viser Ollama local) | ~24k/cycle |

Changement a chaud : `scripts\configure.ps1 -Mode <manual|taskScheduler|openclawCron>`

## EN

### Requirements
Windows 10/11 + PowerShell 5.1+ · Browser · OpenClaw installed (recommended) · Node.js 18+

### Steps
1. `git clone https://github.com/hdmed/openclaw-telemetry-dashboard.git`
2. `cd openclaw-telemetry-dashboard`
3. `powershell -File scripts\install.ps1` (interactive menu: refresh mode)
4. `powershell -File tests\smoke-test.ps1` (11 PASS expected)
5. Double-click `openclaw-tdb\collect.bat`

### Refresh modes
| Mode | Trigger | LLM tokens |
|---|---|---|
| manual (default) | double-click collect.bat | 0 |
| taskScheduler | Windows Task Scheduler | 0 |
| openclawCron | OpenClaw cron (can target local Ollama) | ~24k/cycle |

Hot-switch: `scripts\configure.ps1 -Mode <manual|taskScheduler|openclawCron>`