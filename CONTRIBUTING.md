# Contributing

Thank you for helping. The most useful thing you can send is a wrong answer with the value you expected.

This repository holds Cadette's plugin, documentation and listing. The engine behind the server is
proprietary and is not here, so a fix to a calculation starts as an issue, not a pull request.

| You want to | Do this |
|---|---|
| Report a wrong result | [Open a "Wrong answer" issue](https://github.com/genmnz/cadette-mcp/issues/new?template=1-wrong-answer.yml) |
| Ask for a tool | [Open a request](https://github.com/genmnz/cadette-mcp/issues/new?template=3-tool-request.yml), with the program you use today |
| Fix the docs or the skill | Open a pull request |
| Ask a question or show your work | [Discussions](https://github.com/genmnz/cadette-mcp/discussions) |

## Pull requests

- `docs/tools/`, `docs/tool-list.md` and anything between `START` and `END` markers are generated from the
  live server by `scripts/catalogue.py`. Edit the script, not the output.
- A change in `plugin/` needs a higher `version` in `plugin/.claude-plugin/plugin.json`, an entry in
  [CHANGELOG.md](CHANGELOG.md), and a clean `claude plugin validate ./plugin --profile directory`.
  Merging it publishes the release.

Please be kind, assume good faith, and keep criticism about the work.
