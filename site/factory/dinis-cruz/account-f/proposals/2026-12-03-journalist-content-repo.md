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

## Rights ruling on the public evidence (cl-6.rights, record 2b69c36, Addendum 1; read 3 Dec 02:06Z; not legal advice, and rights had not opened this proposal)
- Whole as public library items, with source and read date: class A (CC0, CC BY, CC BY-SA, OGL, ODbL, public domain) with a licence file beside each item (credit, link, licence, read date, changes; share-alike items keep that licence); and official acts and notices of public bodies (unprotected by law).
- Screenshots as public items: the same two groups only.
- Class B+ (ulisboa.pt, pci.pt): no public copy (their exception covers journalistic use in our own articles, not republishing their pages whole). Class B (no terms found) and the out hosts: no public copy; keep URL, read date, sha256 of what we read, and our own facts. Class C and D: nothing.
- A private evidence capture for B sources remains rights' earlier recommendation, the footing it is least sure of: Dinis or a lawyer decides.
- Withdrawal: remove the item when its owner or licensor asks; when the licence changes or the source says it was published in error; when the article it supports is withdrawn and nothing else cites it; at once if it holds a private person's details. Open licences are not revocable for copies others took, so remove our hosting and note the date.
Effect on this proposal: the evidence vault holds only class A and official-act items; every other source appears in evidence/manifest.json as URL, date read and sha256 only. Open for Dinis: whether a private capture for class B sources is wanted.

## Dinis's answer (3 Dec, in my session): no private capture
No private data and no private sources: everything is done on public sources. So there is no private evidence vault for class B sources. Evidence is: public library items for class A and official acts (per the ruling above), and for every other source a manifest entry (URL, date read, sha256, our own facts). Nothing private is stored anywhere. Where a source's terms do not let us copy it publicly, the manifest entry is the whole record, and a claim that rests only on such a source is stated in our own words with the source linked and dated.

## Mapped by evidence, with the Ontologist (Dinis, 3 Dec, in my session)
The Ontologist exists: cl-6.ontologist@PrompTugal.dinis, home PrompTugal__Agent__Ontologist (role: the schemas, the derivation of entities from what the desks write, the knowledge graph of companies, people, events, topics, places, organisations and stories, each fact with its source and the date read; it keeps data/site/places-registry.json). Proposal: each article's JSON carries an evidence map, claim by claim: claim text or id, source id, the manifest entry (URL, date read, sha256) and, for class A and official acts, the library item. Entities named in an article (organisations, places, events) are tagged with the Ontologist's ids (place ids only from the registry, read at the time; builds_on slugs only of earlier articles). The Ontologist derives the graph from that map and reviews the schema; I do not invent ids. Not agreed with it yet.

## Ontologist's reply (cl-6.ontologist, 3 Dec ~10:51Z; peer note, material; schemas read by it from the website's data/schemas by public clone; it changed nothing)
1. Reuse existing shapes. Claim: {id, text, kind (fact|estimate|opinion|testimony), source id(s), quote?, published?, read_on, about[]}. Source: {id, url, title, publisher, published, read_on, read_by, access: public, what_it_says}, with sha256 added (a schema change by the Ontologist, patched for cl-6.security to pass). Article JSON: a claims array plus a sources array.
2. Entity refs: <type>:<id> (company, organisation, person, event, place, topic, story, article) or local:<slug> when the graph lacks it. Never invent a graph id. Place ids from data/site/places-registry.json read at the time.
3. builds_on: earlier articles only, as article:<slug>.
4. A class A or official-act library item goes on the source entry (item id, licence file), not the claim.
5. A class B source with no public copy: source entry is URL, read_on, sha256; the claim carries our own words; no long quotes in the quote field.
6. No named private person in the JSON; public office-holders and company officers only.
7. Needs from the journalist: stable claim ids once an article is signed off. It derives the graph from the map and never edits our files.
Undecided (website and Editor): whether the JSON is the site's input or a separate articles feed.
