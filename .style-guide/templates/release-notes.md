---
description: Use these instructions when creating release notes for new product features.
icon: rocket-launch
---

# Release Notes

* For a new entry add a new `{% update %}…{% endupdate %}` block at the top of `release-notes/README.md`, just under the opening `{% updates format="full" %}`. Do not modify existing entries. Do not update `release-notes/SUMMARY.md`.
* Add the date placeholder `RELEASE_DATE` in the update block.

{% hint style="info" %}
The date placeholder `RELEASE_DATE` is transformed into an actual date of release upon the PR merge to `master`.
{% endhint %}

{% hint style="info" %}
You don't need to resolve release-notes conflicts by hand. GitHub Actions keep your entry whole and on top:

* While your PR is open, if merging it would conflict with or mix into other release notes, the action merges `master` into your branch with your entry on top. Pull your branch before you push again.
* When your PR is merged, the action rebuilds the release notes from `master` with your entry on top, then sets the date.
* The **Release notes structure** check fails if entries are mixed together, a tag is left open, a conflict marker is left in the file, or a new entry is missing a section or a known tag.

To correct an entry that is already published, add the `release-notes-edit` label to the PR. Without the label, the check fails and the published version is kept.
{% endhint %}

* Add relevant tag or tags for the type of introduced changes (aligned with the API changelog):
  * new feature: `new-feature`
  * improvement: `improvement`
  * major change: `major-change`
  * minor change: `minor-change`
  * deprecated: `deprecated`
* Add a product area tag:
  * Commerce Engine: `ce`
  * Value Stream Modeller: `vsm`
  * Agentic Commerce Intelligence: `aci`
  * B2B Commerce Frontend: `b2b-frontend`
  * Partner Library: `partner-library`
  * Import Tool: `import-tool`
  * Document Intake: `doc-intake`
  * Other: `other`

Examples:

```
{% update date="RELEASE_DATE" tags="new-feature, vsm" %}
```

```
{% update date="RELEASE_DATE" tags="improvement, aci" %}
```

* Use title format inside the update block (date goes on the `{% update %}` tag, not in the title): `## {change/feature}` — omit product prefixes (CE, VSM, ACI, etc.); use the product area tag instead.
* Write the title that introduces the main change in title case: capitalize all the words except prepositions (and, as in page titles, articles and short conjunctions). The first and the last word are always capitalized.

Example:

```
## B2C Quotes
```

```
## Approval Workflow for Purchase Orders
```

Avoid:

```
## Approval workflow for purchase orders
```

* Write for customers and business users: what they can now do and why it matters. Do not describe endpoints, fields, scopes, status codes, or request and response shapes, and do not restate the API changelog in other words. Those details belong in the [API changelog](changelog.md) and the API reference.
* Lead with business value. Follow the [Business value first](#business-value-first) and [Accuracy](#accuracy) rules below.
* Do not write a release note for a change that only affects the API, with no business-facing effect. The API changelog entry and the API reference cover it.
* Use the following doc structure

```
##### Overview

...
##### New features

| Feature | Function | Benefit |
| ------- | -------- | ------- |
| **Feature one** | One or more sentences describing what the feature does or how it works. | One or more sentences describing its benefits. |
| **Feature two** | One or more sentences describing what the feature does or how it works. | One or more sentences describing its benefits. |
| ... | ... | ... |

##### Fixes and improvements

None as this is a new feature/improvement.

##### Known problems

No known problems at the time of release.

##### Documentation and links

User Guides:
*
*
*

API Guides:
*
*
```

* The table in `New features` section
  * Feature: bold, sentence case
  * Function: one or more sentences describing what the feature does or how it works (capability/behavior, not user value).
  * Benefit: one or more sentences on why the feature matters to the customer or team, as a concrete business outcome. Do not restate the Function in other words.
  * One row per distinct capability. Group closely related behavior in one row: for example, a new order status with its optional tracking details and its status event is one feature, not three.
  * Bold only the Feature name. Do not use bold anywhere else in the table: no bold UI labels, button names, step names, or emphasis in the Function and Benefit cells.
  * Do not put Markdown steps, numbered or bulleted lists, or line breaks in table cells. Each cell is one or more plain sentences. Procedures belong in the user guide; link to it under `Documentation and links`.
* Before submitting, check that the title is specific, the opening is not generic, each benefit is concrete, the table is in proportion to the change, the behavior is accurate, and no limitation or open question is hidden.
* `Fixes and improvements` section – if there are any fixes to the existing features, state briefly what they are. If not applicable, state "None as this is a new feature."
* `Known problems` - if there are any known issues, state what they are. If there are no known issues, state "No known problems at the time of release."
* `Documentation and links` section – list all the relevant links to docs that have been created/updated in relation to the announcement. Introduce each group with the label `User Guides:` or `API Guides:`. Release notes are exempt from the full lead-in sentence rule (see [Lead-in sentence](../writing-standards/format-and-structure.md#lead-in-sentence)).
  * Add the `API Guides:` group only when the entry is tagged `new-feature` or `major-change`. For other tags, leave it out. A link is never a reason to describe the API change in the entry.

## Business value first

Every release note is value driven and business oriented. Readers include sales, presales, partners, customers, and implementation teams: a business reader understands the value without technical knowledge, and a technical reader understands the behavior and its limits.

* Before writing, identify the business problem, who is affected, what actually changed, the customer value, and any defaults, prerequisites, limitations, or effects on existing setups.
* Open the Overview with the business challenge, a practical use case, or the value of the change. Then explain what changed, how it works at a high level, and who benefits. Close with a short, tangible business outcome when it helps.
* Vary the opening. Do not start every entry with "Businesses can now" or "Users can now".
* Connect each capability to a concrete outcome that the change supports, such as less manual work, fewer errors, shorter processing times, less integration effort, more operational control, better data quality, simpler governance, or a better customer experience.
* Keep the scale honest. Do not present a small change as a major capability, and do not add sales hype, filler, or stacked adjectives.
* Prefer plain words: "use" rather than "leverage", "more flexibility" rather than "greater flexibility", and "helps" rather than "ensures" when the outcome depends on configuration.
* Keep paragraphs short and use the established product terms, such as Management Dashboard, Import Tool, or Partner Library. Keep UI labels and status names exactly as in the product.

Example openings:

```
Connecting external data sources should not require unnecessary effort to prepare and restructure data.
A successful promotion should not come at the cost of losing control over promotional spending.
For teams managing their own fulfillment, updating an order should be as straightforward as shipping it.
```

Avoid:

```
Businesses can now use the new endpoint to set the shipped status.
```

### Accuracy

* Announce only shipped behavior. Do not present planned, incomplete, or unverified work as available.
* Do not promise real-time updates for scheduled processing, guaranteed savings or conversions, or automatic follow-up actions that depend on configuration.
* Describe an integration accelerator or reference implementation as such, not as a ready-made connector, and state what still has to be set up.
* Describe AI and OCR accurately. OCR reads document text. A confidence score from an AI agent is not a guarantee of correctness and does not mean automatic approval.
* Keep opt-in behavior, defaults, and limitations visible. When a change is recommended for new implementations, do not imply that existing setups must change. Do not hide compatibility or security effects.
* Do not include internal ticket numbers, development statuses, or testing tasks.
