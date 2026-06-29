# WordPress Toolkit

A modular suite of 13 AI agent skills for WordPress development. Covers the full stack: blocks, themes, plugins, REST API, performance, static analysis, WP-CLI ops, Playground, Interactivity API, and more.

## What It Does

- Instantly classifies any WordPress repo (plugin, theme, block theme, full site, core checkout) and routes to the right workflow
- Provides deep procedural guidance for Gutenberg blocks, block themes, plugin architecture, REST endpoints, and the Interactivity API
- Includes deterministic scanner scripts that produce structured JSON reports before any changes are made
- Covers quality/ops: PHPStan setup, backend performance profiling, WP-CLI operations, and WordPress Playground for disposable test environments

## Architecture

```
wordpress-router (entry point)
  |
  +--> wp-project-triage (classifies repo, produces JSON report)
  |
  +--> wp-block-development (Gutenberg blocks)
  +--> wp-interactivity-api (data-wp-* directives, stores)
  +--> wp-block-themes (theme.json, templates, patterns)
  +--> wp-plugin-development (hooks, settings, security)
  +--> wp-rest-api (custom routes, schema, auth)
  +--> wp-abilities-api (wp_register_ability)
  +--> wp-performance (profiling, DB/cache optimization)
  +--> wp-phpstan (static analysis for WP)
  +--> wp-wpcli-and-ops (CLI operations, migrations)
  +--> wp-playground (disposable WP instances)
  +--> wpds (WordPress Design System components/tokens)
```

## Target

- WordPress 6.9+ / PHP 7.2.24+
- Node.js (for scanner scripts)
- WP-CLI (optional, for performance/ops skills)

## Quick Start

Tell your agent:
```
Use wordpress-router to classify this repo and help me build a new block.
```

The router runs the triage script, identifies your project type, and delegates to the right domain skill(s).

## Install

### Hermes
Copy `hermes/software-development/` contents to `~/.hermes/skills/software-development/`

### Claude Code
Copy `claude/.claude/skills/` contents to your project's `.claude/skills/` directory, then register the router in your CLAUDE.md:
```
# wordpress-router
- **wordpress-router** (`~/.claude/skills/wordpress-router/SKILL.md`) - classify WP repos and route to domain skills. Trigger: `/wp`
```

### Codex CLI
Copy `codex/.agents/skills/` contents to `.agents/skills/` in your project (or `~/.agents/skills/` for global).

### OpenClaw
Copy `openclaw/skills/` contents to `.agents/skills/` in your project.

## Skills Included

| Skill | Description |
|-------|-------------|
| `wordpress-router` | Entry point — classifies repo and routes to correct sub-skill |
| `wp-project-triage` | Deterministic repo scanner, produces structured JSON |
| `wp-block-development` | Gutenberg blocks: block.json, save/edit, deprecations, tooling |
| `wp-interactivity-api` | data-wp-* directives, stores, hydration, viewScriptModule |
| `wp-block-themes` | theme.json, templates, patterns, style variations |
| `wp-plugin-development` | Plugin architecture, hooks, security, Settings API |
| `wp-rest-api` | Custom routes, schema validation, auth, fields |
| `wp-abilities-api` | WordPress Abilities API registration and REST exposure |
| `wp-performance` | Backend profiling with WP-CLI, DB/cache/cron optimization |
| `wp-phpstan` | PHPStan config, baselines, WordPress-specific typing |
| `wp-wpcli-and-ops` | WP-CLI operations, search-replace, multisite, automation |
| `wp-playground` | Disposable WP instances, blueprints, version switching |
| `wpds` | WordPress Design System components and tokens |

## What Is Not Included

- WPDS MCP server (the `wpds` skill works best with a separate MCP server providing live component docs — without it, you get the workflow but not the live lookups)
- Production deployment scripts or CI/CD pipelines
- Hosting-specific configuration (WP Engine, Pantheon, etc.)

## License

MIT
