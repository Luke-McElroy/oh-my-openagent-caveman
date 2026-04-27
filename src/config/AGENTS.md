# src/config/ — Zod v4 Schema System

**Generated:** 2026-04-18

## OVERVIEW

32 schema files composing `OhMyOpenCodeConfigSchema`. Zod v4 validation with `safeParse()`. Optional fields use plugin defaults.

## SCHEMA TREE

```
config/schema/
├── oh-my-opencode-config.ts    # ROOT: OhMyOpenCodeConfigSchema
├── agent-names.ts              # BuiltinAgentNameSchema (11), OverridableAgentNameSchema (14)
├── agent-overrides.ts          # AgentOverrideConfigSchema (21 fields per agent)
├── categories.ts               # 8 built-in + custom categories
├── hooks.ts                    # HookNameSchema (48 hooks)
├── skills.ts                   # SkillsConfigSchema
├── commands.ts                 # BuiltinCommandNameSchema
├── experimental.ts             # Feature flags
├── sisyphus.ts                 # SisyphusConfigSchema
├── sisyphus-agent.ts           # SisyphusAgentConfigSchema
├── ralph-loop.ts               # RalphLoopConfigSchema
├── tmux.ts                     # TmuxConfigSchema + TmuxLayoutSchema
├── websearch.ts                # provider: "exa" | "tavily"
├── claude-code.ts              # CC compatibility
├── comment-checker.ts          # AI comment detection
├── notification.ts             # OS notifications
├── git-master.ts               # commit_footer config
├── browser-automation.ts       # provider config
├── background-task.ts          # Concurrency limits
├── fallback-models.ts          # FallbackModelsConfigSchema
├── runtime-fallback.ts         # RuntimeFallbackConfigSchema
├── babysitting.ts              # Unstable agent monitoring
├── dynamic-context-pruning.ts  # Context pruning
├── start-work.ts              # StartWorkConfigSchema
├── openclaw.ts                # OpenClaw integration
├── git-env-prefix.ts          # Git environment prefix
├── model-capabilities.ts      # Model capabilities
└── internal/permission.ts      # AgentPermissionSchema
```

## ROOT SCHEMA FIELDS (32)

`$schema`, `new_task_system_enabled`, `default_run_agent`, `disabled_mcps`, `disabled_agents`, `disabled_skills`, `disabled_hooks`, `disabled_commands`, `disabled_tools`, `hashline_edit`, `agents`, `categories`, `claude_code`, `sisyphus_agent`, `comment_checker`, `experimental`, `auto_update`, `skills`, `ralph_loop`, `background_task`, `notification`, `babysitting`, `git_master`, `browser_automation_engine`, `websearch`, `tmux`, `sisyphus`, `start_work`, `_migrations`, `model_fallback`, `model_capabilities`, `openclaw`, `mcp_env_allowlist`

## AGENT OVERRIDE FIELDS (21)

`model`, `variant`, `category`, `skills`, `temperature`, `top_p`, `prompt`, `prompt_append`, `tools`, `disable`, `description`, `mode`, `color`, `permission`, `maxTokens`, `thinking`, `reasoningEffort`, `textVerbosity`, `providerOptions`

## HOW TO ADD CONFIG

1. Create `src/config/schema/{name}.ts` with Zod schema
2. Add field to `oh-my-opencode-config.ts` root schema
3. Reference via `z.infer<typeof YourSchema>`
4. Access via `pluginConfig.{name}`
