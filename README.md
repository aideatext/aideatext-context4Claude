# conText for Claude

![conText icon](icon.png)

Claude plugin for **conText**, the Socratic tutor by [AIdeaText](https://context.aideatext.ai).

You share your own material (notes, a PDF, a text, a diagram, or a photo of an everyday object)
and Claude talks it through with you one question at a time, without doing the work for you. As the
conversation goes on, it builds a graph of ideas that tells apart three origins:

| Color | Origin | Meaning |
|---|---|---|
| Slate gray `#4e5a68` | `material` | It was in what you shared |
| **Blue** `#0b7ec5` | `persona` | **You thought of it** |
| Red `#ae0025` | `tutor` | The tutor brought it in |

Ask for "my graph" to see it, or "my connections" to see only what you came up with.

## Who it's for

By default, **adults (18 or older) at any educational level**: undergraduate and graduate students,
teachers, researchers, professionals, and self-learners. The tutor adapts its language for a minor
only when the person says so explicitly.

## Contents

- The plugin manifest, in the `.claude-plugin` folder.
- [The tutor-socratico skill](skills/tutor-socratico/SKILL.md): the conText method as a skill.
- The plugin icon, shown at the top of this page.

## What it runs, sends and stores

Nothing outside the conversation. The plugin is a single skill made of instructions: it has no
commands, hooks, scripts, MCP servers or executables, it makes no network requests, and it does not
read, write or keep any file or personal data. The graph of ideas lives only in the conversation,
and Claude draws it as a Mermaid diagram when you ask for it.

The conText web app lives in its own repository and is deployed at https://context.aideatext.ai.

## How to add it

Find **conText · Tutor socrático** in the plugin directory in Claude and add it from there. Then
share your material and ask Claude to help you think it through.

## License

Apache 2.0. See [LICENSE](LICENSE).
