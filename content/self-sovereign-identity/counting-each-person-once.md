---
description: "Which records help count one entitlement when people can qualify or participate in several ways."
---

# Counting each person once

Start by defining the unit. The council wants to know how many distinct residents support a park. The cooperative wants one vote per member. A housing scheme might pay one grant per household even when three adults qualify. A library may accept any number of suggestions. The unit determines what counts as a duplicate.

Use an existing list where it covers the right people on the right date and omissions can be corrected. Sample records for accuracy and people outside the list for omissions. Two errors that cancel in the total can still deny one person a vote and give another two.

## Methods compared

| Method | What it checks | Main cost or exclusion |
| --- | --- | --- |
| Document against a register | Whether an accepted record already exists | Missing records, spelling differences and the cost of resolving matches |
| Biometric comparison | Whether a new sample resembles one already enrolled | Equipment, sensitive data and review of possible matches |
| Peer vouching | Whether existing members recognise the applicant | Time, pressure and disadvantage to newcomers |
| Simultaneous gatherings | Whether a person can appear at two places at once | Travel, timing and accessibility |
| Puzzles | Whether a task was completed | Barriers for some users and little evidence of uniqueness |

## What each method shows

* **Document checks** inherit the strengths and weaknesses of the documents. They are only as unique as the register behind them, and they fail the people that register never recorded.
* **Biometrics** can compare each new enrolment with earlier entries at scale without a pre-existing civil register. A possible match needs review before anyone is excluded. India's Aadhaar illustrates large-scale enrolment. A search for possible duplicates across a population differs from comparing a sample with one person's record at the point of service. Report false matches and missed matches for each task separately. A leaked password can be changed. A fingerprint or iris cannot, so a copied biometric record can expose a person for life. [National e-ID in practice](../identity-systems-in-practice/estonia-and-india.md) looks at the evidence.
* **Peer vouching** uses real knowledge but rewards people with large networks. It is open to rings of fake accounts vouching for each other, which systems try to detect by analysing the shape of the network.
* **In-person enrolment**, sometimes called a pseudonym party, is a [proposal by Bryan Ford and Jacob Strauss](https://bford.info/pub/net/sybil-abs/). People attend simultaneous gatherings that check each attendee once. Its success depends on organisers also accounting for repeat entries and unattended places. It protects privacy well but asks a lot of participants.
* **Puzzles** can slow down repeated actions. Solving one gives little evidence of [distinct participation](../identity-in-the-digital-era/bots-ai-agents-and-proof-of-human-participation.md).

Methods can be combined so that each covers the others' gaps. A person might be accepted after a document check or, failing that, with vouching from three established members.

## Why not give everyone one number?

A single number for life would make counting easy. Every service would record it, duplicates would stand out and one correction could reach every office. For a health service trying to match a patient to the right records, that reliability can prevent serious mistakes.

The same number also joins records that were meant to stay apart. If a hospital, an employer and a library all store it, anyone who obtains two of their lists can match them in seconds. The number becomes more useful to an intruder, or to a [government with different aims](../background/a-short-history-of-identity-and-identification.md#when-a-register-passes-into-other-hands), with every service that adopts it.

Austria shows an alternative. Its [sector-specific identifiers](https://www.bundeskanzleramt.gv.at/agenda/digitalisierung/stammzahlenregisterbehoerde/bereichsspezifische-personenkennzeichen/beschreibung.html) are calculated from a protected source number and the area of administration, such as health or tax. The calculation cannot be reversed. An authority holds only the identifier for its own area, so its records cannot simply be matched with those of another. Each area can still count a person once.

Another option is to keep a common number and watch how it is used. Estonia's [data tracker](https://e-estonia.com/data-tracker-build-citizen-trust/) lets people see which institutions have looked at their records. That can expose misuse by an official who expects to be held to account. It offers little protection once the institution in charge wants to misuse the data itself.

Separate identifiers have a cost. A mistake corrected in one area may remain in another, and a decision that spans two areas needs an authorised body to connect them. Accept that cost for services that have no regular reason to share records. Use a common number within one field, such as health care, where a failed match could injure someone, and prohibit its use elsewhere.

## What if Alice lives and works in the district?

In a hypothetical second consultation the council accepts residents **or** local workers. The register lists 600 residents. Employers confirm 400 workers, of whom 150 also live in the district. Both lists are correct. There are 600 + 400 − 150 = **850 eligible people**. Giving each entry one opportunity to respond would allow 1,000 responses. Alice could respond as a worker and again as a resident.

* **One combined count.** A registration team can reconcile the two sources for this decision, resolve disputed matches and authorise each eligible person once. This reveals overlaps to the team. Restrict its access, separate it from the choice and destroy the temporary matching records after the challenge period where permitted.
* **Separate results.** If the council wants to know what each group thinks, Alice belongs in each. Publish the two results and explain the overlap. Adding them would exaggerate the number of distinct people.
* **Independent issuers.** An employer could confirm employment privately to a registration officer who checks whether the person already qualifies. This avoids handing over the entire payroll but requires a reachable officer, a common basis for matching and a way to challenge a wrong match.

Where none works in time, collect ideas and state what the figures can establish. A count of verified respondents still tells us little about the views of people who stayed away. A binding election needs its own authorised procedure.

## What can a one-use code establish?

Return to the residents-only count. A system can let a holder produce the same code each time they use the same credential for this question, and a different code for another question. Such a code is sometimes called a nullifier. The service can reject a second use of the same code without asking for a name.

That establishes a limit per code. To count people, the issuer must establish who qualifies, the service must check that each code corresponds to a valid entitlement and duplicate credentials must lead to one count. Someone using a new key after losing a phone could otherwise receive a fresh opportunity. Preserve [participation status across replacements](recovery-expiry-revocation-and-correction.md) and include the paper route.

Suppose two offline desks receive a claim at the same time. If neither can see the other's action, each might accept it in good faith. Let a desk receive a provisional submission, reconcile claims before final acceptance and hear disputes privately. For an immediate payment, waiting may itself cause harm. Compare a designated paying office with [limited interim help](../wider-uses-of-identity/public-services-benefits-and-dividends.md).

## What remains hard

* **Selling and renting.** A person can sell the use of their credential, or be paid to vote a particular way. Evidence that a credential was used can leave open who used it and whether the holder acted freely.
* **Enrolment errors.** A wrongful exclusion from a register is often permanent in practice, because it is hard to prove that you are not someone already registered.
* **Control of the register.** Whoever keeps the register can include or exclude people, so registers need the correction and appeal routes described in [when a decision is wrong](../rights-risks-and-safeguards/errors-appeals-and-redress.md).
* **Open networks.** Counting each person once across a global network, where no shared register exists, is far harder. Whether it can be done at scale and at reasonable cost is an open question, listed in [what the evidence establishes and what remains uncertain](../evidence-and-open-questions/what-the-evidence-establishes.md).

A register can settle eligibility while leaving the identity of the person using a stolen card uncertain. Give the holder a private route to report misuse. If later instructions have priority, the task is to establish [which instruction survives](../identity-and-political-governance/direct-voting-and-delegating-voting-power.md), even where several submissions were permitted.
