# Generalized Global Governance (GGG)

## Definitions

GGG is a standard for Governance Operating Systems (GOS) running on the [Internet Computer Protocol (ICP)](https://internetcomputer.org).

**Governance** is how a community makes and carries out its decisions: who may decide what, under which rules, and how it is recorded.
An **operating system** is the software that manages a computer's resources and lets programs share them safely.

A GOS is software that transparently and verifiably runs the governance processes of a city or a country, from government to public administration.

A GOS lets cooperation emerge, as it naturally does: corruption is harder to conceal, and cooperation can scale.



## Goals 

GGG is a GOS ontology with the following goals:

1. **Implementation-agnosticism:** it says what a GOS does, not how a GOS stores or runs it. The only requirement is that it must run on the Internet Computer.

2. **Interoperability:** any GGG-compliant GOS or tool works out-of-the-box with any GGG-compliant GOS or tool.

3. **Familiar but abstract:** close enough to traditional governance that existing institutions map onto it, yet general enough not to be tied to any one country or to limit governance evolution. See [Reference countries](#reference-countries).


In other words, GGG shall describe the most relevant entities, processes and conventions of traditional governance systems so they can be implemented on the Internet Computer using any programming language and tech stack available allowing working out-of-the-box with other GGG-compliant systems like GOS, MCP clients/servers, etc.

**This page is the whole specification.** [`ggg.did`](ggg.did) is the same thing in Candid, the interface description language (IDL) for the ICP, and is normative for exact types and signatures. Where this page and `ggg.did` disagree, one of them needs fixing.


## Design rationale

This part is the reasoning supporting decisions made in this standard as well as the general principles followed.

**1. The model holds logic, not labels.** GGG implements logic derived from legislative texts. If something cannot be turned into logic, GGG does not cover it. A field recording what someone asserts, which no rule can check, is not governance — it is a form. **What GGG does not cover it should refuse, not record.** *Test:* Name the rule that reads the field and the decision it makes. If no rule can, the field does not belong.

**2. Legislation describes a process; code executes one.** Legislation describes a process with the technology of its day: registers were books, notice was paper, identity was a clerk recognising a face. Separate the **obligation** (what the rule protects — binding) from the **procedure** (the means — replaceable by any means that serves the obligation at least as well). *Test:* Ask what the rule protects. If the means can change without defeating that, the means is technology, not legislation.

**3. Faithful is not correct: scrutinise the logic.** Texts amended by many hands over decades contain rules that contradict each other, rules whose conditions are unreachable, and rules left behind by repeal. Code applies an incoherent rule every time, instantly, at scale. Scrutiny produces a **finding raised openly**, never a quiet correction: the codex author has no authority to improve the legislation. *Test:* If someone compared the text with the codex, would every difference be one you could point to and justify?

**4. Prevention is better than regulation.** Legislation regulates what it cannot prevent, so it provides for detection, challenge and penalty after the fact. A realm can make the act unexecutable, and then there is no breach to detect. But prevention must be **total** — it says nothing about the world outside the realm — and a refusal is still a record where what the rule protects is that attempts are visible. *Test:* Can the realm make the act unexecutable everywhere the rule reaches? Then the machinery around it is dead code. Only here? Then keep both.

**5. Where the text and the code differ, the text prevails.** The legislation is the authority; the codex is a reading of it. An ambiguity is settled by reading the text again, never by appealing to what the code already does. A codex that diverges is **wrong** — a defect to fix in the codex. Where the text admits two readings, the codex takes one and records which. *Test:* If the provision and the codex disagree, which one changes? The codex. Always.

**6. Every rule cites the provision it comes from.** Every member of a chapter carries a reference to the part of the legislation it implements, through `legislation="..."`. Cite the provision, not the instrument: `Ley 39/2015 Art. 21.3`, never `Ley 39/2015`. Where a member implements no provision, say so, so that an empty citation means "nobody filled this in" and nothing else. *Test:* Can a reader open what the citation names and see this rule in it? A citation they must go searching from is not a reference.

**7. GGG is common ground; the particular goes in a layer.** GGG holds what holds nearly everywhere; everything particular to a jurisdiction belongs in a codex layer. This rules out borrowing a jurisdiction's **structure** as well as its categories: German statutes run `Buch > Abschnitt > Titel > §`, Spanish ones `libro > título > capítulo > sección > artículo`, and the same word does not keep its rank — a Spanish `sección` sits below a `capítulo`, while a section of a UK Act is the provision itself. So GGG names the **subject**, which every jurisdiction has, and stays out of naming divisions, which none of them share. *Test:* Does the rule, field or vocabulary name a jurisdiction's statute, agency or legal categories — directly, or through values only that jurisdiction uses? Then it is a layer, not the model.

**8. Model the fact, not the claim about the fact.** Where a rule depends on something being true of the world, hold the thing that makes it true, not a party's statement that it is. Prefer, in order: a reference to an entity the realm already holds; a recorded fact written when the thing happened, by an operation with its own permission; a claim, only where the model has decided explicitly that this is outside what it covers. *Test:* Could a rule have reached a different answer if the person had typed something else, with nothing else about the realm being different? Then it is a claim.

**9. An entity earns its place by being read.** Every entity, field and status should be named by some rule, operation or invariant that reads it. A field nothing reads is a comment with a schema: it costs every implementation, every interface version and every migration, and buys what a free-text field would have held.

**10. How GGG is written.** **A GGG word keeps its GGG meaning** — **Short pages:** this specification is one page of at most 500 lines. **Simple English:** short sentences, common words, one idea at a time — a rule only a fluent reader can parse will be implemented wrongly. *Test:* Read it as someone who knows governance, but not GGG, and not much English. Can they say what the realm must do?


## Proposing a change

Before you add an entity, field, status or operation, show that:

1. a rule or operation reads it (principle 9);
2. you know what it protects (principle 2);
3. it holds in the [reference countries](#reference-countries), not in one country only (principle 7);
4. it records a fact, not a claim (principle 8);
5. it cites the provision it comes from (principle 6).

Then change `ggg.did` and this page together, in one change. If it breaks compatibility, raise the version.

## Reference countries

GGG draws its examples from six countries in three groups. Each group plays a different role.

| Group | Countries | Role |
|---|---|---|
| EU civil-law democracies | Spain, Germany | **The base.** GGG must fit both. They also share a layer above them: the EU. |
| Common-law democracies | United States, United Kingdom, India | **The contrast.** A concept should work here too. If it does not, it is probably a European habit, not common ground. |
| One-party state | China | **The stress test** for administrative machinery, such as scale, deep layers and digital services. Never for how decisions are made. |

A rule belongs in GGG when it holds in the first group and in most of the second. A rule that holds in one country only belongs in a codex layer.


| Country | Main divisions | Basic unit | Subdivisions | Example |
|---|---|---|---|---|
| US | Title > Chapter | Section | (a) > (1) > (A) | Copyright Act, 17 U.S.C. § 106(1) |
| UK | Part > Chapter | Section | (1) > (a) > (i) | Copyright, Designs and Patents Act 1988, s. 16(1)(a) |
| India | Part > Chapter | Section | (1) > (a) > (i) | Copyright Act 1957, s. 14(a)(i) |
| Spain | Título > Capítulo | Artículo | 1. > a) | Ley de Propiedad Intelectual, art. 17 |
| Germany | Buch > Abschnitt | § | Absatz > Satz > Nummer | Urheberrechtsgesetz, § 15 Abs. 1 Nr. 1 UrhG |
| China | 章 Chapter > 节 Section | 条 Article | 款 > 项 > 目 | 著作权法 (Copyright Law), 第10条第1款第(五)项 |


| Country | Levels | Supranational | National | First level | Second level | Third level | Local level |
|---|---|---|---|---|---|---|---|
| US | 4–5 | — | Federal | State | County (parish in Louisiana, borough in Alaska) | Township (some states only) | Municipality (city, town, village) |
| UK | 3–5 | — | United Kingdom | Country (England, Scotland, Wales, Northern Ireland) | County or unitary authority (England); council area (Scotland); principal area (Wales); district (NI) | District (two-tier areas of England only) | Civil parish (England); community council (Scotland, Wales) |
| India | 5–6 | — | Union | State / Union Territory | District (grouped into divisions in some states) | Sub-district (tehsil, taluk, mandal, etc.) | Village (gram panchayat) / municipality |
| Spain | 5–6 | European Union | Estado | Comunidad Autónoma (plus 2 ciudades autónomas) | Provincia | Comarca (some regions only) | Municipio |
| Germany | 5–7 | European Union | Bund | Land | Regierungsbezirk (some Länder only) | Kreis / kreisfreie Stadt | Gemeinde (grouped into Amt / Verbandsgemeinde in some Länder) |
| China | 4–5 | — | 中央 Central | 省级 Provincial (省 province, 自治区 autonomous region, 直辖市 municipality, 特别行政区 SAR) | 地级 Prefecture (地级市 prefecture-level city, 自治州 autonomous prefecture) | 县级 County (县 county, 县级市 county-level city, 市辖区 district) | 乡级 Township (乡 township, 镇 town, 街道 subdistrict) |

| Category | Forbidden term | When and Why |
|---|---|---|
| Structure | Title | Top level in the US Code, mid level in Spain and Germany, and also the name of a law ("short title") |
| Structure | Part | Top level in the UK and India, mid level in Germany (Teil) |
| Structure | Book | Top level only in some codes (BGB, Spanish codes, 编 in China) |
| Structure | Chapter | Exists everywhere but at different depths; the UK also uses "chapter" for an Act's number ("1988 c. 48") |
| Structure | Section | The basic unit in the US, UK and India, but a mid-level grouping in Spain (Sección) and China (节) |
| Structure | Article | The basic unit in Spain and China and in some German laws, but a document in everyday English |
| Structure | Paragraph | Means § in Germany, 款 in China, (1) in the US, and (a) in the UK |
| Structure | Subsection | Means (a) in the US and (1) in the UK and India |
| Structure | Clause | Means (i) in the US, (a) in India, and is a generic word for any provision |
| Structure | Item / Point / Number | Different levels in China (项), the EU (point) and Germany (Nummer) |
| Structure | Division | A structural level in Australian or Canadian statutes, and also an administrative level in India |
| Structure | Schedule / Annex | A real structural component in the UK and India, and in EU texts |
| Topic | Subject matter | Allowed only for what a piece of legislation is about, as in `ChapterRef.subject_matter`. Elsewhere it is the standard heading of Article 1 in EU acts, so it can be mistaken for a pointer to that article |
| Topic | Subject | Also the subject of an RDF triple, and a "data subject" in data protection law |
| Topic | Scope | The standard heading of Article 2 in EU acts, meaning who and what the law applies to |
| Topic | Object / Objective / Purpose | "Objects clause" is a legal term; "object" is also an RDF and programming term |
| Instrument | Statute | Means "act of parliament" in common law systems, "articles of association" in continental Europe, and is also used for treaties (the Rome Statute) |
| Instrument | Act | Either a specific type of law or a generic "legal act" (EU usage) |
| Instrument | Law | Means one statute, the whole legal system, or Gesetz/ley/法律 specifically |
| Instrument | Regulation | Means a binding EU act, US agency rules, or regulation in general |
| Instrument | Code | Means a codified law (Civil Code), a compilation (US Code), or software code |
| Instrument | Rule | Means a court rule, a type of statutory instrument, or a generic norm |
| Jurisdiction | State | Means a sovereign country (Spain's Estado), a US state, or a German Land (often translated "state"); also a programming term |
| Jurisdiction | Country | A sovereign state, but also England, Scotland, Wales and Northern Ireland inside the UK |
| Jurisdiction | Nation / National | England and Scotland are often called "nations"; "national" can mean UK-wide or Scotland-wide |
| Jurisdiction | Federal | Applies to the US and Germany but not to Spain, the UK or China, which are not federations |
| Jurisdiction | Region / Regional | English regions are statistical only, Comunidad Autónoma is often translated "region", China has autonomous regions, and the EU uses "region" in NUTS |
| Jurisdiction | Province | First level in China (省), second level in Spain (Provincia) |
| Jurisdiction | County | Second level in the US and UK, but 县 in China (translated "county") is the fourth level |
| Jurisdiction | District | Means a UK district, an Indian district, Germany's Kreis or Regierungsbezirk, or China's 市辖区, all at different levels |
| Jurisdiction | Municipality | Local level in the US and Spain, but 直辖市 in China (translated "municipality") is a provincial-level unit |
| Jurisdiction | City | A US local government, a German kreisfreie Stadt, or a Chinese 地级市 or 县级市, each at a different level |
| Jurisdiction | Township | An optional US level, but 乡 in China (translated "township") is a formal level |
| Decision | Licence / License | Permission to do what is otherwise forbidden (build, trade, drive) in every reference country, so it does not fit a school place or a benefit; also a software licence, and spelled one way in the UK and India and another in the US. GGG's word for what a department grants by a decision is **entitlement** |


## Architecture

Each part of an operating system has a counterpart in a GOS:

| Operating system | GOS |
|---|---|
| Kernel | the core that checks permissions and runs every operation |
| Process management | proposals, votes and scheduled tasks |
| Resource management | treasury, funds and budgets |
| Communication between processes | sync between a capital and its quarters, and between linked realms |
| Security and access control | permissions, profiles and delegation |
| Input and output | notifications to members, dispatches to outside bodies, reports from them |
| System utilities and libraries | the codex, and the layers it inherits from other realms |
| Booting | realm setup, then launch |

The main parts of a GOS:

- **Realm:** the community a GOS governs.
- **Quarter:** part of a large realm, run as a realm of its own and coordinated by a capital.
- **Member realm:** a realm that is a member of another realm. It votes there through its own votes, and pays there what it is billed.
- **User:** a person or an agent, identified by an Internet Computer principal, who becomes a member by joining a realm.
- **Permission:** the right to perform an operation, held directly or through a profile or department. Members can let a delegate act for them.
- **Organizations:** bodies outside the realm's government, such as companies, parties, unions and associations.
- **Departments:** the realm's own bodies, in a tree under a root department, each deciding by its own voting policy. The root may decide in the place of any of them, courts included (I-ORG-14).
- **Codex:** the realm's legislation as code inside the GOS.


### Quarters

Two reasons shape quarters:

- **The Internet Computer.** A canister has plenty of memory and storage, but calls between canisters are slow. So a large realm is split by member, not by function: each quarter holds whole members, and most of their work stays inside one canister.
- **Forking.** If people can fork a GOS easily, corruption is harder to hide and cooperation can scale. A quarter is a complete realm, so it can secede (`ggg_quarter_secede`) and govern itself.


```mermaid
flowchart TB
    C["Capital<br>directory of quarters,<br>places new members,<br>federal votes, central funds"]
    subgraph Q [" "]
        Q1["Quarter 1<br>a full realm running<br>the realm's codex:<br>members, departments,<br>treasury, local votes"]
        Q2["Quarter 2"]
        QN["Quarter N"]
    end
    M(("Member"))
    C <--> Q1
    C <-- "sync<br>down: directory, settings<br>up: population,<br>vote results, swept funds" --> Q2
    C <--> QN
    Q1 -- "home quarter" --- M
    QN -. "guest elsewhere" .- M
```

### Member realms

Some realms are members of other realms. Towns form an association to run a service together (in Spain a mancomunidad, Ley 7/1985 Art. 44), each Land is a member of the Bund, and Spain and Germany are members of the EU. A realm that is a member of another is its **member realm**, and a realm with member realms is a **realm of realms**. That is a description, not a kind: a realm of realms can have its own members too, as the EU has citizens as well as member realms. A member realm keeps its own members, codex and votes. The realm it is a member of may have few members of its own, such as its officials, and still govern a great deal.

- **A link both sides vote on.** A realm asks to become a member with `ggg_membership_add`, and the other realm accepts it with `ggg_member_realm_accept`. Either side ends the link by its own vote (I-NEST-1). Leaving cannot be blocked, as with a quarter's secession: it withdraws the member realm's open legs, and invoices already billed stay as they are.
- **Membership is not following.** A membership link is separate from a legislation link. Norway, Iceland and Liechtenstein take the EU's single-market legislation without being members of the EU. A realm's legislation may make one link a condition of the other.
- **Votes of member realms.** A federal vote can be cast by member realms instead of quarters. Each member realm decides its leg by its own rules, through its members or a department such as its government, and reports the result with its counts. The vote's rule, fixed when it opens, says how the legs count: one per realm, weighted by population, or the members' votes added up, alone or together. The Bundesrat gives each Land three to six votes by population (Grundgesetz Art. 51(2)). The EU's qualified majority needs 55 % of the member realms, holding 65 % of the population (TEU Art. 16(4)).
- **Direct and indirect members.** A person is a direct member of the realm they joined, and an indirect member of every realm it is a member of, and of theirs in turn. A member of València is an indirect member of the Comunitat Valenciana, EMSHI, Spain and the EU; a member of Chicago is an indirect member of Illinois and the United States. Indirect members are heard through their realm: a leg carries counts, never names, so the realm learns how many people in a member realm voted yes, not who. A person who must act in a realm itself, such as an official, joins it as a direct member.
- **Money both ways.** A realm bills a member realm with an invoice whose payer is the member realm, and the member realm pays it by its own rules. The EU's budget comes from its own resources, which include contributions from its members (TFEU Art. 311). A realm pays a member realm by a transfer that names it the same way.
- **Reports.** A member realm reports its population, its own count of its members, to each realm it is a member of. It finds their open votes with `ggg_federal_vote_list`, as a follower checks its sync sources for new releases.

```mermaid
flowchart TB
    R["A realm<br>its officials and codex,<br>votes of member realms,<br>invoices to them"]
    subgraph MR [" "]
        A["Member realm A<br>its own members,<br>codex and votes"]
        B["Member realm B"]
    end
    M(("Member"))
    R <-- "to it: population,<br>vote legs, payments<br>from it: open votes, invoices" --> A
    R <--> B
    A --- M
```

## Conventions

Every domain uses the same conventions:

| Convention | Rule |
|---|---|
| Time | A moment is nanoseconds since 1 January 1970 (UTC). A length of time is in nanoseconds too. |
| Date | A day in the realm's time zone, written YYYY-MM-DD. Something due on a date is due until the end of that day, and a range of dates includes its first and last day. Days the law names, such as birth dates and due dates, are dates; moments the GOS records are times. |
| Legal periods | Deadlines and terms in legislation are counted in days, working days, months or years, never in nanoseconds. A working day is neither a weekend nor a holiday in the realm's calendar. Spain, for example, counts most deadlines in working days, and Germany in calendar days. |
| Shares and rates | Hundred-millionths: 100 % is 100 000 000. A share is at most 100 %; a tax rate may be higher. |
| Money | A whole number in the token's smallest unit (a satoshi for BTC, a millionth for USDC, a wei for ETH, a cent for a euro), at most 2^128 − 1, whatever the token. In JSON it is a string of digits. Money computed from a share or a rate is rounded to the token's rounding unit, the decimals legislation counts it in, an exact half away from zero. |
| Area | Square metres. |
| Ids | Entities are named by text ids, users by their Internet Computer principal. A reference to an entity that can be of several kinds carries its kind and id. |
| Open data | Where GGG leaves a shape open, such as the facts that legislation reads, it uses one generic value type. |
| Replies | An operation returns its result or one error, such as not found, forbidden, invalid argument or conflict. |
| Lists | Lists come a page at a time: pass back `next` to get the following page. |

## Domains

GGG groups its entities and operations into twelve domains, numbered as in `ggg.did`. They all share the conventions above. Apart from those, each domain stands alone.

| # | Domain | What it covers |
|---|---|---|
| 1 | Identity and membership | Users and members, identity proofs, certified attributes, invites, profiles, permissions and delegation |
| 2 | Departments and organizations | Departments and their voting policies, outside organizations, positions and appointments |
| 3 | Governance | Proposals and votes, mandates, contracts and their amendments, and the realm's voting rules |
| 4 | Finance | Treasury, tokens, funds, budgets, a double-entry ledger, invoices, transfers, payroll, loans and taxes |
| 5 | Assets | Land parcels with their assessed value and zones, and credentials issued as tokens |
| 6 | Entitlements | Entitlements a department grants by a decision (permits, school places, benefits), the procedure for each kind (including what silence after a deadline means, as in Spanish law), petitions, and how a filing is routed to a department, taken by one of its members and answered |
| 7 | Justice | Courts, judges, disputes, cases, evidence, verdicts, appeals and penalties |
| 8 | Procurement | Tenders and their lots, sealed bids, scoring, awards and published notices |
| 9 | Quarters and federation | The capital and its quarters, federal votes, swept funds, links to realms whose legislation it follows, and member realms |
| 10 | Codex, notifications and audit | The codex, legislation releases, notifications, messages to outside bodies, scheduled tasks and the event log |
| 11 | Realm setup | The realm's settings, setup and launch, upgrades and monitoring |
| 12 | Private content | Encrypted documents, the keys to read them, and sharing or publishing them |

## Layers

Legislation comes in layers. A realm can follow other realms, such as its region and its country, and add its own layer on top. A town in Catalonia, for example, follows the EU, Spain and Catalonia, and adds its own bylaws. Each source publishes releases, with the date each comes into force. A follower reports what it runs, and is non-compliant from the first release it misses. In a federation, a new codex reaches every quarter at the same moment (I-FED-3).

**Splitting and merging.** A realm runs one codex in all its quarters, so a split makes separate realms: a group of quarters secedes and forms a realm of its own. Secession cannot be blocked, even when the capital is down. It withdraws the quarter's open federal votes on both sides, and money already swept is still booked. The leaving realm takes a new id for its own layer, because a layer's id belongs to one realm. A merge is a realm joining another realm's capital, and it takes the capital's whole codex. Who decides a split or a merge is for each realm's legislation.

## Codex

A **codex** is any code that turns legislation into logic a GGG-compliant GOS can run. It is a table with two dimensions: each row is a layer and each column a subject matter, such as tax or social security. A cell is one layer's legislation on one subject matter, called a chapter. Most cells are empty, because few layers legislate on every subject matter. Reading down a column gives every source's word on that subject matter, the realm's own last.

The codex names its subject matters; to GGG they are opaque text. A subject matter is not a domain: a chapter uses whatever operations the legislation needs, in any domain. Social security legislation, for example, uses identity and membership (domain 1) to know who is covered and finance (domain 4) to collect contributions and pay benefits.

## Permissioning

Most operations need a permission, such as `attribute.review`. A member holds one directly, through their department, or through a **profile**: a named set of permissions, which a seat can carry. A missing permission gives a `Forbidden` error that can name it. Some reads need none: anyone, signed in or not, reads a realm's proposals with their tallies and the links between them, which codex it runs, and its legislation. Who voted how on a proposal is for its members, with `realm.data_view`. Holding a permission is not always enough, because the realm's rules may still require a vote. An **agent**, such as an AI assistant, may hold a seat only with a supervisor who holds a non-agent seat in the same body (I-ORG-3), and never signs an act of office, such as a verdict or an entitlement decision (I-ORG-4). A **banned** member can only read public data and their own records (I-ID-4). A **suspended** member keeps what concerns only themselves, and until reinstated holds none of the powers of their profiles and seats and does not vote (I-ID-15). Nobody decides a matter that concerns them: an official never reviews their own identity, a judge never hears their own dispute, and a treasurer never pays themselves (I-ALL-3).

## Private content

Private content, such as personal data, is kept encrypted.

- **Encrypted before it arrives.** The realm stores only where the encrypted content lives, its hash, and, for each person allowed to read it, a copy of the document's key locked for that person (I-PRV-1).
- **Sharing is an operation.** Giving someone a key needs a permission and is recorded as an event (I-PRV-2). A share can record its legal basis and purpose, and whether the data is of a special category such as health, as EU data-protection law asks.
- **Access can end.** Keys can be revoked and a document deleted with all its keys. Revoking stops future reading only.
- **Publishing is explicit.** A document becomes public only when published, in clear, optionally in an official journal (I-PRV-4).
- **Records hold no secrets.** A request or message that carries personal data refers to an encrypted document (I-ALL-5). The audit log leaves out secrets such as invite codes.
- **A filing's details go to its department.** Its subject is in clear for whoever routes filings; its details and its messages are encrypted for the filer and the members of the department it is with, and who filed is private too when its procedure says so. When it moves on, someone who can read it shares it: the department it leaves or, for a filing routed after it was made, its filer.
- **Sealed until opened.** Court evidence stays encrypted, and a sealed bid shows no price until revealed (I-PRC-1).

Certified attributes are the one exception: they are stored in clear, but only the person, their reviewers and the codex can read them (I-PRV-5).

## Operations

```mermaid
flowchart TD
    A["Member, or a delegate acting for one"] --> B["Operation<br>ggg_noun_verb"]
    B -- missing permission --> F["Error: Forbidden"]
    B --> R{"The realm's rules decide"}
    R -- allowed now --> D["Change made"]
    R -- needs a decision --> P["Proposal filed"]
    P --> V{"Members vote"}
    V -- accepted --> X["Change made, at once<br>or on its set date"]
    V -- rejected or expired --> N["Nothing changes"]
    D --> E[("Every change is recorded<br>as an event in the audit log")]
    X --> E
```

Everything happens through **operations**, the methods of `ggg.did`, named noun then verb, such as `ggg_proposal_vote` or `ggg_budget_draft`. Reads never change anything. An operation either succeeds or returns an error, and a refusal can name the permission that was missing.

**Decisions.** When the realm's rules reserve a change for a decision, the operation files a **proposal** instead of making the change. The members entitled to vote, in the whole realm or in one department, decide it under a threshold and quorum fixed when voting opens (I-GOV-3). In an Indian village assembly, for example, every adult in the village takes part. An accepted proposal takes effect at once, or on a date set when it was filed (I-GOV-5). Filling a seat, by an appointment or by an invite that carries it, is the decision of the seat's department (I-ORG-13).

**Delegation.** A member can let a delegate act for them, limited to chosen groups of operations and to a period. Some operations still wait for the member's own approval each time. [`delegation.json`](delegation.json) lists the groups a grant can name and puts every operation in a tier: it runs at once under a grant, asks the member each time, only the member or the founder can do it, or it needs no grant.

**Legislation.** The codex attaches rules to operations. A realm can also take legislation from other realms, such as its region or its country, when both sides agree by vote, and GGG records whether it runs the latest release in force.

**Records.** Every change is recorded as an **event**: what was done, by whom, for whom and under which grant (I-ALL-4). Private documents are encrypted, and only people given a key can read them.




## Tasks

A **task** is an operation scheduled for later, such as a status change on a set date. It runs with the authority of whoever scheduled it. Every check and rule runs again at that time, so the task follows the legislation then in force (I-EXT-5).

## Onboarding / status

A new realm starts in **setup**: the founder named by its host configures it without votes. Launching moves it to **alpha**, and the later stages are beta, production, deprecation and terminated. After launch, every change follows the realm's rules (I-ADM-2).

## Rules

Every GOS keeps these rules, whatever its realm's legislation says. Where GGG leaves a choice to the realm, a rule says that legislation sets it, and the GOS applies that choice as made. A sentence elsewhere on this page that states a rule is followed by the rule's number.

Each rule has a number, such as I-GOV-3, and keeps it for good. A number is never used again, so some are missing.

**Every domain**
- **I-ALL-1:** Every operation checks its permission and these rules in the same way, whoever calls it: a member, a delegate, an agent, the codex, a task or an accepted proposal.
- **I-ALL-2:** No vote, codex or anything a GOS adds weakens one of these rules. Legislation may add rules of its own.
- **I-ALL-3:** Nobody decides a matter that concerns them, such as one they filed, one filed for them, or one in which a body where they hold a seat is a party.
- **I-ALL-4:** Every change is recorded as an event: what was done, by whom, for whom and under which grant.
- **I-ALL-5:** Personal data never appears in clear in public records, in a token's metadata or in the audit log. A request or message that carries personal data refers to an encrypted document.
- **I-ALL-6:** An operation that fails changes nothing.
- **I-ALL-7:** An act of office records who signed it and, when a delegate prepared it, the delegate and the grant. A credential carries the same in its header.

**1. Identity and membership**
- **I-ID-1:** A user is the principal that signs their calls. Nobody acts for another user except under a grant.
- **I-ID-2:** An invite gives at most the profile, department and position it names, at most `max_uses` times, and never once it has expired or been revoked.
- **I-ID-3:** Nobody gives anyone a profile that holds a permission they do not hold themselves.
- **I-ID-4:** A banned member can only read public data and their own records.
- **I-ID-5:** A user's private data is read only by them and by those they share it with.
- **I-ID-6:** A grant covers an operation only if it names the operation's group and the grantor could make the call at that moment. It lasts at most what `delegation.json` allows its groups.
- **I-ID-7:** A delegate acts only between the grant's start and its expiry, and only while the grant is active.
- **I-ID-9:** An identity or attribute counts for nothing once rejected or past its expiry date. Legislation sets what a verified one means.
- **I-ID-10:** A delegate's call runs at once, asks the member each time, or is refused, as its tier in `delegation.json` says. A proposal with an action always asks.
- **I-ID-11:** A pending action runs at most once, exactly as filed, and only on its grantor's own approval, within 24 hours of filing and while its grant still covers it.
- **I-ID-12:** Launch ends the `setup` group of every grant, and a grant left with no group ends. Only the founder launches, never under a grant.
- **I-ID-13:** No delegate votes on a proposal that it, or another delegate of the same member, filed or prepared under a grant. The member votes on it as usual.
- **I-ID-14:** A proposal filed under a grant runs once accepted, even after the grant expires, but only if the grant still covers the call and the member has not revoked it.
- **I-ID-15:** A suspended member keeps what concerns only themselves, and until reinstated holds none of the powers of their profiles and seats and does not vote.

**2. Departments and organizations**
- **I-ORG-1:** A member holds a department's permissions only through a seat in it, or through a seat in a department it has granted authority to.
- **I-ORG-2:** A position never has more active appointments than its `headcount`.
- **I-ORG-3:** An agent may hold a seat only with a supervisor who holds a non-agent seat in the same body.
- **I-ORG-4:** An agent never signs an act of office, such as a verdict or an entitlement decision: any update in the `sign` group of `delegation.json`.
- **I-ORG-5:** A department's policy has m at least 1 and at most n, and every veto holder holds a seat in the department.
- **I-ORG-6:** The root department always exists, even with every seat empty, and is never deleted.
- **I-ORG-7:** A department's positions and policy change only by the realm's rules, and an organization's representatives only by its admins.
- **I-ORG-8:** Nobody acts for a suspended or dissolved organization.
- **I-ORG-9:** An organization's `kind` is what it declares, `Other` when it gives none. The realm does not check it, so it proves nothing.
- **I-ORG-10:** A change is the decision of the department that owns what it changes, such as a fund, seat or contract, else of the root, which may decide it in every case.
- **I-ORG-11:** Creating or deleting a department is the decision of its parent. Moving it is the decision of the lowest department that is, or is above, both its old and its new parent.
- **I-ORG-12:** A change to members, profiles or roles is the decision of the department its call names, which must hold the permission, or of the root when it names none.
- **I-ORG-13:** Filling a seat, by an appointment or by an invite that carries it, is the decision of the seat's department.
- **I-ORG-14:** The root department may decide anything that any department may decide, courts included, and its decision stands over theirs.
- **I-ORG-15:** The root decides only by a decision of its own, made in its seats under its policy and recorded as every decision is.
- **I-ORG-16:** Legislation cannot take a department, or a matter, out of the root's reach.
- **I-ORG-17:** The root may hand its powers to departments, and may leave all its own seats empty.
- **I-ORG-18:** Nobody inherits the powers of an empty root: those it did not hand over are lost, and a vote of all members does not take them over.
- **I-ORG-19:** Before an act leaves no one able to act in the root's seats, the GOS warns whoever is doing it that the powers the root did not hand over will be lost, and says who could fill the root again, or that nobody could. A vote of all members cannot.

**3. Governance**
- **I-GOV-1:** An accepted proposal carries out exactly the action voted on, and only once.
- **I-GOV-2:** A vote counts only from a member entitled to vote when the vote opened and still entitled when they vote.
- **I-GOV-3:** A proposal passes only if, when its vote ends, the quorum is met and the yes votes meet the threshold, under the rule fixed when the vote opened (`Proposal.threshold` in `ggg.did`).
- **I-GOV-4:** A contract under a mandate ends within the mandate's term, and its value stays within the mandate's `max_value`, in the same token. Legislation sets what the mandate's `scope` allows.
- **I-GOV-5:** A proposal's action takes effect on acceptance, or at its `effective_at`, which lies after the filing, is fixed at creation and never moves.
- **I-GOV-6:** An accepted proposal with an action and an `effective_at` still ahead is `ExecutionScheduled` and runs then, not before. A motion has nothing to run and stays `Accepted`.
- **I-GOV-7:** A vote ends at its deadline, or once every eligible member has voted. After it ends, no vote is cast or changed.
- **I-GOV-8:** `ggg_proposal_stop` ends a proposal whose execution is scheduled, as `Withdrawn`, by the decision of the department the proposal is scoped to, the root for a realm-wide one.
- **I-GOV-9:** A proposal's action and links are fixed when it is filed. To change it, its proposer withdraws it and files a new one that replaces it.
- **I-GOV-10:** A proposal has at most 16 links, each naming an existing proposal once. It replaces only a withdrawn proposal filed for the same member, which no other proposal replaces yet.
- **I-GOV-11:** The other side of every link is readable: `ggg_proposal_get` names the proposal that replaces this one, and `ggg_proposal_linked_from` lists every proposal that links to it.
- **I-GOV-12:** A GOS runs an accepted action at `ggg_proposal_finalize`, at `ggg_proposal_execute`, or by itself when the vote ends. Whichever it does, the action runs once.
- **I-GOV-13:** A department's proposal carries only decisions of that department or one below it, and the root's also a court's. A realm-wide one carries any but those an empty root did not hand over (I-ORG-18). Each is checked at filing and when it runs.
- **I-GOV-14:** Under a majority of the votes cast, a tie in a first vote that met its quorum goes to a second vote, where the casting vote decides a tie.
- **I-GOV-15:** A proposal has at most 16 tags, each 1 to 64 code points, compared exactly and never normalised. Its tags change only while it is a draft, and are not voted on.
- **I-GOV-16:** An amendment changes only a contract's value, split and dates. It never changes a terminated or fulfilled contract, nor sets the value below what was paid, and every amendment is kept.
- **I-GOV-17:** A proposer may make a proposal's rule stricter than its scope's default, never weaker. A proposal that an operation files by itself takes the default, and legislation may require a stricter one.
- **I-GOV-18:** A vacancy never makes a department's vote easier: its threshold, and under a majority of the votes cast its quorum, count over its policy's n, not the seats filled.
- **I-GOV-19:** A tie never passes by itself: only the casting vote's yes accepts it. The casting vote is the realm's or a department head's, fixed when the vote opens.
- **I-GOV-20:** A veto holder's no rejects their department's own proposal, whatever the count. It does not stop the root deciding in that department's place.
- **I-GOV-21:** A proposal whose vote ends after its `effective_at` is `Expired`, whatever was decided, and never runs.
- **I-GOV-22:** Under m of n, a department's vote also ends as soon as the threshold and the quorum are met and every veto holder has voted, none against.
- **I-GOV-23:** A contract belongs to the executor of its mandate, else to the requester of its tender, else to the root.
- **I-GOV-24:** A contract's split names each fiscal period once, at most 64 of them, and its amounts add up to the contract's value.

**4. Finance**
- **I-FIN-1:** In every transaction of the ledger, the debits equal the credits.
- **I-FIN-2:** Money leaves a fund only by a transfer that the fund's owner decided, such as a payment or a payroll, or by a quarter's sweep under its capital's rules.
- **I-FIN-3:** An invoice is `Paid` only when the token's ledger shows its amount in the account it is paid into.
- **I-FIN-4:** An adopted budget line, allocation rule or tax policy never changes. A change adopts a new one that replaces it.
- **I-FIN-5:** A closed fiscal period takes no new ledger entries. A correction goes into a new report that supersedes the earlier one.
- **I-FIN-6:** The realm never moves a member's own money, except by `ggg_token_force_transfer` under a court order, on a token the realm issues.
- **I-FIN-7:** An invoice has at least one item, its items sum to its amount, which is never negative, and an item is added only to a `Pending` invoice.
- **I-FIN-8:** `Treasury.debt_outstanding` is the sum of the active loans' `outstanding`, and a repayment never exceeds a loan's.
- **I-FIN-9:** What is left on an adopted expense line, planned minus reserved, committed and actual, is never negative.
- **I-FIN-10:** A transfer with a due date is `Scheduled`: owed, with no money moved, until `ggg_transfer_pay` pays it. Its due date never moves, and only a decision cancels it.
- **I-FIN-11:** The payments on a contract never exceed its value. A scheduled transfer counts; a failed or cancelled one does not.
- **I-FIN-12:** Once a fund has an adopted budget for a period, each transfer from it is charged to the expense line of its category, and refused when that line cannot cover it.

**5. Assets**
- **I-AST-1:** A credential is issued only by an organization that holds an active entitlement to issue it, and by someone who holds a seat in that organization.
- **I-AST-2:** A token that is not transferable changes owner only by a court order.
- **I-AST-3:** Once an organization's entitlement to issue credentials is revoked, it issues none under it. Legislation sets what becomes of those already issued.
- **I-AST-5:** A parcel has exactly one owner.
- **I-AST-6:** A parcel lies in at most 8 zones, each one the realm defines and named once.

**6. Entitlements**
- **I-LIC-2:** Only an `Active` entitlement, before its expiry date, counts for anything.
- **I-LIC-3:** A request's `extension_limit` is set once, and its due date never moves past it. A decided request is final.
- **I-LIC-4:** An entitlement for a parcel names the parcel when applied for and keeps it. Its decision sees the parcel's zones, so legislation on a zone reaches it.

**7. Justice**
- **I-JUS-2:** Only the judges assigned to a case issue its verdict, and only an appeal or a decision of the root overturns it.
- **I-JUS-3:** An appeal goes to a court that ranks above the court that issued the verdict, by default its parent.
- **I-JUS-4:** A penalty is carried out only once its verdict is final: no appeal is pending and the appeal window has passed.
- **I-JUS-5:** An organization runs a court only while it holds an active entitlement to operate one.

**8. Procurement**
- **I-PRC-1:** A sealed bid shows no price or score to anyone, the requester included, until the bids are revealed after the tender closes.
- **I-PRC-3:** The award goes to the best-scored revealed bid under the published rubric, or the reason for choosing another is recorded.
- **I-PRC-4:** Bids are taken only between the tender's opening and its close.
- **I-PRC-5:** A tender has at most 64 lots. A bid prices one lot, and each lot is awarded or left void on its own, with its own contract.
- **I-PRC-6:** Of a framework agreement, the realm checks only what it holds: a known holder that is not itself, and a party among the winners listed. The rest is the realm's claim.

**9. Quarters and federation**
- **I-FED-1:** A user is a member of exactly one home quarter, and a guest in the others.
- **I-FED-2:** A federal vote passes only by its rule, fixed when it opens, over a leg from every quarter or member realm that votes, unless the rule says what a missing leg counts as.
- **I-FED-3:** Every quarter runs its realm's codex. A quarter not ready when the codex switches is `NonCompliant` until it installs it.
- **I-FED-4:** A capital takes a quarter's calls only from a registered quarter.
- **I-FED-5:** A quarter records at most one sweep per rule and treasury epoch, and every attempt sends the same ledger transfer, so its money moves at most once.
- **I-FED-6:** A sweep with no answer within the ledger's deduplication window is `NeedsCheck` and is never sent again. A decision of the swept fund's owner settles it.
- **I-FED-7:** A sweep is booked exactly once on each side, both naming it and keeping its block. The capital books only a `Sent` sweep that a registered quarter reports.
- **I-NEST-1:** A link between realms is active once both sides have voted, or the follower alone when the source runs no realm. Either side ends it by its own vote.
- **I-NEST-2:** A realm never takes legislation from itself, directly or through other realms. Both votes check it, and a realm that cannot be read fails the check.
- **I-NEST-3:** Linked realms call each other only between their capitals. A realm takes a link's notices and reports only from the capital at its other side, and a report only over an active link.

**10. Codex, notifications and audit**
- **I-EXT-2:** A codex does only what its manifest declares.
- **I-EXT-3:** A codex is installed only if the realm's trust policy accepts it, or a decision of the realm names its checksum. During setup the founder's own approval counts as that decision.
- **I-EXT-4:** The audit log is append-only: no event is edited or deleted. Old events may move to archives, which still answer `ggg_events`.
- **I-EXT-5:** A task runs with the authority of whoever scheduled it, never as the realm's controller, under the rules in force when it runs. A refused task ends `Failed` and changes nothing.
- **I-EXT-6:** The realm takes an outside body's word only through someone who enters it: a dispatch is confirmed, and a report entered, by someone who holds that permission.
- **I-EXT-7:** An install from a registry that names a checksum runs only if the codex's files have that checksum.

**11. Realm setup**
- **I-ADM-1:** Only the host calls `ggg_host_install` and `ggg_host_infrastructure`, and only during setup. `ggg_host_install` runs once.
- **I-ADM-2:** During setup only the founder configures the realm, without votes. After launch, every change follows the realm's rules.
- **I-ADM-3:** A realm upgrades only to exactly the module its hash names, and only if its trust policy accepts it.
- **I-ADM-4:** A realm's time zone is an IANA name, `UTC` until it sets one. It never comes from legislation or from a sync source.

**12. Private content**
- **I-PRV-1:** The realm stores private content only encrypted: where it lives, its hash, and, for each person allowed to read it, a copy of its key locked for that person.
- **I-PRV-2:** Giving or taking back a key, or seeing who holds the keys of a scope, needs a permission. Every key given is recorded as an event.
- **I-PRV-3:** A key envelope is returned only to the principal it was locked for.
- **I-PRV-4:** A document becomes public only when published: anyone then reads its public copy, in clear, without signing in. Without a key, nothing else of it can be read.
- **I-PRV-5:** Certified attributes are the one exception to I-PRV-1: they are stored in clear, but only the person, their reviewers and the codex can read them.

## Examples

**A democratic vote.** A town decides whether to spend more on its parks.

1. A member files a proposal with `ggg_proposal_create`. Its action calls `ggg_budget_amend` to raise the parks budget line.
2. `ggg_proposal_open` starts the vote. Who may vote, the threshold and the quorum are fixed now.
3. Members vote yes, no or abstain with `ggg_proposal_vote`, themselves or through a delegate.
4. After the deadline, `ggg_proposal_finalize` counts the votes. The proposal passes if enough members voted (the quorum) and enough voted yes (the threshold).
5. `ggg_proposal_execute` amends the budget, at once or on the date set in the proposal.

Every step is recorded as an event.

## License

GGG is released under the [MIT License](LICENSE).
