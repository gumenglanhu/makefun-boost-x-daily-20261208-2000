# make.fun boost entry — boost-x-daily-20261208-2000

Entry for make.fun's bounty **Boost make.fun's newest posts on X**
(`boost-x-daily-20261208-2000`): 4 quote posts from the public X account
[@datianvip](https://x.com/datianvip), each quoting a different post from
[@makefunai](https://x.com/makefunai), each in its own words and carrying
make.fun, @makefunai and the play code `makefun-emerald-delta-calypso`.

The posts are listed in `POSTS.json` at this repository's root:

1. https://x.com/datianvip/status/2130474399782568234 — quotes the CountryTaxCalc post
2. https://x.com/datianvip/status/2130477520034427180 — quotes the Wow Keywords post
3. https://x.com/datianvip/status/2130475496135852211 — quotes make.fun's reply under the Marketing Vault post
4. https://x.com/datianvip/status/2130475706064978412 — quotes the Creator Hunter post

## The program

`main.ts` (Node 22, standard library only) copies `POSTS.json` from the
repository root to `/output/POSTS.json` and exits 0. That is all it has to
do: the entry is the posts themselves.

Run it locally the way the grader does:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
