---
description: >-
  Civil registers and 'sign in with' services: who checks the facts, who sees
  later use, and who can switch access off or restore it.
---

# Centralised and federated identity

Most identity today is either centralised, held by one authority, or federated, where one provider vouches for a person to many services. Both have real strengths, and any alternative has to match them.

<br>

## Centralised identity: one authority keeps the record

A civil register is the classic example. A state records births, marriages and deaths, issues documents based on them and keeps the master copy. A bank's customer database, a university's student records and a website's user accounts work the same way on a smaller scale.

* **Who checks the facts?** The authority, at registration, against documents or witnesses.
* **Who maintains the account?** The authority, which can update or correct it.
* **Who sees later use?** Often the authority, when services check back with it.
* **Who can suspend or restore access?** The authority alone.

Its strengths are real. People and services know whom to trust and whom to complain to. Someone who loses a document can go back to the office that issued it and be checked again. Records from a recognised register are accepted in courts and across government.

Its weaknesses are as clear:

* **A single point of failure.** If the authority makes a mistake, is breached or is captured by a hostile government, everyone in the register is exposed.
* **Large stores of data.** A central database is a valuable target. The 2015 breach at the US Office of Personnel Management exposed the records of more than 21 million people, including the fingerprints of about 5.6 million.
* **Power over people.** The authority can refuse, delay or withdraw recognition, and people have few alternatives.

<br>

## Federated identity: one login, many services

Federated identity lets one provider vouch for a person to other services. Buttons offering to sign in with a large platform's account are the familiar example, and standards such as SAML, OAuth and OpenID Connect make them work. Governments use the same idea: GOV.UK One Login in the United Kingdom and MitID in Denmark let people use one account for many public services.

* **Who checks the facts?** The identity provider, once.
* **Who maintains the account?** The identity provider.
* **Who sees later use?** The provider usually learns each time the person signs in somewhere, and where.
* **Who can suspend or restore access?** The provider, often with effects across every connected service.

Federation brings convenience, fewer passwords, security handled by specialists, and one check reused many times. It also brings tracking, because the provider sees where each person goes; dependence, because a closed account can cut someone off from everything that relied on it; and concentration, because a few large companies become the identity layer for much of the internet.

<br>

## Why neither is enough on its own

Centralised and federated systems are good at what institutions need: a trusted source, a clear way to fix errors and the ability to revoke a compromised credential. They are weaker at what individuals need: control over who learns what, freedom from tracking and protection against losing everything to one decision.

[User-held credentials and community vouching](user-held-credentials-and-community-vouching.md) describes two alternatives that spread the work differently, and [identity models compared](identity-models-compared.md) tests all of them on the same tasks. The likely answer is a combination, in which registers keep checking facts while people hold and present the evidence.
