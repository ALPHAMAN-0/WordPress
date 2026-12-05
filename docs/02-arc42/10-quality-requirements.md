# 10. Quality requirements

This section names the quality characteristics the design is built for, and the scenarios that test them. The requirements themselves are in the [RTM](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart LR
  q["Quality"]
  q --> usa["Usability"]
  q --> mnt["Maintainability"]
  q --> prt["Portability"]
  q --> prv["Privacy"]
  q --> sec["Security"]
  q --> acc["Accessibility"]
  usa --> QS02["QS-02 search"]
  mnt --> QS01["QS-01 add a section"]
  prt --> QS04["QS-04 open from disk"]
  prv --> QS03["QS-03 progress stays local"]
  sec --> QS05["QS-05 escaped code samples"]
  acc --> QS06["QS-06 keyboard and screen-reader hooks"]
```

Usability is covered here by search only; the checklist and flashcards have no scenario yet.

## Quality scenarios

Each scenario has a source, a stimulus and a response. None of them has a measured target: the repository states none, and no test exists.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Maintainability | A maintainer adds a new section by adding one object to the data file. The table of contents, checklist, progress and search then include it without other edits. | Target not defined. Checked by reading `assets/js/app.js`. | [FR-12](../05-rtm/README.md#functional-requirements) |
| QS-02 | Usability | A learner types a word in the search box. Sections and questions that do not contain it are hidden on the same input event. | Target not defined. | [FR-05](../05-rtm/README.md#functional-requirements) |
| QS-03 | Privacy | A learner ticks several questions. The data is saved only in local storage, and the code makes no network request for it. | Target not defined. Checked by reading `assets/js/app.js`. | [NFR-04](../05-rtm/README.md#non-functional-requirements) |
| QS-04 | Portability | A learner double-clicks `index.html` and sees all 22 sections with no server. | Target not defined. Checked by reading `index.html` and `assets/js/data.js`. | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-05 | Security | A code sample that contains `<script>` text is displayed as text, not run. | Target not defined. Checked by reading `assets/js/highlight.js`. | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-06 | Accessibility | A keyboard or screen-reader user reaches the controls, which have labels, and hears copy feedback. | Target not defined. Not audited. | [NFR-05](../05-rtm/README.md#non-functional-requirements) |

## Not measured

There are no performance figures, page-weight budgets or accessibility scores in the repository. None are given here.

See also: [requirements traceability matrix](../05-rtm/README.md).

**Evidence:** `assets/js/app.js`, `assets/js/highlight.js`, `assets/js/data.js`, `index.html`, `assets/css/styles.css`
