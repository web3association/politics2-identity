---
description: "When a register, shared sign-in, a credential or a witness best serves the same person."
---

# Identity models compared

Suppose a district has a register, a staffed office and three independent libraries. A resident may borrow from any library free of charge. Each branch needs to know whether it can lend a book, where to send a reminder and which loans remain outstanding. Should the district issue a new credential?

## Five traditions, several independent choices

[Christopher Allen's account](https://github.com/WebOfTrustInfo/self-sovereign-identity/blob/master/ThePathToSelf-SovereignIdentity.md) describes centralised identity, federation, user-centric systems and self-sovereign identity. Community vouching can accompany all four.

A central register answers who maintains a record. Federation answers whose checks another service accepts. User-centric designs give the person a say in the choice of provider and information released. Self-sovereign designs let the person carry evidence and choose when to present it. A witness can supply the evidence behind any of them. A witness and a wallet can therefore be parts of the same solution.

## Give each library the same choices

Assume the same rule on residence, budget for staff, right to challenge mistakes and requirement to serve people without a phone.

| Arrangement | What it could save | What could still go wrong |
| --- | --- | --- |
| Keep local cards and allow a clerk to inspect a letter | Little new equipment or training | A reader must repeat the check at three branches. Copies can reveal rent and household details. |
| Ask the council for a yes or no | A current answer and one place to correct errors | The council could learn which library a person visits. An outage affects every branch. |
| Let several providers confirm residence | A reader can use an existing account and choose who helps with recovery | Providers may consult the same register or share an operator. A switch can lose the connection to outstanding loans. |
| Give the reader a dated card or digital credential | Repeat checks need no contact with the council if branches can rely on the dated finding | A recent move may go unnoticed. The reader needs reissue and a way to change wallet. |
| Accept a housing worker's statement | A person missing from the register has a route in | Requiring a sponsor can exclude newcomers or expose a confidential address. |

A sixth option is to change the rule. If lending a book costs little and visitors already use the reading rooms, compare allowing everyone to borrow one inexpensive book. Record only how to return it. The case weakens if losses leave residents unable to borrow or the authority has a duty to restrict the subsidy. No new proof system can decide that question for the district.

## When does each approach fit?

For a single library serving residents once a year, start with a local card and a clerk who can inspect evidence without retaining a copy. If three branches repeat the same work, compare a card accepted by all three with a reusable digital proof. Where a dated finding is sufficient and reading choices are sensitive, favour a presentation that works without telling the council which library is involved. Each library can keep its own loan record.

If eligibility changes daily and a mistaken decision is expensive, a current confirmation can be worth the extra disclosure. Restrict the response to eligibility. Compare [privacy protections in federation](centralised-and-federated-identity.md) with a short-lived credential. Include the cost of renewing it and the chance of losing access while waiting.

## Change one part at a time

First allow an independent housing worker to confirm residence. If that resolves most exclusions, keep the improvement whichever system wins. Next reuse an existing paper card. If it removes the repeat check, a digital wallet still has to justify its introduction through a further benefit such as remote access or revealing fewer details. Finally, remove the shared sign-in service for a day. Can every branch accept returns, preserve reservations and recognise readers who have already qualified?

An arrangement that combines several methods costs more to support and creates more opportunities for inconsistent decisions. Keep a common rule for the fact, date and appeal. Test the [loss of an issuer as well as a provider](../rights-risks-and-safeguards/who-governs-the-identity-system.md) and compare [the full costs of changing systems](../identity-and-political-governance/could-referendums-become-cheaper-and-more-frequent.md).
