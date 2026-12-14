# Documentation Index

## Start here

- [README](https://github.com/kramlat/LazarusOS/blob/main/README.md): what LazarusOS is and where it is going
- [Getting Started](GETTING_STARTED): tools, build, run, troubleshooting
- [Contributing](CONTRIBUTING): how to help
- [CLAUDE.md](https://github.com/kramlat/LazarusOS/blob/main/CLAUDE.md): working rules for the project, including the build quality gate (the "Beerus Policy")

## How the system is built

- [Finder to ring 3](FINDER_RING3_MIGRATION): moving the Finder from the kernel into a user-mode process
- [Memory Management](MEMORY_MANAGEMENT): the Memory Manager, and why not `malloc`
- [Components](components-README): per-subsystem notes; [status](components-STATUS)
  - [Window Manager](components-WindowManager), [Menu Manager](components-MenuManager), [Event Manager](components-EventManager), [Resource Manager](components-ResourceManager)
  - [Dialog Manager](components-DialogManager-README), [Control Manager](components-ControlManager-README), [Font Manager](components-FontManager-README)
  - [Logging](components-System-Logging)
  - [Compatibility gaps](components-Compatibility-System7_Compatibility_Gaps)

## Planning

- [Refactoring plan](future-REFACTORING_PLAN) and [porting plan](future-PORTING_PLAN): older notes, not the current roadmap. The current roadmap is in the [README](https://github.com/kramlat/LazarusOS/blob/main/README.md).

## History

- [Project Evolution](PROJECT_EVOLUTION): how the project got here
- [Featured In](FEATURED_IN)
- [Archive](https://github.com/kramlat/LazarusOS/blob/main/docs/archive): earlier planning, audit and issue lists (known issues, implementation status, bare-metal notes, quick reference). They describe an earlier state of the project and are kept for reference only.

## Translations

- [Translations](TRANSLATIONS) and [translations/](https://github.com/kramlat/LazarusOS/blob/main/docs/translations): short translated summaries of the README (what it is, status, build, license); the full documentation is English only.

## Layout

```
README.md  CLAUDE.md  LICENSE
docs/        this documentation
efi/         the UEFI loader
include/     public headers
src/         kernel, Toolbox and applications
tests/       user-mode code and test programs
scripts/     build-time tools
resources/   artwork, strings, device trees
```
