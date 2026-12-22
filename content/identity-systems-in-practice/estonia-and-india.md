---
description: >-
  Estonia's e-ID and internet voting and India's Aadhaar at scale, with the
  lessons each holds for a regional pilot.
---

# National e-ID in practice: Estonia and India

Two countries show what national digital identity can do at scale, and what can go wrong. Estonia is small, with a long-established electronic identity that is used for voting. India's Aadhaar is the largest biometric identity system in the world. Both are described as they stood in 2025.

## Estonia: e-ID and internet voting

|                  |                                                                          |
| ---------------- | ------------------------------------------------------------------------ |
| Deployment stage | In national use since 2002, with internet voting since 2005              |
| Purpose          | A digital identity for public and private services, including voting     |
| Main evidence    | Two decades of use, election statistics and independent security reviews |
| Main limits      | Security concerns, and reliance on high public trust                     |

Residents of Estonia can use digital identity for tax returns, prescriptions and signing contracts, and eligible voters can use it to vote online. Internet voting began in the 2005 local elections. In the 2023 parliamentary election, more than half of all votes were cast online, the first time internet votes outnumbered paper ones.

[Estonia's election authorities](https://www.valimised.ee/en/internet-voting/more-about-i-voting/introduction-i-voting) count the last online vote unless the voter casts a paper ballot at a polling station, which takes priority. This is Estonia's main defence against coercion. Independent researchers and international election observers have raised concerns about the transparency and security of internet voting, and Estonia has made changes in response. A study of the 2017 local elections found internet voting to be the cheapest channel per vote cast.

In November 2017 Estonia suspended the digital certificates of 760,000 cards affected by a security risk. The [Information System Authority](https://ria.ee/en/news/majority-electronically-used-id-cards-were-renewed) reported that 494,000 affected cards had been renewed by the end of March 2018. The reported 95% renewal rate refers to affected cards used electronically. Physical cards remained valid as identity and travel documents until their expiry dates.

The distinction matters for a regional pilot. Count the people who actually need an alternative before their next deadline. [Test reissue at that scale](../self-sovereign-identity/recovery-expiry-revocation-and-correction.md). Regular use can help people become familiar with a service. Re-voting can help against coercion, and internet voting still needs independent scrutiny and a paper alternative.

## India: Aadhaar at scale

|                  |                                                                                                |
| ---------------- | ---------------------------------------------------------------------------------------------- |
| Deployment stage | In national use since 2010, with more than 1.3 billion numbers issued                          |
| Purpose          | A unique number for every resident, used to deliver benefits and services                      |
| Main evidence    | Government data, court records and independent evaluations, including a large randomised study |
| Main limits      | Exclusion from failed authentication, privacy, and the spread of uses                          |

Aadhaar gives each resident a 12-digit number linked to fingerprints, iris scans and a photograph, which lets the authority check each new enrolment against everyone already enrolled. It is used to authenticate people claiming food rations and other benefits, to pay subsidies directly into bank accounts and, for a time, to open bank accounts and mobile phone connections.

The government has reported large savings from removing duplicate and fake beneficiaries. The costs have fallen on people whose fingerprints fail to scan, often manual workers and older people, and on those without reliable connectivity, with reports of people denied rations as a result. A large randomised evaluation in Jharkhand by Karthik Muralidharan, Paul Niehaus and Sandip Sukhtankar found that requiring biometric authentication for rations did not measurably reduce leakage, while some beneficiaries, particularly those whose records were not yet linked, lost benefits.

In 2017 India's Supreme Court recognised privacy as a fundamental right. In its 2018 judgment on Aadhaar, the court upheld its use for welfare and tax, but struck down the provision allowing private companies to require it and limited how long authentication records could be kept.

Lessons for a regional pilot: biometric uniqueness checks work at scale, but their failures fall on the most vulnerable; fallback routes must work before a check becomes compulsory; and legal limits on the uses of identity matter as much as the technology.
