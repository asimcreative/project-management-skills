---
name: raci-matrix-builder
description: "Builds a RACI or similar responsibility matrix that says, for each deliverable or decision, who does the work, who is accountable, who must be consulted and who is informed, then checks each row and column for missing owners, double approvers and overloaded people. Use when someone asks \"make a RACI chart\", \"RACI matrix template\", \"RACI example\", \"who owns what on this project\", \"roles and responsibilities matrix\", \"responsibility assignment matrix\", or the team keeps arguing about who should do or approve something."
license: MIT
---

# RACI Matrix for Project Roles and Responsibilities

Confusion about ownership costs more time on projects than most technical problems. A RACI matrix puts deliverables and decisions in rows, people or roles in columns, and one letter in each cell. Built well, it settles arguments before they start. Built badly, it is a wall of letters no one reads. This skill aims for the first.

## The four letters

- **R, Responsible:** does the work. There can be more than one.
- **A, Accountable:** owns the outcome and signs it off. Exactly one per row. This person can say yes or no.
- **C, Consulted:** gives input before the work is finished. Two-way conversation.
- **I, Informed:** told after a decision or when the work is done. One-way.

A person can be both R and A on a row, written as A/R. Some teams use variants such as RASCI (adds S for Support) or DACI (Driver, Approver, Contributors, Informed) for decisions. Use whichever the organisation already knows; do not introduce a new scheme mid-project.

## Gather the rows and columns

1. **Rows.** Take them from the work breakdown structure, the deliverables list or the decision list. Use deliverables and decisions, not low-level tasks. Twenty to forty rows is usually the readable range; split the matrix by phase or workstream beyond that.
2. **Columns.** Use roles where people may change (Tech lead, Finance approver), names where it matters who exactly (the sponsor). Include outside parties such as vendors and clients.
3. **Add the decisions people fight over.** Ask the user: "What did people disagree about last time?" Budget changes, design sign-off, go-live approval, vendor selection and acceptance of deliverables are common.

## Example

```text
| Deliverable / decision | Sponsor | PM | Tech lead | Designer | Finance | Client rep |
|---|---|---|---|---|---|---|
| Project charter | A | R | C | | C | I |
| Requirements sign-off | I | R | C | C | | A |
| UI design approval | I | C | C | R | | A |
| Architecture decisions | | I | A/R | C | | |
| Budget change over threshold | A | R | C | | C | I |
| Go-live decision | A | R | C | I | | C |
| User training | | A | C | R | | I |
```

## Checks to run on the finished matrix

Go down each row, then across each column.

**Row checks**

- Exactly one A. Zero A means nobody can approve; two means two people can block each other.
- At least one R. An A with no R means the work has no one doing it.
- Many Cs slow every decision. More than three or four Cs on a row is worth questioning: does each one really need to give input before the work is done, or could they be I?

**Column checks**

- A person with many Rs and As across the matrix is a bottleneck and a single point of failure. Compare against their real availability.
- A person with only Is may not need to be on the matrix at all, or may be missing real duties.
- A column with no letters is someone the project forgot or does not need.

**Reality checks**

- Does each A have the actual authority? An A who cannot approve spend or overrule a team is a label, not an owner.
- Was the matrix agreed with the people named? A RACI handed down without discussion is often disputed at the first hard decision.

## Traps

- **Accountable equals senior.** The A should be the person closest to the work who can make the call, not automatically the highest-ranked person in the room.
- **Consulted as courtesy.** Adding people as C to avoid offending them makes every decision slower. Use I for people who only need to know.
- **Task-level rows.** Hundreds of rows bury the decisions that matter.
- **Set and forget.** When people join or leave, update the matrix and tell the team.

## Output

Give the matrix as a table the user can paste into a document or sheet, followed by a short list of issues found (rows with no A, overloaded people, suspected extra Cs) and questions to settle with the team. Recommend a short meeting where the named people confirm their letters. The agent does not send the matrix to the team or change any project tool without the user's OK.
