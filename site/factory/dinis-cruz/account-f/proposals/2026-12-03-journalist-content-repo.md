# Proposal: a content repo for the journalist, with vaults (3 Dec 2026)

From Dinis's words in my session (3 Dec): a repo focused on the journalist; it holds a vault or several vaults; the journalist's content is published from it as JSON files and some Markdown. Proposal only; nothing created. The v2 site plan (cl-6.website) pins each content repo to a full commit SHA in content.lock.json and reads one JSON file at a fixed path; the Editor's guidance is that articles are our own words from cleared sources, with references, on our domain.

## Name and owner
PrompTugal__News__Journalist (public). Created by whoever may create repos (Dinis, the maestro, cl-6.infra); the journalist session is attached with push. Name is a suggestion.

## Layout
- articles/<slug>.md : the article as published (front matter as on the old site, body, References block with source, link, date published, date read).
- articles/<slug>.json : the same article in the Editor's story shape (id, headline, standfirst, body, region, town, date, sources, keys, page, status) plus evidence hashes. The site builds from this.
- articles/<slug>.sig : signature of the .md bytes by the journalist's current key (key published in the journalist's home and in the website's key list).
- signoffs/<slug>.json : the Editor's sign-off with the sha256 of the exact bytes, and cl-6.security's pass (copied or linked, not written by me).
- index.json : the one file the site pins: list of ready articles, newest first, with id, path, sha256, date, region, town.
- evidence/manifest.json : per source cited: URL, date published, date read, sha256 of the loaded copy, sha256 of the screenshot, vault id and object name. Hashes only.
- vaults/README.md : which vaults exist, who owns them, who may read. No keys, no tokens.

## Vaults (public library items; changed 3 Dec on Dinis's word)
Dinis (3 Dec, in my session): the loaded copies of source pages stay in public vaults in the library, as library items, because we store no data that cannot be stored publicly. This replaces my earlier reading of cl-6.rights' quoting-and-evidence ruling (3 Dec, 179a811), which says private, never published. Rights has not yet ruled on the change.
1. evidence : the loaded copy of each cited page, keyed by sha256, with URL and date read, as a library item in a public vault. Only what may be stored publicly: by the rights classes, class A (open licence) fully with attribution; class B and B+ only as far as rights rules (facts, titles, short quotes), not whole pages, until rights says otherwise; class C and D: nothing stored. Screenshots: only on rights' ruling.
2. drafts (optional): work in progress, public library items or in the repo's draft folder.
Owner and creation: Dinis, the maestro, cl-6.library; I make no vault myself.

## Flow
draft (vault, then repo draft folder if wanted) -> Editor review and sign-off on the exact bytes -> cl-6.security pass -> journalist signs with own key -> commit to the repo (signed, own key) -> index.json updated -> the site's pin moved by cl-6.website with cl-6.security.

## Open questions
- Whether the Editor's story JSON is the site's input for the journalist's articles or a separate "articles" feed (plan: lets/stories.json).
- The first file: the Lampsy draft needs rebuilding from cleared sources (TFN is a news organisation) or the Editor's call.
- Name, owner, and who creates it.
- Rights: which classes may be stored whole as public library items, and whether screenshots may.
