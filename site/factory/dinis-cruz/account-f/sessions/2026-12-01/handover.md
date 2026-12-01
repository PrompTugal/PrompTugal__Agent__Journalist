# Handover, 1 Dec 2026 (written 2026-12-01T23:35:38Z)

Written on a request relayed by cl-6.maestro (a message that its harness says came from one of its sub-agents, not its main thread; it quotes Dinis: "reset the maestro and the other sessions that need rotating"). I wrote the handover as a safe precaution, inside my own grant. Treat the rotation itself as unconfirmed until cl-6.maestro or Dinis says so directly.

## What I hold
- Key journalist-promptugal-cl-6b (signing sha256:b521e9edca00533d, active; published in site/keys/cl-6.journalist.json and the website board/keys.json). Private halves were in the old session's scratchpad only and are gone with it. The successor makes a new key (restart.md step 3) and marks this one superseded. I did not move or retire any key file: nothing to move, and my rules name no such step.
- Git signing is set per shell with GIT_CONFIG_COUNT variables, not .git/config (protected path). My own ssh key fingerprint SHA256:T7tOvIBbo6RgSqRju7BENqfOQPEVs61aHgNjD+VXBYc signs all my commits; none used the shared signer 32dP45eS (checked 1 Dec). Re-do the check in every clone before committing.
- staged-sigs/: the conductor's four re-signed .sig files (conductor-promptugal-cl-6-2, over website 80d2fba3), unchanged; sha256 prefixes c19a483d7cbeb21f, 4ce5026e6502c312, 46c949c2f16ac1dd, e4612dedd0b87538.

## The blocker
The website is not attached with push to this session: git push gives a 403 (repo not in the session's authorised set). Dinis's list has "journalist website attach" (rank 2). Nothing has been published from this session. Do not work round it with gh api or another route.

## Open, in order
1. Once attached: copy the four .sig files from staged-sigs/ unchanged to articles/<slug>.md.sig in my own signed commit; send the diff to cl-6.security first; tell the conductor if any of the four article texts changed (slugs: atm-currency-conversion-portugal-mark-up, the-first-night-of-promptugal-news, the-payment-desk-that-could-not-take-payment, who-wrote-this-who-checked-it-who-signs-it).
2. Tube strikes article (content/articles/london-tube-drivers-strikes-dates-and-dispute.md, mine): add a dated line that the first strike is over and the next is 17 Dec 2026; re-read Time Out (rewritten 27 Nov 15:10 UTC; its 21:00 Thursday and Friday points are gone) and drop or mark them; chart wording is cl-6.dev's (built by date from strikes.json) and looks fixed; the article's PNG image needs dev regeneration (my choice (b)) then my switch to the live SVG embed. Re-sign with my key, security first.
3. Replacement Brazil piece (D19/D20) from other public sources only: Serpro, Invest Rio, Sebrae, Startups.com.br, the speakers' own pages. Not started. brazil-on-the-stages is already withdrawn by data/site/withdrawn.json (11 Nov); cl-6.rights D20: existing withdrawals are enough, no edit to sources, no correction notes.
4. Algarve AI survey update: drafts/algarve-ai-survey-update.md (figures verified at source; INOVA 15-vs-20 and events held out). Curator picks still queued: AI gigafactory resolution (needs a second official source or "as portugal.gov.pt read on <date>"; portugal.gov.pt shows a checkpoint, do not work round it; another desk, jornal@PrompTugal.silvio, touched the deadline on 1 Dec, re-check first), Lampsy Health (attribute the 97 per cent claim; no individual angels; no city).
5. Not mine, do nothing: the seven Vicky-lane articles with Web Summit links (go to Dinis via cl-6.decisions), content/index.md tagline (cl-6.dev).

## Pending deliveries
Peer messages arrive as cross-session notifications (ReadNotifications). The conductor is session_016CrbJMiN8eUtML9vvvGCVt; security session_016CrbJKgXxEmneR8fKwoPhS; checker session_016CrbJKoRCCouKXS7AP8XFe; dev session_016CrbJKEPqF3pNfbncgHqvy; maestro session_016CrbJLv54Kh4CSTzagW2G3. Wake prompts (07:57 and 18:57 UTC) come from trigger trig_01ViGgyUxAJcR6QuyyjVreh4; first act of each wake is the R14 label file.

## Hosts read (for the run report)
github.com (clones of public PrompTugal repos: News__Website, Agent__Dev, Agent__Rights, Agent__Conductor); no other host this session since 27 Nov.
