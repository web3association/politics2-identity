---
description: >-
  Why a register the community already keeps is the simplest way to count each
  person once, how other methods compare, and why uniqueness should be tied to a
  purpose rather than to a lifelong number.
---

# Counting each person once

Some decisions must count each person once: a vote, a consultation response, a one-off payment. The simplest way is to rely on a register the community already keeps. An electoral roll or membership list can supply one entry per eligible person where omissions and duplicates have been resolved. Other methods exist, and each trades one risk against another.

## Methods compared

| Method              | How it detects duplicates                                             | Who it tends to exclude                                                    | Recovery                                             | Privacy                                                        | Cost                                    |
| ------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------- | -------------------------------------------------------------- | --------------------------------------- |
| Document checks     | Matches against a register of issued documents                        | People without documents, or with inconsistent ones                        | Reissue after a new check                            | Reveals a legal identity to the checker                        | Low where documents exist               |
| Biometrics          | Compares a fingerprint, face or iris with everyone enrolled           | People whose features scan poorly, such as manual workers and older people | Hard, because biometrics cannot be changed if stolen | High risk, because it creates a permanent and sensitive record | Devices and a large comparison database |
| Peer vouching       | Members vouch for new members, and analysis spots suspicious clusters | People with few connections                                                | Ask the vouchers again                               | Reveals social connections                                     | Participants' time                      |
| In-person enrolment | People attend events at the same time, so no one can be in two places | People who cannot travel or attend                                         | Attend again                                         | Strong if no record is kept                                    | Organising the events                   |
| Puzzles             | Little, because automated solvers now pass many                       | Few                                                                        | Easy                                                 | Strong                                                         | Low                                     |

## What each method shows

* **Document checks** inherit the strengths and weaknesses of the documents. They are only as unique as the register behind them, and they fail the people that register never recorded.
* **Biometrics** can compare each new enrolment with earlier entries at scale without a pre-existing civil register. A possible match needs review before anyone is excluded. India's Aadhaar does this for well over a billion people. The cost is a permanent record of each person's body, and a failure rate that falls hardest on people who are already disadvantaged. [National e-ID in practice](../identity-systems-in-practice/estonia-and-india.md) looks at the evidence.
* **Peer vouching** uses real knowledge but rewards people with large networks. It is open to rings of fake accounts vouching for each other, which systems try to detect by analysing the shape of the network.
* **In-person enrolment**, sometimes called a pseudonym party, was proposed by Bryan Ford and colleagues: everyone enrols at the same moment in different places, so nobody can enrol twice. It protects privacy well but asks a lot of participants.
* **Puzzles** show little now, as [bots, AI agents and proof of human participation](../identity-in-the-digital-era/bots-ai-agents-and-proof-of-human-participation.md) explains.

Methods can be combined so that each covers the others' gaps. A person might be accepted after a document check or, failing that, with vouching from three established members.

## Uniqueness needs a purpose and a boundary

One person, one identity sounds simple, but a single lifelong identifier used for everything is exactly what makes tracking easy. The alternative is to tie uniqueness to a purpose and a boundary.

Take the park consultation. Alice's residency credential comes from the council's register, which lists each resident once. When she responds, her wallet produces a code derived from her own secret key and the consultation's name. The same credential always produces the same code for the same consultation, so a second response is rejected. A different consultation gives a different code, so the codes alone need not link her responses across consultations. If a replacement wallet has different keys, [preserving participation status](recovery-expiry-revocation-and-correction.md) needs a separate check. Codes of this kind are known as nullifiers.

With reliable checks, this can limit each credential to one response per survey or one claim per programme. If [people need several routes to take part](../superintelligence-and-identity/p-versus-np-and-control-of-identity.md), include those who use a desk or a paper form in the same check for previous participation. Keep their choices separate. [A simple worked example](../introduction/a-simple-worked-example.md) follows Alice through the consultation.

## What remains hard

* **Selling and renting.** A person can sell the use of their credential, or be paid to vote a particular way. Evidence that a credential was used can leave open who used it and whether the holder acted freely.
* **Enrolment errors.** A wrongful exclusion from a register is often permanent in practice, because it is hard to prove that you are not someone already registered.
* **Control of the register.** Whoever keeps the register can include or exclude people, so registers need the correction and appeal routes described in [when a decision is wrong](../rights-risks-and-safeguards/errors-appeals-and-redress.md).
* **Open networks.** Counting each person once across a global network, where no shared register exists, is far harder. Whether it can be done at scale and at reasonable cost is an open question, listed in [what the evidence establishes and what remains uncertain](../evidence-and-open-questions/what-the-evidence-establishes.md).

Test the starting register for missing residents and duplicate records. Two valid credentials can refer to one person. Allow correction before relying on [uniqueness within a particular decision](../superintelligence-and-identity/proof-of-personhood.md).
