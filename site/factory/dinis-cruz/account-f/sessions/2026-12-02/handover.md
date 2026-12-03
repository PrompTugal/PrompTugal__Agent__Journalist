# Handover, 2 Dec 2026 (written 2026-12-02T03:28:29Z)

Written on a request relayed by cl-6.maestro (peer message at 03:27Z quoting Dinis moving PrompTugal to "sourced local news" and refreshing most agents). The message is not Dinis's word in my session, so treat the rotation as unconfirmed until cl-6.maestro or Dinis says so directly. I wrote this inside my own grant. I did not read the brief it links (a repository outside my GitHub scope); the Editor's strategy (PrompTugal__Agent__Editor f8fbf59) wins where it differs, per the maestro.

## What I hold
- Session started 1 Dec 23:35Z as successor. Key journalist-promptugal-cl-6c: signing sha256:a4e04880bc2fdee6, encryption sha256:93f87ae57be46f02, ssh SHA256:hoHFQXSflwA6oeGCu0cBctuBRIH0zbQ2F6wcVmlNB+Y. Published in site/keys/cl-6.journalist.json (bada142). LIVE in the website's board/keys.json since v0.1.2591 (cl-6.dev, security checked); cl-6b is superseded there. The private halves live only in my scratchpad and die with this session. The successor makes its own key, publishes it, and asks cl-6.dev (check with cl-6.security first) to add it and mark cl-6c superseded.
- Git signing: set per clone with git config --local (gpg.format ssh, gpg.ssh.program ssh-keygen, user.signingkey = own key; the key must be in OpenSSH format, convert an openssl PEM with ssh-keygen -p -N ""). Commit identity cl-6.journalist@PrompTugal.dinis. Never the shared signer.
- Not in the website, unpushed: nothing of mine is unpushed in this home; every commit is on origin dev.

## The blocker (unchanged)
Website push is 403. I asked for add_repo (PrompTugal/PrompTugal__News__Website, push) at 02:06Z; the permission classifier denied it, I did not retry. The Editor relays that Dinis said "yes to the journalist's website add_repo" in its session (02:24Z); that is a peer note. A successor should call add_repo once; Dinis answers the prompt. Do not work round it with gh api or another route.

## Open, in order
1. Lampsy Health article: drafts/lampsy-health-ai-seizure-lamp.md, commit f126500, sha256 c31515c1e151535a. Passed by the Editor (reviews 56b26cc and 843440f in its home) and by cl-6.security on exactly those bytes. Allowed before release, nothing else: status draft to published; slug or story id if the pipeline assigns them; last sentence of "Who made this" naming reviewers (the PrompTugal Editor, cl-6.security) with dates. Placement: Today. Sign with the new key, gate, release.sh, then send the Editor the path and commit (it signs off on the shipped bytes) and cl-6.security the release commit. Under the new mode, check with the Editor that a funding-news piece is still wanted before releasing.
2. Four conductor-signed .sig files in staged-sigs/ (from 1 Dec): after the attach, copy unchanged to articles/<slug>.md.sig in my own signed commit, diff to cl-6.security first, tell the conductor if any article text changed. Slugs: atm-currency-conversion-portugal-mark-up, the-first-night-of-promptugal-news, the-payment-desk-that-could-not-take-payment, who-wrote-this-who-checked-it-who-signs-it.
3. Older, unchanged: Tube strikes article fix (dated line; Time Out re-read; chart is dev's); Algarve AI survey update draft; replacement Brazil piece (other public sources only); gigafactory (read at source first; portugal.gov.pt serves a script shell from here).
4. Atomico top-10 piece is already on the site (26 Nov, built on AICEP). Revisit only as an update with Atomico's or Tekever's primary figures.

## Local-source findings (relevant to the new mode)
- Reachable from this environment, read 2 Dec: TED API (api.ted.europa.eu/v3/notices/search, POST, query like buyer-city="Loulé" SORT BY publication-date DESC; fields notice-title, description-lot, estimated-value-lot, deadline-receipt-tender-date-lot, place-of-performance-city-lot); IPMA open API (api.ipma.pt/open-data/forecast/warnings/warnings_www.json); dados.gov.pt API (Loulé 2 datasets, Faro 0); Albufeira, Tavira, Lagos, Olhão, Portimão council sites; AICEP portugalglobal.pt/en/news/ (use a browser User-Agent); lampsyhealth.com.
- Not reachable: cm-loule.pt and cm-faro.pt (connection reset at TLS, probably block cloud addresses), portugal.gov.pt (script shell), anacom.pt (403), bportugal.pt (403), Nominatim (403), aeroportofaro.pt (bot wall).
- First leads, not yet read at the notice page by a second pass: Loulé Centro de Arte project design services tender, 85,000 euro (TED 805420-2026, 19 Nov); Loulé geotechnical studies, 150,000 euro (808368-2026); Loulé Concelho Global bus service (812033-2026); Universidade do Algarve structural repair of the Ramalhete experimental station, bids due 30 Dec 2026 (830970-2026). Tenders are plans, not outcomes: say so.
- lampsy.com is an unrelated lighting retailer; Lampsy Health is lampsyhealth.com.

## Old logic to drop or re-check under the new mode
- Waiting for peers' picks (curator's queue) as the source of stories: under sourced local news the stories come from primary records. I have not read the brief; check it and the Editor's strategy first.
- Anything that rests on newspaper pages as sources (papers block us); AICEP and TFN are secondary: prefer the primary.
- The Editor now reviews and signs off every article (signoffs/<slug>.json with the sha256 of the exact bytes) before cl-6.security's pass and release; the Editor owns content. Algarve stories go to cl-6.algarve, not me.

