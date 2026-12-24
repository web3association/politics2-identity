---
description: >-
  Civil registers and 'sign in with' services: who checks the facts, who sees
  later use, and who can switch access off or restore it.
---

# Centralised and federated identity

A central register gives one body responsibility for a record. Federation lets a service rely on checks made by another provider. A public service can use both at once. Both have real strengths, and any alternative has to match them.

## Centralised identity: one authority keeps the record

A civil register is the classic example. A state records births, marriages and deaths, issues documents based on them and keeps the master copy. A bank's customer database, a university's student records and a website's user accounts work the same way on a smaller scale.

* **Who checks the facts?** The authority, at registration, against documents or witnesses.
* **Who maintains the account?** The authority, which can update or correct it.
* **Who sees later use?** Often the authority, when services check back with it.
* **Who can suspend or restore access?** The authority normally controls its record. A court or independent reviewer may have power to overturn its decision.

Its strengths are real. People and services know whom to trust and whom to complain to. Someone who loses a document can go back to the office that issued it and be checked again. Records from a recognised register are accepted in courts and across government.

The same concentration of responsibility introduces three risks.

* **A single point of failure.** If the authority makes a mistake, is breached or is captured by a hostile government, everyone in the register is exposed. [Registers have been turned against the people in them](../background/a-short-history-of-identity-and-identification.md#when-a-register-passes-into-other-hands).
* **Large stores of data.** A central database is a valuable target. One loss can expose information about everyone recorded there, including people who have long since stopped using the service.
* **Power over people.** The authority can refuse, delay or withdraw recognition, and people have few alternatives.

## Federated identity: one login, many services

Federated identity lets one provider vouch for a person to other services. Buttons offering to sign in with a large platform's account are the familiar example, and standards such as SAML and OpenID Connect support this exchange. Governments use the same idea: GOV.UK One Login in the United Kingdom and MitID in Denmark let people use one account for many public services.

* **Who checks the facts?** The identity provider, once.
* **Who maintains the account?** The identity provider.
* **Who sees later use?** The provider usually learns each time the person signs in somewhere, and where.
* **Who can suspend or restore access?** The provider, often with effects across every connected service.

Federation can spare a small service the work of checking documents, maintaining recovery staff and monitoring account misuse. For a user who already has a working account, a second service can be easy to reach.

## Can federation protect privacy?

Imagine a college and a council both using the same provider. A different identifier for each makes it harder for the two services to match their records. If both also request an email address, that address can undo the benefit. The provider may still see both sign-ins.

An intermediary can relay a request so that the provider cannot see which service the person is visiting. That can concentrate knowledge in the intermediary. Check what it keeps, who can combine logs and how much extra coordination is needed. [NIST's federation guidance, sections 3.4.1 and 7.5](https://pages.nist.gov/800-63-4/sp800-63c.html) describes these arrangements and their limits.

## When would the familiar service win?

For one council correcting a parking permit, a clerk consulting the current register can fix an error on the spot. A separate wallet adds a step if the clerk must also reissue the permit. For a network of small libraries, shared sign-in with several accepted providers can be cheaper than staffing a separate recovery service at every branch.

The case weakens if losing one account blocks every library, the provider can follow sensitive visits or switching requires people to abandon existing loans and reservations. Compare [evidence people can carry](user-held-credentials-and-community-vouching.md) and [the same tasks under different arrangements](identity-models-compared.md).
