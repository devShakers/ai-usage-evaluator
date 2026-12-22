# Shakers CLI and MCP

Shakers for freelance talent, from your terminal or your AI assistant. It scans your
AI-tool setup on your own machine and shows how you work with AI. It also lets you sign
up on Shakers, keep your profile up to date, find projects and ask Alma, the Shakers AI
assistant.

## Install

Requires Node 22 or later.

**Command line (npm)**

```bash
npm i -g shakers-cli
```

Or run it without installing: `npx -y shakers-cli <command>`.

**Command line (install script)**

```bash
curl -fsSL https://raw.githubusercontent.com/devShakers/ai-usage-evaluator/release/install.sh | bash
```

Uninstall with the same line ending in `| bash -s -- --uninstall`.

**Claude Code plugin**

```
/plugin marketplace add devShakers/ai-usage-evaluator
/plugin install shakers@shakers-mcp
```

The plugin adds the Shakers MCP server and these slash-commands: `onboarding`, `ai_usage`,
`my_profile`, `find_projects`, `certify` and `ask`.

**Claude Desktop**

The installer above connects it: its last step, `shakers mcp install`, adds the Shakers
server to Claude Desktop's configuration. You can run `shakers mcp install` again at any time.

## Main commands

```bash
shakers ai-usage       # scan the repos you pick on this computer, show your AI-usage tier (no account needed)
shakers register       # create your Shakers account and profile
shakers login          # sign in (email or Google)
shakers logout         # forget the stored session
shakers certify        # certify a dimension of your role through an interview
shakers report         # build and open your shareable HTML report
shakers me             # your profile summary
shakers find-projects  # projects and positions available to you
shakers applications   # projects you applied to, and their status
shakers availability   # view or set your availability
shakers rate           # view or set your rate
shakers alma           # chat with Alma
shakers mcp            # run the MCP server for an AI desktop app
```

Run `shakers` with no command to see every command.

## Privacy

- The `ai-usage` scan runs on your machine and its report is shown there first.
- Saving it to Shakers is opt-in. Every time, before anything is uploaded, you see what
  would be sent, which sources were read on your computer and what Shakers does with it, and it is uploaded only if you say yes. You
  can leave out agents, text excerpts and your answers to the follow-up questions there. `--consent-revoke` stops future uploads
  from this computer; it does not delete what was already uploaded. To ask for that, write
  to talent@shakersworks.com.
- What is sent is mostly derived data (counts, categories, tier, detected technologies,
  sessions, active days, commits and lines changed). Literal text travels too, and the review
  shows how much: up to 40 fragments of your messages to AI assistants and 20 commands they
  ran (200 characters at most each), and the definition (up to 2,000 characters) and short
  description of each of your AI agents, and the short answers you give to the follow-up
  questions after the scan (up to 500 characters each), all after removing anything that looks like a
  secret, a path or an email. A text that still looks like a credential after that is left out,
  and the review says how many. The fragments come from the conversations in the repositories
  you pick: before the scan, and also when you sign up, you choose them from the list of your
  repositories with AI activity, with up to five marked (the current one first, then the most
  active); you can pick as many as you want. With `--machine` they come from every conversation on this computer. Never your code, your full conversations or the names of your
  repositories.
- Shakers never receives your full conversations. If you approve, it receives up to 40 short
  fragments of your messages and 20 commands, 200 characters at most each, with secrets,
  emails and paths filtered out. An AI model from an external provider (OpenAI, Google or
  Anthropic) reads them to evaluate you, and Shakers keeps the result, not the fragments.
- Do not run it on a machine or with conversations that hold information you are not
  allowed to share: client, employer or third-party data. Secret removal is automatic and
  best effort; names or business details you wrote can remain in the fragments.
- Certification sends secret-scrubbed samples of your code and your interview answers to
  Shakers to assess them.
- Read the full policy at <https://www.shakersworks.com/en/politica-de-privacidad>.

## License

Proprietary, source available. See [LICENSE](LICENSE).

## Support

talent@shakersworks.com
