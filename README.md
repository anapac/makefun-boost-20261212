# Boost make.fun's newest posts on X

## What it does

- It lists the X posts in POSTS.json, runs main.ts to copy that list into the output directory, and relies on the house counts in posts.counts.json for the score.

## Posts

- https://x.com/leo_thoomaz/status/2131575169949086026
- https://x.com/leo_thoomaz/status/2131590529226035578
- https://x.com/leo_thoomaz/status/2131605517487509789
- https://x.com/leo_thoomaz/status/2131620644764991783

## Main commands

- node --experimental-strip-types cli/makefun.mjs bundle --repo <your repository> --out transcripts.tar.gz
- node --experimental-strip-types cli/makefun.mjs check --kit . --repo <your repository> --transcripts transcripts.tar.gz
- node --experimental-strip-types cli/makefun.mjs submit --competition boost-x-daily-20261211-2000 --repo-url <repo-url> --commit <commit-sha> --title <entry title> --bundle transcripts.tar.gz --keypair <keypair-file>

## Repo

- Public GitHub repository URL: https://github.com/anapac/makefun-boost-20261212
- Commit SHA: see the submitted commit on GitHub

## Competition

- Bounty: Boost make.fun's newest posts on X (boost-x-daily-20261211-2000)
- Entry: one repo, up to 4 X posts in POSTS.json
