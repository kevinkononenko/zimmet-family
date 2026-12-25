# The Zimmet Family

A documented family history, published at
**https://kevinkononenko.github.io/zimmet-family/**

The maternal ancestry of Carol Zimmet — four lines that began in the Bukovina,
in Galicia and in Grodno, and met in New York.

| Branch | Route |
|---|---|
| **Zimmet** | Podhajce, Galicia → Rădăuți, Bukovina → Chicago and Brooklyn → Leipzig → Queens |
| **Katz** | Sadagora → Rădăuți → Leipzig |
| **Goldin** | Grodno → Harlem → the Bronx → Queens |
| **Kantor / Makransky** | Russia → Manhattan |

## What the site contains

- **Fan** — an ancestor fan chart, six generations
- **Family** — descendant charts for every branch, as boxes and lines or as an outline
- **Records** — the primary documents, with the text as read from each original and a link to the archive
- **Timeline** — the story year by year, and the full chronology
- **Places** — where each generation lived, mapped
- **Findings** — what the records settled, what they overturned, and what is still open
- **1983 chart** — the ancestral blocks of the hand-drawn Katz/Saffro wall chart
- **Sources** — every record with its citation

## How it is built

One self-contained `index.html`. No build step, no dependencies, no tracking.
GitHub Pages serves it from the repository root.

## Evidence

Claims are graded on the site itself:

- **Documented** — a contemporary record read directly: civil registers, certificates, censuses, manifests, cemetery registers, headstones
- **Tree** — an online family tree with no source attached
- **Tradition** — family memory
- **1983 chart** — the hand-drawn family chart

Where sources disagree, both readings are given. Nothing is re-hosted: the
Sources page links to the archives themselves.

## Not indexed

Every page carries `<meta name="robots" content="noindex, noarchive">`, and
`robots.txt` asks archivers and AI-training crawlers to stay out. Search
engines are allowed to *crawl* — deliberately, since a crawler blocked by
`robots.txt` never reads the `noindex` and could still list a bare URL.

The site stays reachable to anyone with the link. It should not turn up in a
search for a relative's name.

## Living people

Living relatives appear by name only — no birth dates, no death dates, no
places, no addresses. The young children of the family are not named at all.
If you are on this page and would rather not be, open an issue on this
repository or contact the owner and you will be removed.

## Credit

Built on the Katz and Saffro family chart compiled by **Amrom Katz** and
**Yale Saffro** in July 1983, and on the FamilySearch tree maintained by
**Judy Zimmet**, who found the Cook County birth records that revealed the
family's American years.
