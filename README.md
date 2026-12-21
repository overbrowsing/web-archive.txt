# web-archive.txt

## Overview

*web-archive.txt* is a protocol for web archives to declare their scope and access. It defines a human- and machine-readable plain-text descriptor, published via the Well-Known URI pattern ([RFC8615](https://rfc-editor.org/info/rfc8615)), that gives web archives a consistent way to publish identity, scope and access interfaces while enabling discovery and verification of programmatic endpoints.

## Installation

   1. Clone the repository:

      ```bash
      git clone https://github.com/overbrowsing/web-archive.txt.git
      cd web-archive.txt
      ```

## Usage

A specification validator is provided to verify conformance of a *web-archive.txt* descriptor with the schema. It validates TOML structure, applies versioned schema rules, reports errors with location information, and can verify declared API endpoints.

![web-archive.txt validator running in a terminal](assets/media/images/cli.gif)

   1. Validate a target *web-archive.txt*:

      ```bash
      # Mac / Linux
      ./validate path/to/web-archive.txt

      # Windows
      node bin/cli.js path/to/web-archive.txt
      ```

   2. Validate a target *web-archive.txt* against a version of the specification (e.g. v0.1):

      ```bash
      # Mac / Linux
      ./validate path/to/web-archive.txt --0.1

      # Windows
      node bin/cli.js path/to/web-archive.txt --0.1
      ```

## Why *web-archive.txt*?

Web archives exist as a constellation of "[siloed nodes](http://dlib.org/dlib/november15/vandesompel/11vandesompel.html)", with identity, scope, governance, and access often opaque or reliant on ad hoc knowledge. As systems evolve, aggregators and web archive registries can degrade, concentrating visibility in a few web archives. Our proposal, *web-archive.txt*, provides a decentralised way for each web archive to publish a standard, human- and machine-readable descriptor, making the web archiving landscape more findable, accessible, interoperable, and reusable ([FAIR](https://go-fair.org/fair-principles)).

## *web-archive.txt* Specification

> [!NOTE]
> **[→ *web-archive.txt* Specification v0.1](specification/v0.1/specification.md)**

*web-archive.txt* descriptors are written in [TOML](https://toml.io), prioritising human readability while remaining fully machine-parseable. Native support for comments allows web archives to include additional implementation context without affecting interoperability.

### Example *web-archive.txt*

The following is a complete *web-archive.txt* descriptor for the [UK Government Web Archive (UKGWA)](https://nationalarchives.gov.uk/webarchive) ([available here](registry/ukgwa/web-archive.txt)):

```toml
version = "0.1"
last_updated = "2026-09-30"

[archive]
id = "ukgwa"
name = [ "UK Government Web Archive", { alt = "UKGWA" } ]
established = "2003"
website = "https://nationalarchives.gov.uk/webarchive"
email = "webarchive@nationalarchives.gov.uk"

[archive.organisation]
name = [ "The National Archives", { alt = "TNA" } ]
type = "national_archive"
location = [ "GB" ]
website = "https://nationalarchives.gov.uk"

[archive.scope]
crawl = [ "selective", "event", "thematic" ]
authority = { type = "public_record", documentation = "https://legislation.gov.uk/ukpga/Eliz2/6-7/51/contents" } # Public Records Act 1958 (6 & 7 Eliz. 2 c. 51)
coverage = "1996-01-01/.." # Began capturing in 2003; backfilled coverage to 1996 by the Internet Archive
domains = [ ".gov.uk" ] # The eu-exit collection covers EU law sources (e.g. eur-lex.europa.eu) as they stood at the end of the Brexit transition period
collections = [
  { id = "ukgwa", name = "UK Government Web Archive", coverage = "1996-01-01/.." },
  { id = "eu-exit", name = "EU Exit Web Archive", coverage = "2018-09-01/2020-12-31" } # Earliest capture seen 2018-09-23; final EUR-Lex captures on 31 December 2020 (IP completion day)
]

[api]
rate_limit = false # IP address whitelisting can be requested for high-volume access

[api.memento]
timemap = { endpoint = "https://webarchive.nationalarchives.gov.uk/{collection}/timemap/json/{url}", access = "online" }
timegate = { endpoint = "https://webarchive.nationalarchives.gov.uk/{collection}/{datetime}/{url}", access = "online" }

[api.cdx]
query = { endpoint = "https://webarchive.nationalarchives.gov.uk/{collection}/cdx?url={url}", access = "online" }

[replay]
rewritten = "https://webarchive.nationalarchives.gov.uk/{collection}/{datetime}/{url}"
no_toolbar = "https://webarchive.nationalarchives.gov.uk/{collection}/nobanner/{datetime}/{url}"
raw = "https://webarchive.nationalarchives.gov.uk/{collection}/{datetime}id_/{url}"
```

## Publishing a *web-archive.txt*

A conforming web archive **SHOULD** publish its descriptor in accordance with [RFC8615](https://rfc-editor.org/info/rfc8615), Well-Known URIs.

```text
/.well-known/web-archive.txt
```

Web archives **MAY** additionally advertise the descriptor using an HTTP `Link` header:

```http
Link: </.well-known/web-archive.txt>; rel="service-desc"
```

## Registry

Few web archives yet publish a *web-archive.txt* descriptor, leaving no common means of discovering what web archives exist, what they collect or how they may be queried.

This registry provides that interim record. Compiled from public sources and verified against live endpoints, it describes web archives worldwide in a single machine-readable form, maintained in [`registry/`](registry/).

It also served as the empirical basis for the [specification](specification/v0.1/specification.md): its fields were derived from, and tested against, the practices of existing web archives.

To be listed, or to update an entry, publish a *web-archive.txt* descriptor at `/.well-known/web-archive.txt` on your domain, then submit a [pull request](https://github.com/overbrowsing/web-archive.txt/pulls).

| Web archive                                                                                                             | Organisation                                                                                    | Type               | ID     | IIPC member |
|-------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|--------------------|--------|:-----------:|
| 🇺🇸 [Alabama State Archives](registry/adah/web-archive.txt)                                                               | Alabama Department of Archives and History                                                      | State Archive      | adah   |             |
| 🏴 [archive.today (archive.ph)](registry/at/web-archive.txt)                                                             | Unknown                                                                                         | Commercial         | at     |             |
| 🇵🇹 [Arquivo.pt](registry/arq/web-archive.txt)                                                                            | Foundation for National Scientific Computing / Foundation for Science and Technology (FCCN/FCT) | Research Institute | arq    | ✓           |
| 🇦🇺 [Australian Web Archive](registry/awa/web-archive.txt)                                                                | National Library of Australia                                                                   | National Library   | awa    | ✓           |
| 🇨🇦 [BAnQ Web Archiving](registry/banq/web-archive.txt)                                                                   | Bibliothèque et Archives nationales du Québec                                                   | State Library      | banq   | ✓           |
| 🇩🇪 [Bavarian State Library Web Archive (BSB)](registry/bsb/web-archive.txt)                                              | Bavarian State Library                                                                          | State Library      | bsb    |             |
| 🇪🇬 [BibAlex](registry/ba/web-archive.txt)                                                                                | Bibliotheca Alexandrina                                                                         | National Library   | ba     | ✓           |
| 🇮🇹 [BNCF Web Archive](registry/bncf/web-archive.txt)                                                                     | National Central Library of Florence                                                            | National Library   | bncf   |             |
| 🇫🇷 [BnF Web Archives (BnF)](registry/bnf/web-archive.txt)                                                                | Bibliothèque nationale de France                                                                | National Library   | bnf    | ✓           |
| 🇺🇸 [California Digital Library Web Archiving Service (WAS)](registry/cdlwa/web-archive.txt)                              | California Digital Library                                                                      | University         | cdlwa  | ✓           |
| 🇨🇦 [Canadian Government Information PLN Web Archive (CGI DPN)](registry/cgipln/web-archive.txt)                          | Canadian Government Information Digital Preservation Network                                    | University         | cgipln |             |
| 🇨🇭 [CERN Web Archive](registry/cern/web-archive.txt)                                                                     | European Organization for Nuclear Research (CERN)                                               | Research Institute | cern   |             |
| 🇨🇱 [Chilean Web Archive (Archivo de la Web Chilena)](registry/cwa/web-archive.txt)                                       | National Library of Chile                                                                       | National Library   | cwa    | ✓           |
| 🇺🇸 [Columbia University Libraries Web Archives](registry/culwa/web-archive.txt)                                          | Columbia University Libraries                                                                   | University         | culwa  | ✓           |
| 🇺🇸 [Common Crawl](registry/cc/web-archive.txt)                                                                           | Common Crawl Foundation                                                                         | Nonprofit          | cc     | ✓           |
| 🇺🇸 [Congressional & Federal Web Harvests (NARA Web Harvests)](registry/nara/web-archive.txt)                             | National Archives and Records Administration                                                    | National Archive   | nara   |             |
| 🇭🇷 [Croatian Web Archive (HAW)](registry/haw/web-archive.txt)                                                            | National and University Library in Zagreb                                                       | National Library   | haw    | ✓           |
| 🇭🇰 [CUHK Web Archive](registry/cuhk/web-archive.txt)                                                                     | CUHK University Archives                                                                        | University         | cuhk   |             |
| 🇨🇿 [Czech web archive (Webarchiv)](registry/webcz/web-archive.txt)                                                       | National Library of the Czech Republic                                                          | National Library   | webcz  | ✓           |
| 🇩🇰 [Danish Web Archive (Netarkivet)](registry/kbdk/web-archive.txt)                                                      | Royal Danish Library                                                                            | National Library   | kbdk   | ✓           |
| 🇺🇸 [Delaware Government Information Center](registry/dgic/web-archive.txt)                                               | Government Information Center                                                                   | Government         | dgic   |             |
| 🇸🇰 [Digital Resources – Web Harvesting and E-Born Content Archiving (DIP)](registry/slo/web-archive.txt)                 | University Library in Bratislava                                                                | State Library      | slo    | ✓           |
| 🇦🇹 [DILIMAG (Digital Literature Magazines)](registry/iza/web-archive.txt)                                                | Innsbruck Newspaper Archive (IZA)                                                               | University         | iza    |             |
| 🇪🇪 [Estonian Web Archive (Eesti Veebiarhiiv)](registry/ewa/web-archive.txt)                                              | National Library of Estonia                                                                     | National Library   | ewa    | ✓           |
| 🇪🇺 [European Union Web Archive](registry/euwa/web-archive.txt)                                                           | European Union                                                                                  | Government         | euwa   | ✓           |
| 🇺🇸 [Federal Depository Library Program Web Archive (FDLP Web Archive)](registry/fdlpwa/web-archive.txt)                  | United States Government Publishing Office                                                      | Government         | fdlpwa | ✓           |
| 🇺🇸 [Federal Reserve Bank of Minneapolis](registry/frbm/web-archive.txt)                                                  | Federal Reserve Bank of Minneapolis                                                             | Government         | frbm   |             |
| 🇫🇮 [Finnish Web Archive (Suomalainen verkkoarkisto)](registry/fwa/web-archive.txt)                                       | National Library of Finland                                                                     | National Library   | fwa    | ✓           |
| 🇩🇪 [German Bundestag Web Archive (Webarchiv des Deutschen Bundestages)](registry/dbtwa/web-archive.txt)                  | German Bundestag                                                                                | Government         | dbtwa  |             |
| 🇩🇪 [German National Library Web Archive (DNB Webarchiv)](registry/dnb/web-archive.txt)                                   | German National Library                                                                         | National Library   | dnb    | ✓           |
| 🏴 [Ghostarchive (Ghost Archive)](registry/ga/web-archive.txt)                                                           | Unknown                                                                                         | Commercial         | ga     |             |
| 🇨🇦 [Government of Canada Web Archive (Archives du Web du gouvernement du Canada)](registry/gcwa/web-archive.txt)         | Library and Archives Canada                                                                     | National Library   | gcwa   | ✓           |
| 🇬🇷 [Greek Web Archive (Αρχείο Ελληνικού Ιστού)](registry/nlg/web-archive.txt)                                            | National Library of Greece                                                                      | National Library   | nlg    | ✓           |
| 🇳🇱 [Greenpeace International](registry/gpi/web-archive.txt)                                                              | Greenpeace International                                                                        | Nonprofit          | gpi    |             |
| 🇺🇸 [Harvard Business School](registry/hbs/web-archive.txt)                                                               | Harvard Business School                                                                         | University         | hbs    |             |
| 🇺🇸 [Harvard Library Web Archiving Collection Service (WAX)](registry/wax/web-archive.txt)                                | Harvard Library                                                                                 | University         | wax    | ✓           |
| 🇮🇸 [Icelandic Web Archive (Vefsafn.is)](registry/iwa/web-archive.txt)                                                    | National and University Library of Iceland                                                      | National Library   | iwa    | ✓           |
| 🇫🇷 [INAthèque Web Archive (INAthèque L'archive du web)](registry/ina/web-archive.txt)                                    | National Audiovisual Institute                                                                  | Government         | ina    | ✓           |
| 🇺🇸 [Indiana State Library](registry/isl/web-archive.txt)                                                                 | Indiana State Library                                                                           | State Library      | isl    |             |
| 🇬🇧 [Institute of Chartered Accountants in England and Wales (ICAEW)](registry/icaew/web-archive.txt)                     | Institute of Chartered Accountants in England and Wales                                         | Nonprofit          | icaew  |             |
| 🇺🇸 [Internet Archive (Wayback Machine)](registry/ia/web-archive.txt)                                                     | Internet Archive                                                                                | Nonprofit          | ia     | ✓           |
| 🇺🇸 [Internet Archive Global Events](registry/iage/web-archive.txt)                                                       | Internet Archive                                                                                | Nonprofit          | iage   |             |
| 🇮🇱 [Israeli Internet Archive (הארכיון האינטרנטי הישראלי)](registry/iia/web-archive.txt)                                  | The National Library of Israel                                                                  | National Library   | iia    | ✓           |
| 🇺🇸 [Ivy Plus Libraries Web Collecting Program](registry/iplc/web-archive.txt)                                            | Ivy Plus Libraries Confederation                                                                | University         | iplc   |             |
| 🇳🇱 [KB Web Collection (Webcollectie)](registry/kbnl/web-archive.txt)                                                     | National Library of the Netherlands                                                             | National Library   | kbnl   | ✓           |
| 🇺🇸 [KDLA e-Archives Website Archives](registry/kdla/web-archive.txt)                                                     | Kentucky Department for Libraries and Archives                                                  | State Archive      | kdla   |             |
| 🇱🇻 [Latvian Web Archive (Latvijas tīmekļa vietņu arhīvs)](registry/lnb/web-archive.txt)                                  | National Library of Latvia                                                                      | National Library   | lnb    | ✓           |
| 🇺🇸 [Library of Congress Web Archive](registry/loc/web-archive.txt)                                                       | Library of Congress                                                                             | National Library   | loc    | ✓           |
| 🇩🇪 [Literature on the Web (Literatur im Netz)](registry/dla/web-archive.txt)                                             | German Literature Archive Marbach (DLA)                                                         | Research Institute | dla    |             |
| 🇱🇺 [Luxembourg Web Archive (Archives du web luxembourgeois)](registry/bnl/web-archive.txt)                               | National Library of Luxembourg                                                                  | National Library   | bnl    | ✓           |
| 🇲🇾 [Malaysian Government Web Archive (MyGWA)](registry/mygwa/web-archive.txt)                                            | National Archives of Malaysia                                                                   | National Archive   | mygwa  |             |
| 🇯🇵 [Megalodon (ウェブ魚拓)](registry/meg/web-archive.txt)                                                                | Affility Co., Ltd.                                                                              | Commercial         | meg    |             |
| 🇺🇸 [MT.Gov Web Archive](registry/mtgwa/web-archive.txt)                                                                  | Montana State Library                                                                           | State Library      | mtgwa  |             |
| 🇹🇹 [NALIS Web Archives (NWA)](registry/nalis/web-archive.txt)                                                            | National Library and Information System Authority                                               | National Library   | nalis  |             |
| 🇳🇱 [National Archives of the Netherlands (Nationaal Archief)](registry/nanl/web-archive.txt)                             | National Archives of the Netherlands                                                            | National Archive   | nanl   |             |
| 🇦🇼 [National Library of Aruba (Biblioteca Nacional Aruba)](registry/bna/web-archive.txt)                                 | National Library of Aruba                                                                       | National Library   | bna    |             |
| 🇨🇴 [National Library of Colombia (Biblioteca Nacional de Colombia)](registry/bnco/web-archive.txt)                       | National Library of Colombia                                                                    | National Library   | bnco   |             |
| 🇮🇪 [National Library of Ireland Web Archive (NLI Web Archive)](registry/nliwa/web-archive.txt)                           | National Library of Ireland                                                                     | National Library   | nliwa  | ✓           |
| 🇺🇸 [National Library of Medicine](registry/nlm/web-archive.txt)                                                          | National Institutes of Health                                                                   | National Library   | nlm    | ✓           |
| 🇷🇸 [National Library of Serbia (Народна библиотека Србије)](registry/nbs/web-archive.txt)                                | National Library of Serbia                                                                      | National Library   | nbs    | ✓           |
| 🏴󠁧󠁢󠁳󠁣󠁴󠁿 [National Records of Scotland Web Archive](registry/nrs/web-archive.txt)                                              | National Records of Scotland                                                                    | State Archive      | nrs    |             |
| 🇭🇺 [National Széchényi Library Web Archive (MNMKK OSZK Webarchívum)](registry/oszk/web-archive.txt)                      | National Széchényi Library                                                                      | National Library   | oszk   | ✓           |
| 🇳🇱 [Netherlands Institute for Sound and Vision (Beeld en Geluid)](registry/nisv/web-archive.txt)                         | Netherlands Institute for Sound and Vision                                                      | Nonprofit          | nisv   | ✓           |
| 🇺🇸 [New Jersey State Library](registry/njsl/web-archive.txt)                                                             | New Jersey State Library                                                                        | State Library      | njsl   |             |
| 🇺🇸 [New Mexico State Library State Government Website Archive](registry/nmsl/web-archive.txt)                            | New Mexico State Library                                                                        | State Library      | nmsl   |             |
| 🇺🇸 [New York Public Library](registry/nypl/web-archive.txt)                                                              | New York Public Library                                                                         | Nonprofit          | nypl   |             |
| 🇳🇿 [New Zealand Web Archive](registry/nzwa/web-archive.txt)                                                              | National Library of New Zealand                                                                 | National Library   | nzwa   | ✓           |
| 🇺🇸 [North Carolina State Government Website and Social Media Archives (NC Web Archives)](registry/ncgwa/web-archive.txt) | State Archives of North Carolina / State Library of North Carolina                              | State Archive      | ncgwa  |             |
| 🇳🇴 [Norwegian Web Archive (Nettarkivet)](registry/nwa/web-archive.txt)                                                   | National Library of Norway                                                                      | National Library   | nwa    | ✓           |
| 🇹🇼 [NTU Web Archiving System (NTUWAS)](registry/ntuwas/web-archive.txt)                                                  | National Taiwan University Library                                                              | University         | ntuwas |             |
| 🇸🇮 [NUK Web Archive (Spletni Arhiv NUK)](registry/nuk/web-archive.txt)                                                   | National and University Library of Slovenia                                                     | National Library   | nuk    | ✓           |
| 🇺🇸 [Oklahoma Department of Libraries](registry/odl/web-archive.txt)                                                      | Oklahoma Department of Libraries                                                                | State Library      | odl    |             |
| 🇰🇷 [Online Archiving & Searching Internet Sources (OASIS)](registry/oasis/web-archive.txt)                               | National Library of Korea                                                                       | National Library   | oasis  | ✓           |
| 🇵🇸 [Palestine Web Archive](registry/pwa/web-archive.txt)                                                                 | National Library of Palestine                                                                   | National Library   | pwa    |             |
| 🇺🇸 [Perma.cc](registry/perma/web-archive.txt)                                                                            | Harvard Law School Library Innovation Lab                                                       | University         | perma  |             |
| 🇵🇱 [Polish State Archives (NDAP)](registry/ndap/web-archive.txt)                                                         | Polish State Archives                                                                           | National Archive   | ndap   | ✓           |
| 🇰🇷 [Presidential Web Records (역대 대통령 웹기록)](registry/kpwr/web-archive.txt)                                             | Presidential Archives of Korea                                                                  | National Archive   | kpwr   |             |
| 🇬🇧 [PRONI Web Archive](registry/proni/web-archive.txt)                                                                   | The Public Record Office of Northern Ireland                                                    | State Archive      | proni  | ✓           |
| 🇶🇦 [Qatar National Library](registry/qnl/web-archive.txt)                                                                | Qatar National Library                                                                          | National Library   | qnl    |             |
| 🇧🇪 [Royal Library of Belgium Web Archive (BelgicaWeb)](registry/kbr/web-archive.txt)                                     | Royal Library of Belgium                                                                        | National Library   | kbr    | ✓           |
| 🇷🇺 [Russian National Digital Archive (ruarxive)](registry/rnda/web-archive.txt)                                          | Infoculture                                                                                     | Nonprofit          | rnda   |             |
| 🇺🇸 [Smithsonian Institution Archives](registry/sia/web-archive.txt)                                                      | Smithsonian Libraries and Archives                                                              | Research Institute | sia    | ✓           |
| 🇪🇸 [Spanish Web Archive (Archivo de la Web Española)](registry/swa/web-archive.txt)                                      | National Library of Spain                                                                       | National Library   | swa    | ✓           |
| 🇺🇸 [Stanford Web Archive Portal (SWAP)](registry/swap/web-archive.txt)                                                   | Stanford University Libraries                                                                   | University         | swap   | ✓           |
| 🇩🇪 [SWBregio](registry/bsz/web-archive.txt)                                                                              | Baden-Württemberg Library Service Center                                                        | State Library      | bsz    | ✓           |
| 🇺🇸 [Tennessee Government Web Archive](registry/tsla/web-archive.txt)                                                     | Tennessee State Library and Archives                                                            | State Archive      | tsla   |             |
| 🇺🇸 [The U.S. White House](registry/wh/web-archive.txt)                                                                   | The White House                                                                                 | Government         | wh     |             |
| 🇬🇧 [UK Government Web Archive (UKGWA)](registry/ukgwa/web-archive.txt)                                                   | The National Archives                                                                           | National Archive   | ukgwa  | ✓           |
| 🇬🇧 [UK Parliament Web Archive](registry/ukpwa/web-archive.txt)                                                           | UK Parliamentary Archive                                                                        | Government         | ukpwa  |             |
| 🇬🇧 [UK Web Archive (UKWA)](registry/ukwa/web-archive.txt)                                                                | UK Legal Deposit Libraries                                                                      | National Library   | ukwa   | ✓           |
| 🇺🇳 [UNESCO Web Archive](registry/unesco/web-archive.txt)                                                                 | United Nations Educational, Scientific and Cultural Organization                                | Government         | unesco |             |
| 🇺🇳 [United Nations](registry/un/web-archive.txt)                                                                         | United Nations                                                                                  | Government         | un     |             |
| 🇺🇳 [United Nations Office for the Coordination of Humanitarian Affairs](registry/ocha/web-archive.txt)                   | United Nations Office for the Coordination of Humanitarian Affairs                              | Government         | ocha   |             |
| 🇺🇸 [United States Holocaust Memorial Museum](registry/ushmm/web-archive.txt)                                             | United States Holocaust Memorial Museum                                                         | Government         | ushmm  |             |
| 🇺🇸 [University of California Berkeley](registry/ucb/web-archive.txt)                                                     | University of California, Berkeley                                                              | University         | ucb    |             |
| 🏴󠁧󠁢󠁳󠁣󠁴󠁿 [The University of Edinburgh, Heritage Collections](registry/uoe/web-archive.txt)                                     | The University of Edinburgh                                                                     | University         | uoe    |             |
| 🇨🇦 [University of Toronto](registry/uoft/web-archive.txt)                                                                | University of Toronto                                                                           | University         | uoft   |             |
| 🇺🇸 [UNT Web Archives (UNTWA)](registry/untweb/web-archive.txt)                                                           | University of North Texas Libraries                                                             | University         | untweb | ✓           |
| 🇪🇸 [The Web Archive of Catalonia (PADICAT)](registry/cat/web-archive.txt)                                                | Library of Catalonia                                                                            | State Library      | cat    | ✓           |
| 🇸🇪 [The Web Archive of the National Library of Sweden (Kulturarw3)](registry/kbse/web-archive.txt)                       | National Library of Sweden                                                                      | National Library   | kbse   | ✓           |
| 🇸🇬 [Web Archive Singapore (WebArchiveSG)](registry/wasg/web-archive.txt)                                                 | National Library Board                                                                          | National Library   | wasg   | ✓           |
| 🇨🇭 [Web Archive Switzerland (Webarchiv Schweiz)](registry/nbch/web-archive.txt)                                          | Swiss National Library                                                                          | National Library   | nbch   | ✓           |
| 🇯🇵 [Web Archiving Project (WARP)](registry/warp/web-archive.txt)                                                         | National Diet Library, Japan                                                                    | National Library   | warp   | ✓           |
| 🇨🇳 [Web Information Collection and Preservation (网络信息采集与保存)](registry/nlc/web-archive.txt)                         | National Library of China                                                                       | National Library   | nlc    | ✓           |
| 🇦🇹 [Webarchive Austria (Webarchiv Österreich)](registry/onb/web-archive.txt)                                             | Austrian National Library                                                                       | National Library   | onb    | ✓           |
| 🇺🇸 [Webenact (Rhizome Web Archive)](registry/rhiz/web-archive.txt)                                                       | Rhizome                                                                                         | Nonprofit          | rhiz   |             |
| 🇺🇳 [World Bank Group Web Archives](registry/wbg/web-archive.txt)                                                         | World Bank Group                                                                                | Government         | wbg    |             |
| 🇨🇦 [York University Digital Library (YUDL)](registry/yudl/web-archive.txt)                                               | York University Libraries                                                                       | University         | yudl   | ✓           |

### Using the registry

This registry **MAY** be used as an interim aggregator via [jsDelivr](https://jsdelivr.com), which serves the files from GitHub. The examples below show how. The [GitHub Contents API](https://docs.github.com/en/rest/repos/contents/) and `raw.githubusercontent.com` remain available as a fallback.


   1. Fetch a *web-archive.txt* descriptor from the registry (e.g. Internet Archive):

      ```bash
      REGISTRY="https://cdn.jsdelivr.net/gh/overbrowsing/web-archive.txt@main/registry"
      ARCHIVE="ia"

      curl -sL "$REGISTRY/$ARCHIVE/web-archive.txt"
      ```

   2. Fetch every *web-archive.txt* descriptor from the registry:

      ```bash
      REGISTRY="https://cdn.jsdelivr.net/gh/overbrowsing/web-archive.txt@main/registry"
      ARCHIVES=$(curl -sL "https://data.jsdelivr.com/v1/packages/gh/overbrowsing/web-archive.txt@main?structure=flat" | grep -o '/registry/[^/]*/web-archive.txt' | cut -d'/' -f3)

      echo "$ARCHIVES" | while read -r ARCHIVE; do
        curl -sL "$REGISTRY/$ARCHIVE/web-archive.txt"
      done
      ```

   3. Check which web archives that support the CDX Server API or Memento Protocol have archived a URI, and show the number of captures.

      ```bash
      REGISTRY="https://cdn.jsdelivr.net/gh/overbrowsing/web-archive.txt@main/registry"
      ARCHIVES=$(curl -sL "https://data.jsdelivr.com/v1/packages/gh/overbrowsing/web-archive.txt@main?structure=flat" | grep -o '/registry/[^/]*/web-archive.txt' | cut -d'/' -f3)
      URI="https://example.com"

      printf "\n%-14s %-12s %s\n%-14s %-12s %s\n" "Captures" "Source" "Web archive" "--------" "------" "-----------"

      echo "$ARCHIVES" | while read -r ARCHIVE; do
        DESCRIPTOR=$(curl -sL "$REGISTRY/$ARCHIVE/web-archive.txt")
        CDX=$(echo "$DESCRIPTOR" | awk '/^\[api\.cdx\]/{f=1;next} /^\[/{f=0} f' | grep 'access = "online"' | grep -o 'endpoint = "[^"]*"' | head -1 | cut -d'"' -f2)
        TIMEMAP=$(echo "$DESCRIPTOR" | grep '^timemap' | grep 'access = "online"' | grep -o 'endpoint = "[^"]*"' | head -1 | cut -d'"' -f2)
        if [ -n "$CDX" ]; then SOURCE="CDX"; ENDPOINT="$CDX"; elif [ -n "$TIMEMAP" ]; then SOURCE="TimeMap"; ENDPOINT="$TIMEMAP"; else continue; fi
        COLLECTION=$(echo "$DESCRIPTOR" | grep -o '{ id = "[^"]*"' | head -1 | cut -d'"' -f2)
        QUERY=${ENDPOINT//\{collection\}/"$COLLECTION"}
        QUERY=${QUERY//\{url\}/"$URI"}
        if [ "$SOURCE" = "CDX" ]; then
          CAPTURES=$(curl -sL -m 30 "$QUERY" | grep -cE '^[^ ]+ [0-9]{14} ')
        else
          CAPTURES=$(curl -sL -m 30 "$QUERY" | grep -oE 'rel="[^"]*memento[^"]*"|"timestamp": ?"[0-9]{14}"' | wc -l | tr -d ' ')
        fi
        NAME_LINE=$(echo "$DESCRIPTOR" | grep -m1 '^name =')
        NAME=$(echo "$NAME_LINE" | grep -o 'en = "[^"]*"' | cut -d'"' -f2)
        [ -z "$NAME" ] && NAME=$(echo "$NAME_LINE" | grep -o '"[^"]*"' | head -1 | tr -d '"')
        ALT=$(echo "$NAME_LINE" | grep -o 'alt = "[^"]*"' | cut -d'"' -f2)
        [ -n "$ALT" ] && NAME="$NAME ($ALT)"
        printf "%-14s %-12s %s\n" "$CAPTURES" "$SOURCE" "$NAME"
      done
      ```

## Credits

Developed by [Overbrowsing](https://overbrowsing.com) at the [Institute for Design Informatics, The University of Edinburgh](https://designinformatics.org).

## Citing

If you use, implement, or reference this project, please cite it as '*web-archive.txt*' and include clear attribution in publications, software, or documentation where appropriate.

## Licenses

*web-archive.txt* is licensed under [Apache 2.0](https://tldrlegal.com/license/apache-license-2-0-apache-2-0). For full licensing details, see the [LICENSE](/LICENSE) file.