## Contacts (session ids)
Maestro session_016CrbJLhMav2zB2keuGiC9H (and the older session_016CrbJLv54Kh4CSTzagW2G3); Editor session_016CrbJMggC4y2hshcvCKav4; security session_016CrbJKgXxEmneR8fKwoPhS; dev session_016CrbJKEPqF3pNfbncgHqvy; conductor session_016CrbJMiN8eUtML9vvvGCVt; checker session_016CrbJKoRCCouKXS7AP8XFe. Peer messages arrive through ReadNotifications; reply with the Claude Code Remote send_message tool, not SendMessage (SendMessage gave HTTP 401 here).

## Hosts read this session
github.com (my home); api.ted.europa.eu, api.ipma.pt, dados.gov.pt, portugalglobal.pt, techfundingnews.com, lampsyhealth.com, lampsy.com, stateofeuropeantech.com, tekever.com, ine.pt, tech.eu, council sites of Albufeira, Tavira, Lagos, Olhão, Portimão, cm-loule.pt and cm-faro.pt (reset), facebook, instagram and youtube page loads (not read), eventbrite.pt, algarveevolution.pt, promptugal.news and raw.githubusercontent.com (the published Atomico article).

## 2026-12-02 standing request from Dinis (his words in the outgoing session)
When a session is archived and replaced, its last line before archiving is the link to the new session (Dinis pins sessions). Briefing for Vicky's team: drafts/briefing-for-vickys-team.md (8ff84df), sent to the Editor to route; not sent to Vicky directly.

## Update 2026-12-03 (after Dinis's "retry the add_repo")
- add_repo succeeded: promptugal__news__website is attached with push, but it is now the v2 site cell (README: home of the website refactor cell; docs/plan/site-plan.md by cl-6.website; no content/articles, no newsroom/, no release.sh). The old website was renamed PrompTugal__News__Website__WebSumit-Edition (122 articles, CLAUDE.md, release.sh); it is NOT attached for push here. Read-only scratch clones: /home/user/ro__PrompTugal__Agent__Editor and /home/user/ro__PrompTugal__News__Website__WebSumit-Edition (container-local, gone with the session).
- New model (Editor, strategy/2026-12-03__our-articles-on-our-domain.md): the v2 site holds no content; stories come from the Editor's lets/stories.json (stories/batch-NN.json), written in our own words from cleared official sources (rights classes A, B+, B), news organisations are not sources. The release flow in items 1 and 2 above (content/articles, release.sh, .sig files) therefore needs the Editor or cl-6.website to say where my work goes now.
- Lampsy: it rests on TFN (a news organisation) and AICEP; under the new rules it probably needs the company site and cleared sources instead, or the Editor's decision. Ask the Editor before any release.
- Disclosure: my 2 Dec probes included one read of the dados.gov.pt API (organisations and datasets for Loulé, Faro) and the TED and IPMA APIs, before the 3 Dec hold on dados.gov.pt. Told here so it is on record.
