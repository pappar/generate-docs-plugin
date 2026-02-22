# generate-docs

A Claude Code plugin that generates High-Level Design (HLD) and Low-Level Design (LLD) documentation for any feature or system before code is written.

## What it does

When you run `/generate-docs <feature description>`, the plugin:

1. **Phase 1 — HLD**: Creates a high-level design document with architecture diagrams, component overviews, data flows, security considerations, and scalability notes
2. **Phase 2 — LLD**: After HLD approval, creates detailed low-level design documents for each component with class diagrams, method signatures, sequence diagrams, and usage examples

All diagrams use Mermaid syntax. Each phase requires user approval before proceeding.

## Installation

### From GitHub

```bash
/plugin marketplace add pappar/generate-docs-plugin
/plugin install generate-docs@pappar-generate-docs-plugin
```

### Local testing

```bash
claude --plugin-dir ./generate-docs-plugin
```

## Usage

```
/generate-docs user authentication service
/generate-docs payment gateway integration
/generate-docs real-time notifications
```

## Output structure

```
docs/
├── hld/
│   ├── index.md
│   └── <feature-name>.md
└── lld/
    ├── index.md
    ├── packages.md
    ├── controllers/
    ├── services/
    ├── models/
    ├── security/
    └── config/
```

## License

MIT
