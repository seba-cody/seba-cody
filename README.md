<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img alt="Cody Peterson. Writer, researcher, builder. Homer’s Greek, depth psychology, and rain gutters in Las Vegas." src="assets/banner-light.png" width="100%">
</picture>

<p align="center">
  <a href="https://www.cody-peterson.com/"><img alt="cody-peterson.com" src="https://img.shields.io/badge/cody--peterson.com-1d1a16?style=flat-square&logo=astro&logoColor=white"></a>
  <a href="https://doi.org/10.5281/zenodo.21756761"><img alt="Homer dataset DOI 10.5281/zenodo.21756761" src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21756761-1682D4?style=flat-square&logo=zenodo&logoColor=white"></a>
  <a href="https://orcid.org/0009-0009-2028-0154"><img alt="ORCID 0009-0009-2028-0154" src="https://img.shields.io/badge/ORCID-0009--0009--2028--0154-a6ce39?style=flat-square&logo=orcid&logoColor=white"></a>
  <a href="https://profile.google.com/@alkyarchetype"><img alt="Google Search Profile" src="https://img.shields.io/badge/Google_Profile-%40alkyarchetype-4285F4?style=flat-square&logo=google&logoColor=white"></a>
  <a href="mailto:cody@seba.health"><img alt="Email cody@seba.health" src="https://img.shields.io/badge/cody%40seba.health-b0442a?style=flat-square&logo=maildotru&logoColor=white"></a>
</p>

Cody Peterson is a trickster. He wrote *The Shadow of a Figure of Light* (Chiron, 2024) and ‘The Iron Thūmos and the Empty Vessel’ (*Jung Journal*, 2026). Cody is also a high-school dropout and has been arrested more than twenty times. He got sober in 2013 and still hangs rain gutters for a living in Las Vegas. His favorite hobby is dissecting Homer’s Greek in search of a new psychology of value.

### How I use AI

- **Research.** I use Gemini, Claude Code, and Codex to search my digital library and my database of Homer’s Greek, fact-check quotations and references, test my arguments, suggest structural changes, and line-edit and copy-edit. The experiences, dreams and arguments are mine, and I take full responsibility for the writing.
- **Business.** City Seamless runs on AI agents. Jessica answers the phone and books estimate visits; other agents write proposals, order materials, file permits and track job costs. I still handle the sales.
- **Building.** I build with Gemini, Claude Code, and Codex. A couple dozen agents run side by side on one workstation, each on its own project, and I steer them from my phone and watch. The agents write the code; I decide what gets built and check that it works.

---

### Featured: open datasets

<table>
<tr><td>

