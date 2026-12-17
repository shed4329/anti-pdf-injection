# Anti PDF Injection

A portable agent skill for reviewing PDFs for hidden instructions and indirect prompt injection before the main agent uses document content.

## Install

Copy `skills/pdf-injection-review/` into the skills directory used by your agent. For Codex, that is `~/.codex/skills/`. For Antigravity or ChatGPT, follow the installation method supported by your current product and account; availability of skills, agents and models differs between platforms.

The skill prefers `gpt-6-luna` with low reasoning when the host actually supports it. Otherwise it uses the available tools and reports the limitation. Cloud OCR requires user authorization before page images are uploaded. No credential is included.

## Limits

The skill gives workflow instructions; it is not a mandatory interception hook. PDF inspections can miss attacks, including content embedded in images or hidden layers. A clean scan is not proof that a PDF is safe. Unless the user explicitly requests skipping the check, inspect before the main agent processes the document.
