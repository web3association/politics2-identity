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
| Let several providers confirm residence | A reader can use an existing account and choose who helps with recovery | Providers may consult the same register or share an operator. Switching can lose the connection to outstanding loans. |
| Give the reader a dated card or digital credential | Repeat checks need no contact with the council if branches can rely on the dated finding | A recent move may go unnoticed. The reader needs reissue and a way to change wallet. |
| Accept a housing worker's statement | A person missing from the register has a route in | Requiring a sponsor can exclude newcomers or expose a confidential address. |

A sixth option is to change the rule. If lending a book costs little and visitors already use the reading rooms, compare allowing everyone to borrow one inexpensive book. Record only how to return it. The case weakens if losses leave residents unable to borrow or the authority has a duty to restrict the subsidy. No new proof system can decide that question for the district.

## When does each approach fit?

For a single library serving residents once a year, start with a local card and a clerk who can inspect evidence without retaining a copy. If three branches repeat the same work, compare a card accepted by all three with a reusable digital proof. Where a dated finding is sufficient and reading choices are sensitive, favour a presentation that works without telling the council which library is involved. Each library can keep its own loan record.

If eligibility changes daily and a mistaken decision is expensive, a current confirmation can be worth the extra disclosure. Restrict the response to eligibility. Compare [privacy protections in federation](centralised-and-federated-identity.md) with a short-lived credential. Include the cost of renewing it and the chance of losing access while waiting.

## What happens after the first check?

A check that takes seconds can still leave someone stranded for weeks. Compare the arrangements again when something changes.

| Later task | Register asked each time | Shared sign-in | Credential the person holds | Community vouching |
| --- | --- | --- | --- | --- |
| Get back in after losing a phone or card | The office checks the person again | The provider restores one account and every service returns together | Each issuer reissues its own evidence, unless a tested backup restores all of it | Witnesses confirm the person again, if they can still be reached |
| Correct a mistake | One correction reaches every later enquiry | The provider and the source of the fact may both need to change it | The issuer replaces the credential and services must stop accepting the old one | Another witness, or someone independent of the first, reviews the claim |
| Change provider | Usually impossible without moving area or changing the law | Possible if services accept another provider and move the person's history | Possible if another wallet can hold the same credentials | Possible if another community's word is accepted |
| Follow later use | The register can see every enquiry | The provider can usually see every sign-in | Neither issuer nor wallet provider needs to see it, though a poor design lets them | Witnesses learn little unless they are contacted each time |

A register is strongest on correction. Credentials are strongest on privacy and changing provider, but leave the person with more to look after. Shared sign-in makes recovery easiest and gives one provider the most influence. No model is best at all four, so weigh them by what a failure would cost the people affected.

## What if every service makes the same sensible choice?

Ten services in the district, including the library, a pharmacy and the housing office, each need to recognise returning residents. Suppose these are their yearly costs.

| Arrangement | Cost for each service | Cost for all ten | What one wrongful suspension blocks | Who can follow a person between services |
| --- | --- | --- | --- | --- |
| Each service runs its own check | £6,000 | £60,000 | One service | Nobody, unless services pool their records |
| All ten use one shared sign-in | £2,000 | £20,000 | All ten | The sign-in provider |
| People carry evidence that each service checks itself | £2,500 | £25,000 | The services relying on the cancelled evidence | Nobody, if services check it without contacting a common party |

Judged alone, each service should choose the shared sign-in. Carried evidence would cost it £500 more, and the benefit would mostly appear elsewhere: a resident suspended by the provider would keep access to the other nine services. The library has no reason to spend £500 protecting access to the pharmacy. When all ten reason this way, they save £5,000 between them and create a provider that can lock a resident out of everything.

The number of mistakes can stay the same while the harm grows. Suppose 20 people a year are wrongly suspended by the shared provider. Each loses ten services at once, which makes 200 lost connections. If ten separate checks each made 20 mistakes, there would also be 200, but most would fall on different people who could still collect a prescription or reach the housing office to ask for help.

So ask two questions. Which is the simplest adequate check for this service? If one organisation failed or turned against someone, what could that person still do across all the services they depend on? The body that funds or regulates several services has to ask the second, because no single service sees the whole effect. For these ten, the council could set three conditions.

* **Another way in:** Every essential service accepts at least two routes that do not share an operator, and one of them is staffed.
* **No common observer:** Evidence accepted by several services can be checked without telling the same organisation about each use.
* **Review as it spreads:** Someone independent reviews the combined effect before each further service joins, and can refuse or require a change.

Shared sign-in can remain as one of the routes if the other works on the day it is needed. It fails the second condition as it stands, because the provider sees each visit. [An intermediary](centralised-and-federated-identity.md#can-federation-protect-privacy) can hide which service someone is using, or the council can keep shared sign-in away from sensitive services such as the pharmacy. Letting people choose among several providers helps less than it seems if most choose the same one or all of them consult the same register. Carried evidence faces the same test: a single issuer that can cancel a credential used everywhere, or [a phone platform that decides which wallets run](../rights-risks-and-safeguards/who-governs-the-identity-system.md), can also block all ten.

The second question adds nothing for one library lending books. Its importance rises with the number of services that rely on the same organisation and with how badly someone needs them.

## Change one part at a time

First allow an independent housing worker to confirm residence. If that resolves most exclusions, keep the improvement whichever system wins. Next reuse an existing paper card. If it removes the repeat check, a digital wallet still has to justify its introduction through a further benefit such as remote access or revealing fewer details. Finally, remove the shared sign-in service for a day. Can every branch accept returns, preserve reservations and recognise readers who have already qualified?

An arrangement that combines several methods costs more to support and creates more opportunities for inconsistent decisions. Keep a common rule for the fact, date and appeal. Test the [loss of an issuer as well as a provider](../rights-risks-and-safeguards/who-governs-the-identity-system.md) and compare [the full costs of changing systems](../identity-and-political-governance/could-referendums-become-cheaper-and-more-frequent.md).