**[Homeric Soul-Organ Relations](https://github.com/seba-cody/homeric-soul-organ-relations)** · <sub>Zenodo v1.3.1, 9 December 2026 · GitHub mirror · CC BY 4.0 (authored material); corpus files CC BY-SA</sub>

The most digital thing I’ve put out: open data on Homer’s words for the inner life. Token-level counts, 106 tables, 4,514 CTS-anchored rows, 1,070 governed adjudications, and an offline HTML reader covering the seven Homeric soul-organ nouns (*thūmos*, *kradiē*, *phrēn* and the rest) across the *Iliad* and *Odyssey*, with each bearer marked mortal, divine or other. Anyone can verify the full deposit offline with `python3 scripts/reproduce.py`.

<a href="https://doi.org/10.5281/zenodo.21756761"><img alt="Concept DOI 10.5281/zenodo.21756761" src="https://zenodo.org/badge/DOI/10.5281/zenodo.21756761.svg"></a> <a href="https://doi.org/10.5281/zenodo.25031717"><img alt="Version 1.3.1 DOI 10.5281/zenodo.25031717" src="https://img.shields.io/badge/v1.3.1-10.5281%2Fzenodo.25031717-1682D4?style=flat-square"></a>

</td></tr>
<tr><td>

**[Claim-and-Error Ledger for an AI-Assisted Homeric Research Programme](https://doi.org/10.5281/zenodo.24596949)** · <sub>Zenodo v1.0.0, 27 November 2026 · CC BY 4.0</sub>

An open audit trail recording AI-assisted philological claims, broken hypotheses, upstream corpus corrections, and verification outcomes across the Homeric research programme.

<a href="https://doi.org/10.5281/zenodo.24596949"><img alt="DOI 10.5281/zenodo.24596949" src="https://zenodo.org/badge/DOI/10.5281/zenodo.24596949.svg"></a>

</td></tr>
</table>

### What I’ve built

#### Seba Health

<table>
<tr>
<td width="50%" valign="top">

**[seba.health](https://www.seba.health/)**<br>
<sub>TypeScript · Cloudflare Workers, D1</sub>

A free depth psychology library and AI inquiry system: dream symbols, a concordance, the library shelves, a practitioner directory, and Sebastian, an AI dream guide.

</td>
<td width="50%" valign="top">

**Seba Dreams**<br>
<sub>Swift · SwiftUI · iPhone and iPad</sub>

A dream journal and AI guide. Write or speak a dream, see which images, people and places keep coming back, and talk it over with Sebastian. Coming to the App Store.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Seba Agent API](https://www.seba.health/docs/api/)**<br>
<sub>TypeScript · OpenAPI 3.1 · MCP</sub>

A read-only API over the library, concordance, directory and citation packets, so AI agents can cite their sources. An MCP server serves the same tools.

</td>
<td width="50%" valign="top">

**Oracle**<br>
<sub>TypeScript · Cloudflare D1, Vectorize</sub>

The retrieval layer behind Sebastian: a tiered knowledge-graph lookup over the library.

</td>
</tr>
</table>

#### Scholarship tools

<table>
<tr>
<td width="50%" valign="top">

**[Logoi](https://logoi.health/)**<br>
<sub>TypeScript · Greek, Latin, Hebrew and more</sub>

Ancient words and where they’re used. Read Greek, Latin, Hebrew and four more languages, look up a word, and see every place it’s used, with the book and dictionary named each time.

</td>
<td width="50%" valign="top">

**[Mythoi](https://mythoi.health/)**<br>
<sub>TypeScript · MCP</sub>

The world’s myths, with receipts. Motifs, tale types and traditions compared across cultures, every answer traced to the text it stands on.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Historiai](https://historiai.health/)**<br>
<sub>Python</sub>

A record of the old historians. Every claim carries its source.

</td>
<td width="50%" valign="top">

**[Anthropoi](https://anthropoi.health/)**<br>
<sub>SQL</sub>

How peoples have understood healing, ritual, the body and the soul. Same rule: every claim carries its source.

</td>
</tr>
</table>

#### City Seamless

[City Seamless Rain Gutter](https://cityseamless.com/), Las Vegas, since 2019, plus [patio covers](https://cityseamlesspatiocovers.com/) and [roofing](https://cityseamlessroofing.com/). I built all three sites, and I still handle the sales.

<table>
<tr>
<td width="33%" valign="top">

**Field Desk**<br>
<sub>Swift · iPad · Apple Pencil</sub>

Draw the gutter runs or the patio cover, price it, show the proposal and close on site. The job flows on to the job board, the crew calendars and the crew pages.

</td>
<td width="33%" valign="top">

**Jessica**<br>
<sub>AI phone receptionist</sub>

Answers the business line, books estimate visits and takes messages for the office.

</td>
<td width="33%" valign="top">

**Operations**<br>
<sub>Python · agent skills</sub>

The rulebook and skills our AI agents work from to book estimate visits, write proposals, order materials, file permits and track job costs.

</td>
</tr>
</table>

#### Ferrari CLI and the lanes

<table>
<tr>
<td width="50%" valign="top">

**Ferrari CLI**<br>
<sub>Swift · iPhone, iPad, Apple Watch, Mac</sub>

My terminal on every device, a GPL-3.0 fork of [VVTerm](https://github.com/vivy-company/vvterm). It adds voice input, replies read aloud, a Lanes view of what every agent is doing, a Notifications list with to-do cards, and a Questions tab. On the watch, one button takes a spoken request to the right lane.

</td>
<td width="50%" valign="top">

**The lanes**<br>
<sub>tmux · Gemini · Claude Code · Codex</sub>

One tmux session per project on my workstation, each with its own AI agent, a project card, a list of open items, and an inbox for handing work to another lane. They run side by side all day.

</td>
</tr>
</table>

#### 702 Alliance and websites

<table>
<tr>
<td width="50%" valign="top">

**[702 Alliance](https://702alliance.com/)**<br>
<sub>Static site · AI phone interviews</sub>

A free, hand-vetted network of locally owned businesses across the Las Vegas Valley. 702 numbered seats, one per business. Owners claim a seat and tell their story in a short phone interview with Neon, our AI interviewer.

</td>
<td width="50%" valign="top">

**Websites I built**<br>
<sub>Astro · Cloudflare Pages · WordPress</sub>

[City Seamless Rain Gutter](https://cityseamless.com/) · [City Seamless Patio Covers](https://cityseamlesspatiocovers.com/) · [City Seamless Roofing](https://cityseamlessroofing.com/) · [702 Alliance](https://702alliance.com/) · [cody-peterson.com](https://www.cody-peterson.com/) ([source](https://github.com/seba-cody/cody-peterson)) · [sebas.health](https://sebas.health/) · [Q Wellness & Family Chiropractic](https://qwellnesscenters.com/) · [Red Carpet Mobile Notary & Apostille](https://www.redcarpetnotaryvegas.com/)

</td>
</tr>
</table>

---

### Writing

- *[The Shadow of a Figure of Light: The Archetype of the Alcoholic and the Journey to Enlightenment](https://www.cody-peterson.com/book/).* Chiron Publications, 2024.
- *[The Iron Thūmos and the Empty Vessel: A Homeric Response to “Answer to Job”](https://doi.org/10.1080/19342039.2026.2670265).* Jung Journal: Culture & Psyche 20(3), 103–117, 2026. Open access.
- *[Taming Wild Beasts](https://doi.org/10.1080/19342039.2025.2487105).* Jung Journal: Culture & Psyche 19(2), 235–239, 2025. Active imagination, dreams, and the anima: a personal inquiry into the archetype of the Alcoholic and the alchemical images of recovery.
- *Alas, the Gods Aren’t Real: An Earthly Quest and the Discovery of Value.* Forthcoming in *Journal of Applied Arts & Health* 18(1).
- *[Learning to Feel](https://www.cody-peterson.com/writing/learning-to-feel/).* An essay on my site, 23 September 2026, on how I came to the Iron Thūmos essay.

**Talks.** “The Mystery of Compulsion: The Archetype of the Alcoholic and Recovery,” lecture 205, C.G. Jung-Institut Zürich (Küsnacht), online, 21 October 2025. “Dreamwork: Dreams and Symbols of Recovery,” a four-part series for Friendly Circle Berlin, April 2025. Upcoming: “Emptying or Bypass? Kenosis, Gethsemane, and the Value of a Grieving Soul,” AAR Western Region (Graduate Theological Union, Berkeley), March 2027. [All videos](https://www.cody-peterson.com/videos/).

Further Homeric philology and open-data papers are under review. A second book is underway.

[Research](https://www.cody-peterson.com/research/) · [Lectures](https://www.cody-peterson.com/videos/) · [Seba Editor Profile](https://www.seba.health/about/editor/) · [ORCID](https://orcid.org/0009-0009-2028-0154) · [Google Scholar](https://scholar.google.com/citations?user=a8xhFSgAAAAJ)

**Education.** Psychology (undergraduate), University of Utah. Incoming master’s student in clinical counseling, Adams State University, fall 2027.

### Stack

<p>
<img alt="Swift" src="https://img.shields.io/badge/Swift-1d1a16?style=flat-square&logo=swift&logoColor=F05138">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-1d1a16?style=flat-square&logo=typescript&logoColor=3178C6">
<img alt="Python" src="https://img.shields.io/badge/Python-1d1a16?style=flat-square&logo=python&logoColor=FFD43B">
<img alt="Astro" src="https://img.shields.io/badge/Astro-1d1a16?style=flat-square&logo=astro&logoColor=white">
<img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-1d1a16?style=flat-square&logo=cloudflare&logoColor=F38020">
<img alt="WordPress" src="https://img.shields.io/badge/WordPress-1d1a16?style=flat-square&logo=wordpress&logoColor=white">
<img alt="Gemini" src="https://img.shields.io/badge/Gemini-1d1a16?style=flat-square&logo=googlegemini&logoColor=8E75B2">
<img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-1d1a16?style=flat-square&logo=claude&logoColor=D97757">
<img alt="Codex" src="https://img.shields.io/badge/Codex-1d1a16?style=flat-square">
<img alt="tmux" src="https://img.shields.io/badge/tmux-1d1a16?style=flat-square&logo=tmux&logoColor=1BB91F">
</p>

<sub>Most repositories here are private. They run the sites above.</sub>
