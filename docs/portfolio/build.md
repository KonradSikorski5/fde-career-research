# Build record

Built Nov 16, 2026. Both versions use the **same content**. Only the order changes.

- **[Version A: projects first](https://konradsikorski5.github.io/portfolio/a)**
- **[Version B: problem-solving first](https://konradsikorski5.github.io/portfolio/b)**
- **[Résumé (web version)](https://konradsikorski5.github.io/portfolio/resume)**

## What I built

| Story from my [Plan](/portfolio/plan)   | Built                                                             | Where                                                                            |
| --------------------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| S1: find two projects fast              | Two project sections, each with a live site link and a code link  | "Projects" on A and B                                                            |
| S2: see what I did in the group project | "My part" and "Safwaan's part" listed separately                  | Exit Fresh section                                                               |
| S3: résumé and profiles                 | Résumé page plus GitHub, LinkedIn, and email links in the intro   | Top of A and B, and [Résumé](https://konradsikorski5.github.io/portfolio/resume) |
| S4: one problem-solving example         | Help ticket summary: problem → reproduce → find out → fix → check | "How I fix problems"                                                             |

## My own checks (Nov 16)

These are checks I ran myself. They are **not** a classmate test.

| Check                                                                                          | Result                                                                                                        |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Every link on A, B, and the résumé opens                                                       | Pass. Checked with a link checker after publishing (LinkedIn blocks automated checks, so I opened it by hand) |
| A and B have exactly the same sections                                                         | Pass. Both are built from the same three shared parts                                                         |
| Course projects are labeled as course projects, and the group project is labeled "in progress" | Pass (label removed after the outside test on Dec 8)                                                          |

## Classmate A/B test (done Dec 6)

**Task for the classmate:** on Version A and on Version B, (1) find the T-shirt project, (2) say what I did in the group project, and (3) open my résumé. No help from me. Safwaan did this on Dec 6 as part of [issue #3](https://github.com/KonradSikorski5/portfolio/issues/3) ([his comment](https://github.com/KonradSikorski5/portfolio/issues/3#issuecomment-7463376842)). He went through both layouts and wrote one result for both, plus which one was easier.

| Version               | Found T-shirt project? | Named my group part?                                                           | Opened résumé? | Notes                                                                                     |
| --------------------- | ---------------------- | ------------------------------------------------------------------------------ | -------------- | ----------------------------------------------------------------------------------------- |
| A (projects first)    | Yes                    | Yes. He named the research, the docs site, and my Version A store page (PR #4) | Yes            | **He found A easier.** Both projects and the repo links are at the top, with no scrolling |
| B (help ticket first) | Yes                    | Yes, same answer                                                               | Yes            | Everything was found, but the projects are lower on the page                              |

On both: the only slow part was the GitHub and LinkedIn links in the top bar, which were small icons. I changed them to text links ([commit a64bd80](https://github.com/KonradSikorski5/portfolio/commit/a64bd80)) and asked him to try again.

**Launch choice:** Version B, because Professor Williams said to put the help ticket first for a Solutions Engineering recruiter. Safwaan liked A better, and I wrote that down. See the [Improve record](/portfolio/improve).

## AI help

Claude helped me write and organize these pages and set up the site. The project facts come from my own repos, and I checked every link.
