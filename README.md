# DAML Assignment 2: K-pop Articles on English Wikipedia

## Research question and annotation task

This project asks: **What aspects of K-pop groups and music are emphasised in English Wikipedia articles?**

For each text, the annotator chooses the aspect that receives the most emphasis:

- `ARTIST_AND_CAREER`
- `MUSIC_AND_CREATION`
- `RECEPTION_AND_IMPACT`
- `MIXED`

The text is the first two substantive prose paragraphs of an article. The task is interesting because an introduction may discuss a group’s career, its music, and its reception together. The guidelines ask annotators to identify the main emphasis.

## Files

- `pilot.csv` contains the 20 pilot texts and both annotators’ labels.
- `pilot.annotated_by_Dilfire.csv` is the classmate’s separate annotation sheet.
- `data.csv` contains the pilot and main-round candidate records and scraped text.
- `main.csv` contains 20 main-round texts and my labels.
- `guidelines_v1.md` and `guidelines_v2.md` contain the original and revised annotation guidelines.
- `scrape.ipynb` collects the Wikipedia text.
- `analysis.ipynb` validates labels and calculates counts, agreement, Cohen’s kappa, and a confusion matrix.

## Permission, robots.txt, and attribution

I checked [English Wikipedia’s robots.txt](https://en.wikipedia.org/robots.txt) on 5 December 2026. Its general-user-agent section includes these rules:

> User-agent: *  
> Disallow: /w/  
> Disallow: /api/  
> Disallow: /trap/  
> Disallow: /wiki/Special:

The project requested ordinary article pages such as `/wiki/BTS`, not those disallowed paths. I reviewed the rules manually; the scraper does not check robots.txt at run time. An ordinary article URL such as `https://en.wikipedia.org/wiki/BTS` doesn’t start with any of those blocked paths, so these rules don’t block it.

The [Wikimedia Foundation Terms of Use](https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use) state: “Reuse of content that we host is welcome. Any reuse must comply with the underlying license(s).” The Terms also prohibit abusive or disruptive automated use. I made requests sequentially, with a delay of at least one second between requests, and used a descriptive User-Agent. I understand this small, slow collection of ordinary article pages to follow the access rules I reviewed.

The scraped excerpts are shortened from Wikipedia articles. Each row preserves the article title and URL so readers can find the source and its contributors. Wikipedia text is generally available under open licenses; the applicable license and attribution details should be checked on each article’s page and history.  [Wikimedia’s reuse guidance](https://foundation.wikimedia.org/wiki/Legal:Wikimedia_Developer_App_Guidelines/Frequently_asked_questions#What_licenses_apply_to_Wikimedia_content).

## Scraping results and issues

The scraper processed 30 pilot candidates and 50 additional candidates. Two pilot candidates could not be used: `P003` did not yield two substantive paragraphs, and `P012` returned a 404 error. I selected 20 usable pilot texts from the remaining candidates.

Of the 50 additional candidates, 40 yielded usable text. Eight returned 404 errors: `M004`, `M015`, `M021`, `M039`, `M044`, `M045`, `M046`, and `M048`. Two, `M014` and `M018`, did not yield two substantive paragraphs. I selected the 20 main-round texts from the usable candidates. These issues are recorded.

## Pilot results and guideline revision

My classmate, **Dilfre**, and I independently labelled all 20 pilot texts using version 1. Exact agreement was **50%** (10 of 20 texts), and Cohen’s kappa was **0.296**.

| Label | My labels (`label_1`) | Classmate’s labels (`label_2`) |
|---|---:|---:|
| `ARTIST_AND_CAREER` | 4 | 2 |
| `MUSIC_AND_CREATION` | 6 | 4 |
| `RECEPTION_AND_IMPACT` | 4 | 0 |
| `MIXED` | 6 | 14 |

We disagreed on 10 items: `P004`, `P008`, `P009`, `P014`, `P016`, `P018`, `P019`, `P021`, `P024`, and `P028`. 

In our discussion, we identified uncertainty about texts that covered several aspects. My classmate used `MIXED` more often. Version 2 clarifies that text length and the presence of multiple topics do not by themselves make a text `MIXED`. Annotators should choose the main emphasis when one aspect is more prominent, and use `MIXED` only when multiple aspects receive substantial, comparable attention.

## Main-round results and reflection

I labelled 20 main-round texts using version 2.

| Label | Number of texts |
|---|---:|
| `ARTIST_AND_CAREER` | 0 |
| `MUSIC_AND_CREATION` | 9 |
| `RECEPTION_AND_IMPACT` | 5 |
| `MIXED` | 6 |

In this sample, the article introductions most often emphasised music and creation, sometimes alongside other aspects. These results describe only the 20 selected texts and cannot be generalised to all English Wikipedia articles about K-pop.

**Reflection on version 2:** The guidelines were kept similar, however more emphasis was added on labels with example, and the guidelines for using 'Mixed' as a label was specifies clearly with the help of discussions that I had with the annotator. 

## AI use statement

I used ChatGPT to help prepare and revise scraping and analysis code as and when I moved ahead with the project with few errors. I reviewed and ran the code, made my own main-round annotations, and discussed pilot disagreements with my classmate. The human annotations and results in this repository are ours.