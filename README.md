# Agent Skills

A curated library of independently installable agent skills. Browse the catalog and install only the skills you need.

## Catalog

| Skill | Purpose | Files |
| --- | --- | --- |
| [orch](skills/orch/SKILL.md) | Supervise agent work, select appropriate models and effort, coordinate verification and handoffs. | [Skill folder](skills/orch/) |

Each skill is self-contained and uses its own relative supporting files. Read the full skill and references before installing. No external tools, subscriptions, or agent providers are installed automatically.

## Ask ChatGPT or Codex to review and install selectively

Give your assistant access to this repository, then paste:

> Review the README and skills catalog in this repository. Explain what each available skill does, its requirements, and any relevant limitations. Let me choose which skills to install. Download only the selected skill folders with all of their supporting files. Do not install anything until I approve the selection. Use the installation method supported by my ChatGPT or Codex environment and verify the selected skill is available.

For a private repository, the recipient must have GitHub access and authorize their assistant's GitHub connection if using one.

## Install an individual skill

For Codex, clone/download this repository, then copy the desired folder (including supporting files) into the user or project skills directory. For example, from the repository root on macOS or Linux, if no existing skill named orch is installed:

```sh
mkdir -p ~/.agents/skills
cp -R skills/orch ~/.agents/skills/
```

Start a new Codex session and invoke `$orch` on a task. Review any existing installed version before replacing it.

For eligible ChatGPT accounts, use Plugins → Skills → Add → Upload from your computer with the selected skill and its supporting files, following the available upload interface. The upload may be scanned. GitHub access alone does not install a skill in ChatGPT. Some features in orch require local tools or agent dispatch capabilities that may not be available in every ChatGPT surface.

Official references: [ChatGPT skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [Codex skills](https://developers.openai.com/codex/skills/).

## Repository structure

Add additional independently installable skills under `skills/<skill-name>/`, each containing `SKILL.md` and any referenced resources. Update this catalog whenever a skill is added.

This repository contains shareable instructions only, not private projects, client files, secrets, or project-specific lesson logs.
