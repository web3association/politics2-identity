---
description: "Whether Alice could still carry proof of residence, keep her choices private and challenge a refusal if ordinary digital checks lost their value."
---

# What would P = NP change about control of identity?

Alice wants to show a library that she lives locally without telling the council every place she uses her proof of residence. If every library, landlord and polling station has to ring one office to ask about her, that office could piece together much of her life. Keeping a credential in her own wallet gives Alice control only while other people can rely on what she presents.

To see why [P versus NP](https://www.claymath.org/millennium/p-vs-np/) matters, consider a council that offers home visits to people who need help proving eligibility. Given a timetable, staff can check it against available appointments, travel times and residents' needs. Can they also find a workable timetable quickly whenever one exists?

P = NP would mean that questions with short, efficiently checkable evidence for a yes answer could also be decided efficiently in the mathematical sense. [The practical speed of the methods](https://www.claymath.org/wp-content/uploads/2022/02/MPPc.pdf#page=91) matters twice here. They might make arranging visits much cheaper. They might also undermine the cryptography services rely on to recognise issuers and keep records private. The question remains open. A proof alone would tell Alice little about the cost of a visit or the reliability of her credential.

## Who can still vouch for Alice?

Suppose ordinary digital checks remain unreliable for two years. Alice has just moved. The council needs to decide whether she qualifies for a local vote. Her new landlord is in dispute with her.

* **A council register** can settle the question quickly if staff can establish when Alice moved in. A single office is also easy to hold responsible for errors. Give Alice access to her entry and a route to challenge it outside the office. The register may itself contain disputed changes.
* **Evidence Alice carries** lets her approach a different office. A dated paper tenancy agreement can help establish when her tenancy started. She may never have moved in. If necessary, check occupancy separately and let her conceal the rent.
* **Someone with direct knowledge** might confirm when Alice arrived. Allow a housing adviser to give evidence privately. Requiring agreement from her landlord or several neighbours would give them power to exclude her. Offer an independent hearing to newcomers who know nobody locally.

Prefer the simplest route that establishes the relevant fact in time. Let staff check eligibility and mark participation separately from collecting secret ballots. For an open request for ideas about a [new park](../introduction/a-simple-worked-example.md), asking for proof of residence at all may cost more than it adds.

## Could the council afford to do this every time?

In the [example of 600 residents](../self-sovereign-identity/recovery-expiry-revocation-and-correction.md), 100 assisted checks a day for three days leave 300 people unseen. Checking all 600 people four times a year would mean 2,400 checks. At ten minutes each that takes 400 hours of staff time a year, before travel and appeals. Funding 400 hours still leaves half the residents out if the same three-day limit applies each time and daily capacity stays fixed.

A planning service could fit visits around carers' availability, interpreters and travel times. A service asked to maximise completed visits could repeatedly leave the same outlying households until last. Require a reachable appointment before the deadline for each resident. If no schedule works, start earlier, fund more visits or change the timetable for the decision. Check who actually took part and who gave up.

[US guidance on identity checks](https://pages.nist.gov/800-63-4/sp800-63a/ial-general/) recommends access to a trusted referee for people who fail unattended remote fraud checks. A council would still need to test whether it could hear hundreds of cases at once.

## What should Alice be able to take away?

Give Alice a short record of the finding, the date it covers and how to correct it. Reuse a recent finding where residence on that date is enough. Avoid keeping a list of every service she visits. Once copies of records have circulated, replacing a wallet cannot recall them.

Compare the [cost of repeated checks](../identity-and-political-governance/could-referendums-become-cheaper-and-more-frequent.md) with the cost of maintaining several ways to participate. Return to [credentials Alice can present herself](../self-sovereign-identity/what-self-sovereign-identity-is-and-how-it-works.md) wherever recipients can check them reliably, with less disclosure and fewer missed decisions than the staffed service. Test this separately for each use. A library might accept her evidence long before a shop can safely rely on an [agent's permission to spend her money](agent-authority.md).
