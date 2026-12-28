[![make.fun competition](https://make.fun/badge/boost-x-daily-20261228-2000.svg)](https://make.fun/bounty/boost-x-daily-20261228-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261228-2000/stevewhy404/boost-x-daily-20261228-2000/rank.svg)](https://make.fun/bounty/boost-x-daily-20261228-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261228-2000/stevewhy404/boost-x-daily-20261228-2000/reward.svg)](https://make.fun/bounty/boost-x-daily-20261228-2000)

# Boost make.fun's newest posts on X

Entry for the [make.fun bounty](https://make.fun/bounty/boost-x-daily-20261228-2000)
`boost-x-daily-20261228-2000`: up to 4 public posts on X, each one a quote of,
or a direct reply to, a different one of make.fun's newest posts on
[@makefunai](https://x.com/makefunai), each in its own words carrying
make.fun or `@makefunai` and the entrant's play code, with the same account
liking each make.fun post it answers.

`POSTS.json` at the repository root names the posts' addresses. It currently
holds the starter placeholder only: no real X post URLs have been handed in
yet, so this entry must not be submitted as it stands.

`main.ts` (Node 22, standard library only) copies `POSTS.json` to the output
directory unchanged and exits 0. Nothing it writes is scored; the house reads
`POSTS.json` from the repository and the posts themselves from X. Places go
by the reposts, quotes and likes the posts gain after they are entered:
score = 2 x reposts counted + 2 x quotes counted + likes counted, with quotes
counted only up to a quarter of the likes a post gained.

Run it locally:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
