# Claude toolkit

My favorite Claude skills, plugins, setups and guides. I keep this list current as things change.

## Skills

Skills are folders of instructions Claude loads when a task needs them. [What skills are](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) · [Using skills in Claude Code](https://code.claude.com/docs/en/skills)

From [anthropics/skills](https://github.com/anthropics/skills) (`/plugin marketplace add anthropics/skills`):

- **skill-creator**: writes and tests new skills with you
- **docx, xlsx, pptx, pdf**: reads and makes real Office and PDF files
- **frontend-design**: UI work that doesn't look generic
- **mcp-builder**: guides you through building an MCP server
- **webapp-testing**: drives a local web app with Playwright to check changes
- **doc-coauthoring**: a structured way to write docs together

## Plugins

From the official marketplace, [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official). Install with `/plugin install <name>@claude-plugins-official`. [Plugin docs](https://code.claude.com/docs/en/plugins)

- **claude-code-setup**: looks at a codebase and recommends hooks, skills, MCP servers and subagents
- **claude-md-management**: audits and updates CLAUDE.md files
- **feature-dev**: explore, design and review workflow for new features
- **code-review** and **pr-review-toolkit**: multi-agent PR review
- **commit-commands**: commit, push and open PRs from slash commands
- **security-guidance**: flags common vulnerabilities in generated code
- **hookify**: turns "don't do that again" into a hook
- **plugin-dev**: toolkit for building your own plugins

## Setups

- [CLAUDE.md and memory](https://code.claude.com/docs/en/memory): project rules Claude reads every session
- [Hooks](https://code.claude.com/docs/en/hooks): run your own checks before or after Claude acts
- [Subagents](https://code.claude.com/docs/en/sub-agents): focused helpers with their own context and tools
- [MCP](https://code.claude.com/docs/en/mcp): connect Claude to your tools and data ([reference servers](https://github.com/modelcontextprotocol/servers))
- [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web): run sessions in the cloud
- [GitHub Actions](https://code.claude.com/docs/en/github-actions): Claude in PRs and issues ([claude-code-action](https://github.com/anthropics/claude-code-action))

## Guides

- [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks): runnable notebooks for the API
- [Anthropic courses](https://github.com/anthropics/courses): prompt engineering and tool use
- [Claude Developer Platform docs](https://platform.claude.com/docs/en/home)

---

<sub>Worker for the [bzybiz](https://github.com/bzybiz) org.</sub>
