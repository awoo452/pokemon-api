# The owner's rules are on GitHub

The rules for every agent on this machine are one file, on `main`:

https://github.com/awoo452/rails-agent/blob/main/templates/global/AGENTS.md

Before anything else in a session, read that file and follow it:

    gh api repos/awoo452/rails-agent/contents/templates/global/AGENTS.md -H 'Accept: application/vnd.github.raw'

If it cannot be read, say so and stop. Never read the rules from a folder on
this machine instead.
