# Agent Skills

A curated library of independently installable agent skills. Browse the catalog and install only the skills you need.

## Catalog

| Skill | Purpose | Source |
| --- | --- | --- |
| [orch](skills/orch/SKILL.md) | Agent supervision, routing, verification and handoffs | Bundled |
| [marloo-ui-ux](skills/marloo-ui-ux/SKILL.md) | UI/UX review, improvement and responsive verification | Bundled |
| [design-exploration](skills/design-exploration/SKILL.md) | Alternative design directions and isolated previews | Bundled |
| [21st](skills/21st/SKILL.md) | Discover compatible UI components | Bundled |
| [hallmark](https://github.com/nutlope/hallmark/tree/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/skills/hallmark) | Design and review distinct web interfaces | Upstream, MIT |
| [astryx](skills/astryx/SKILL.md) | Astryx design system for explicitly selected projects | Bundled adaptation, MIT |
| [hairline-create](skills/hairline-create/SKILL.md) | Create interactive isometric line illustrations | Bundled, MIT |
| [hairline-adopt](skills/hairline-adopt/SKILL.md) | Reimagine an SVG as a Hairline figure; also requires hairline-create | Bundled, MIT |
| [unslop](https://github.com/heydamir/unslop/tree/896748a3220f50b16070b065941d9abba9e9b4f3/skills/unslop) | Refine generic-looking interfaces | Upstream, CC BY 4.0 |

The seven bundled skill folders contain their supporting files. Hallmark and Unslop are linked to pinned upstream folders so all original scripts, images and license notices can be downloaded intact. Unslop is by Damir Sokolovsky ([@heydamir](https://github.com/heydamir)); preserve attribution. See [SOURCES.json](SOURCES.json) for pinned provenance.

## Ask ChatGPT or Codex to review and install selectively

Give your assistant access to this repository, then paste:

> Review the README and skills catalog in this repository. Explain what each available skill does, its requirements, and any relevant limitations. Let me choose which skills to install. Download only the selected skill folders with all of their supporting files. Do not install anything until I approve the selection. Use the installation method supported by my ChatGPT or Codex environment and verify the selected skill is available.

This catalog is public. The assistant may need web or GitHub access to obtain the files. No GitHub collaborator invitation is required.

## Install an individual skill

For Codex, clone/download this repository, then copy the desired folder (including supporting files) into the user or project skills directory. For example, from the repository root on macOS or Linux, if no existing skill named orch is installed:

```sh
mkdir -p ~/.agents/skills
cp -R skills/orch ~/.agents/skills/
```

Start a new Codex session and invoke `$orch` on a task. Review any existing installed version before replacing it.

For upstream skills, download the full linked folder from its exact pinned revision, not just SKILL.md. For Codex, the skill installer can be pointed at either pinned upstream URL in the catalog. Do not silently switch to the latest revision.

Runtime notes: Hallmark and Unslop may need browser and/or image tooling for particular workflows; Unslop's story renderer needs Playwright and FFmpeg. Astryx requires its separately installed CLI for component workflows. Hairline needs Node.js for its scripts and may require its upstream package, Playwright and a Chromium/Chrome browser for validation/inspection. These are not installed automatically by copying a skill; check actual host capabilities, follow the skill's own documentation and obtain permission for any required installations or paid services. Marloo Portal is optional and needs its own authorized connection. Component licenses and service terms must be reviewed separately.

For eligible ChatGPT accounts, use Plugins → Skills → Add → Upload from your computer with the selected skill and its supporting files, following the available upload interface. The upload may be scanned. GitHub access alone does not install a skill in ChatGPT. Some features in orch require local tools or agent dispatch capabilities that may not be available in every ChatGPT surface.

Official references: [ChatGPT skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [Codex skills](https://developers.openai.com/codex/skills/).

## Repository structure

Add additional independently installable skills under `skills/<skill-name>/`, each containing `SKILL.md` and any referenced resources. Update this catalog whenever a skill is added.

This repository contains shareable instructions only, not private projects, client files, secrets, or project-specific lesson logs.
