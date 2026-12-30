# Hot Updater Skills

Install the Hot Updater agent skill with `npx skills`:

```sh
npx skills@latest add hot-updater/skills
```

The skill source lives at [`skills/hot-updater/SKILL.md`](skills/hot-updater/SKILL.md).

Then ask your agent:

```text
$hot-updater Set up infrastructure for this project.
```

The agent discovers your app and existing configuration, creates missing projects
and resources, and applies the generated deployment templates through available
MCP, CLI, API, or browser tools. You can leave the provider unspecified: the
agent checks existing configuration and asks you to choose if it cannot determine
one. It asks only for other unresolved choices or access, verifies remote state,
and resumes unfinished steps after a failure.
Cloudflare, Supabase, AWS, Firebase, Vercel, and Azure are supported by the
infrastructure workflow.

Authenticate through the provider or save credentials directly in a local ignored
file; do not paste tokens, passwords or private keys into the conversation.
The generated environment guide explains each variable's purpose, conditions and
source so optional fields do not become unnecessary onboarding questions.

To upgrade an existing server:

```text
$hot-updater Upgrade this project's existing server infrastructure.
```

The agent runs doctor, which only reports, and follows the upgrade it names. A
server `hot-updater init` deployed upgrades by replaying init with its saved
inputs. For a server an agent scaffold keeps, the agent reads the CLI's
versioned release files in order, including intermediate releases, applies
pending changes, and uses doctor to verify the configured scaffold and deployed
server. Both scoped checks must pass before it reports infrastructure
verification complete; native OTA and checks outside doctor's scope are
reported separately. You can also request standalone server templates without
deploying them.

The skill checks the installed CLI's help before using `agent infra setup`,
`agent infra upgrade`, or `infra scaffold`. These require a CLI release that
advertises those commands. Setup and upgrades also require doctor's `scaffold`
and `infrastructure` scopes. If those are unavailable, the agent identifies the
needed compatible CLI upgrade and leaves verification incomplete. Installing
the skill does not add capabilities to an older CLI or grant cloud access.

The same skill operates a running project through the installed CLI: deploys,
Bundle rollout and rollback, native builds and their TestFlight and Google Play
uploads, build credentials in the config's `secrets` adapter, client API keys,
Remote Config, and Insights reads and retention pruning.

```text
$hot-updater Turn off new_checkout for the Android beta channel with Remote Config.
$hot-updater Check the update failures of the latest iOS production Bundle.
$hot-updater Rehearse the iOS release build for TestFlight without uploading it.
```

It reads each command's help first, previews a change when the CLI can, and
asks before anything that reaches devices or testers, such as publishing Remote
Config, disabling a Bundle, or submitting a build. The Apple sign-in is yours
to run in your own terminal; with a team secrets store, a teammate finds the
keys already stored and needs none.
