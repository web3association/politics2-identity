---
description: "What national experience tells us about voting, mass reissue and access to benefits."
---

# National e-ID in practice: Estonia and India

Two countries show what national digital identity can do at scale, and what can go wrong. Estonia is small, with a long-established electronic identity that is used for voting. India uses biometric identification across a much larger population. The useful comparisons concern particular decisions. How many people used a service, how many needed an alternative, and what did they ultimately receive?

## Estonia: e-ID and internet voting

| Question | Estonia |
| ---------------- | ------------------------------------------------------------------------ |
| Deployment stage | In national use since 2002, with internet voting since 2005              |
| Purpose          | A digital identity for public and private services, including voting     |
| Main evidence    | Two decades of use, election statistics and independent security reviews |
| Main limits      | Security concerns, and reliance on high public trust                     |

Residents of Estonia can use digital identity for tax returns, prescriptions and signing contracts, and eligible voters can use it to vote online. Internet voting began in the 2005 local elections. In the 2023 parliamentary election, [Estonia's election statistics](https://www.valimised.ee/en/archive/statistics-about-internet-voting-estonia) put internet voters at 51.1% of participating voters and 32.5% of eligible voters. Both figures describe the same election. Neither tells us how many people would have stayed home without that option.

[Estonia's election authorities](https://www.valimised.ee/en/internet-voting/more-about-i-voting/introduction-i-voting) count the last online vote unless the voter casts a paper ballot at a polling station, which takes priority. This is Estonia's main defence against coercion. [ODIHR's report on the 2023 election](https://odihr.osce.org/odihr/elections/estonia/551251) describes efficient administration alongside questions about the process. A separate [study of the 2017 local elections](https://mostwiedzy.pl/pl/publication/download/1/how-much-does-an-e-vote-cost-cost-comparison-per-vote-in-multichannel-elections-in-estonia_78636.pdf) ranked channels by cost per vote. A council deciding on a new channel needs a further comparison of [which costs would disappear](../identity-and-political-governance/could-referendums-become-cheaper-and-more-frequent.md).

In November 2017 Estonia suspended the digital certificates of 760,000 cards affected by a security risk. The [Information System Authority](https://ria.ee/en/news/majority-electronically-used-id-cards-were-renewed) reported that 494,000 affected cards had been renewed by the end of March 2018. The reported 95% renewal rate refers to affected cards used electronically. Physical cards remained valid as identity and travel documents until their expiry dates.

The distinction matters for a regional pilot. Count the people who actually need an alternative before their next deadline. [Test reissue at that scale](../self-sovereign-identity/recovery-expiry-revocation-and-correction.md). Regular use can help people become familiar with a service. Re-voting can help against coercion, and internet voting still needs independent scrutiny and a paper alternative.

## India: Aadhaar at scale

| Question | India |
| ---------------- | ---------------------------------------------------------------------------------------------- |
| Deployment stage | First number issued in 2010. More than 1.4 billion issued by March 2025. |
| Purpose | Identify residents and support checks for services and payments |
| Main evidence | Issuer figures, court decisions and evaluations of particular programmes |
| Main limits | Issuance totals tell us little about successful receipt of benefits |

India's Unique Identification Authority [reports cumulative numbers issued](https://uidai.gov.in/images/E_UIDAI_Annual_Report_24-25.pdf#page=20). Aadhaar links a 12-digit number to a resident. Enrolment can involve a photograph, iris scans and fingerprints. Distinguish the comparison made to detect duplicate enrolment from the later check at a ration shop. A successful enrolment can coexist with a failed collection.

The Supreme Court's [2017 privacy judgment](https://theindianlaw.in/judgments/2017_INSC_801) and [2018 Aadhaar judgment](https://webapi.sci.gov.in/supremecourt/2012/35071/35071_2012_Judgement_26-Sep-2018.pdf) illustrate the separate questions of authority to collect information and permitted uses. In 2018 the court upheld important welfare uses while restricting the scope for private use under the provision it reviewed. Check current rules for a particular service separately.

## How could leakage fall while families receive less?

Leakage here is the gap between what a programme disburses and what reaches beneficiaries. Suppose a shop receives goods worth 100 units and households receive 80. If the shop later receives 85 and households get 75, leakage falls from 20 to 10. Households lose five. The government's saving of 15 comprises a reduction of ten in leakage and five in household receipts. These invented figures illustrate why both ends need measuring.

In Jharkhand, [Muralidharan, Niehaus and Sukhtankar](https://econweb.ucsd.edu/~kamuralidharan/papers/Working%20Papers/ABBA%20%28NBER%20WP%2026744%29.pdf) examined two changes in the public distribution of food.

1. **Authenticating transactions.** The randomised introduction of biometric checks alone showed no measurable reduction in leakage. The losses fell mainly on the 23% of households with no identity number linked to their ration card. They received food worth about 49 rupees a month less, and the chance of receiving none rose by ten percentage points. An average across all households would have made the change look small.
2. **Reconciling deliveries.** The authorities subsequently used recorded transactions when adjusting supplies to shops. The researchers estimated that leakage fell and legitimate households also received less on average. This second comparison relied on trends over time and comparisons across commodities. It carries more uncertainty about what would otherwise have happened.

A shop that can divert part of a valid allocation may continue doing so even after establishing that the intended recipient appeared. A check on the person leaves the amount handed over open. Equally, reducing future supplies on the strength of incomplete transaction records can deprive eligible households. Check both the delivery and the record before reducing an allocation.

## Could a different design do better?

The same researchers' [randomised evaluation in Andhra Pradesh](https://www.nber.org/papers/w19999) found less leakage in employment and pension payments, with time savings for employment programme beneficiaries. That intervention changed how payments were delivered as well as how recipients were identified. A difference in programmes, payment channels and transition rules prevents us from assigning the contrast to biometric technology alone.

Ask whether an occasional check of eligibility would suffice, whether every collection needs authentication and who can authorise an exception when it fails. Compare public expenditure, trips and waiting time, actual receipts, periods without support and repeat failures for the same households. Retain [an independent route to payment](../wider-uses-of-identity/public-services-benefits-and-dividends.md) before changing a service on which people depend.
