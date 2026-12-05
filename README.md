# Bonsai for Blender: In Practice · example files

Example files for the book *Bonsai for Blender: In Practice* by Chad Josewski: the reference projects' checkpoint models, drawings, sheets and schedules, one download per chapter.

## Downloading

Each book version has a [release](../../releases). In a release:

| File | What it is |
| --- | --- |
| `kmu-26-drawings.zip` | One chapter's files: `start/` is the model as the chapter begins, `finished/` the result and the files the chapter uses, in their folders |
| `26-drawings.ifc` | A single checkpoint model, as linked from the chapter |
| `kmu-complete.zip` | Every checkpoint and file for the KMU project |
| `index.json` | Every package with its size and SHA-256 checksum |

`v2-preview` is a rolling pre-release that follows the book while it's being written. Once the book is published, each edition gets a fixed release (`v2.0.0`, …) whose files never change, so links in a printed copy keep working.

The files are pinned to **Bonsai 0.9.0post1** on **Blender 5.2**. Open IFC files with *File › Open IFC Project* in Bonsai.

## Projects

- **KMU office, Karlsruhe:** the small office and shop building of the Core tier.
- **Rheinhafen Quarter, Karlsruhe:** the mixed-use block and market hall of the Intermediate and Advanced tiers (added as its models are built).

## How the files are made

Every checkpoint is rebuilt by script from an empty project and checked against the book's chapters before release; the build scripts live with the book's source. Please report a problem with a file in this repository's [issues](../../issues).

## Licence

The example files are licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/) (CC BY-NC-SA 4.0), the same as the book's text. See [`LICENSE.md`](LICENSE.md).
