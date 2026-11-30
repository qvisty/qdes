# QDES — Q Digital Engineering Standard

**QDES is the open, shared engineering standard for everyone.**
**Version 2.0.0 · MIT · Independent, technology-neutral AI-assisted software engineering**

QDES helps humans and AI agents build reliable software, preserve project knowledge and collaborate effectively. No private repository, paid template, specific language or AI provider is required.

## Start here
Copy this into your development agent:

```text
I want to use QDES. Read https://github.com/qvisty/qdes/ and help me get started.
```

Danish example (the agent can work in Danish):
```text
Jeg vil anvende QDES. Læs https://github.com/qvisty/qdes/ og hjælp mig i gang.
```

Agents: read [START_HERE.md](START_HERE.md) first and follow its routing instructions; the repository URL is sufficient as the entry point.

The agent checks its context, chooses the relevant workflow, asks only necessary questions and uses the available tools. If it cannot read the repository, provide the files or a verified local copy. No automatic permissions are granted.

## Documentation
- [Gateway](START_HERE.md) and [routing](ROUTER.md)
- [Standard](STANDARD.md): correctness, 14 invariants, risk, evidence, quality and learning
- [Standalone bootstrap](STANDALONE_BOOTSTRAP.md) and [templates](templates/README.md)
- [Adoption](ADOPTION.md)
- [Human-AI collaboration: decision cards and step-by-step cards](modules/HUMAN_AI_COLLABORATION.md) and [Living Brain template](templates/LIVING_BRAIN.md)
- [Claude Code](adapters/CLAUDE_CODE.md) and [Codex](adapters/CODEX.md)
- [Practical examples](examples/README.md)
- [Changelog](CHANGELOG.md), [contributing](CONTRIBUTING.md), [MIT license](LICENSE)

English is the source language. Agents must communicate in the user's preferred language and respect existing project documentation conventions. The original Danish documentation remains available at the [pinned Danish revision](https://github.com/qvisty/qdes/tree/5ead70fd1fd7812cd687e7a534a72cb182406d4a). Existing projects retain their adopted revisions; no automatic upgrade. The standard is published; practical cross-agent validation is pending. It does not guarantee software correctness. Use optional project profiles for preferences, tools and licenses without weakening the core standard.
