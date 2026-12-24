---
description: >-
  Who recognises issuers, decides which credentials count, changes the rules and
  pays for mistakes.
---

# Who governs the identity system?

An identity system is only as trustworthy as the rules behind it: who may issue credentials, which credentials count, how the rules change and who pays when things go wrong. Without clear governance, a system designed to spread control can end up controlled by whoever runs its infrastructure.

## Recognising issuers

A verifier needs to know that an issuer is who it claims to be and checks facts properly. There are three broad options:

* **Accreditation by law.** A government designates which bodies may issue which credentials, as the European Union does for qualified trust service providers.
* **Trust lists run by communities.** A network or professional body publishes the issuers it recognises.
* **The verifier's own choice.** Each verifier decides which issuers to trust.

Most systems combine them, with core credentials from accredited issuers and other credentials recognised by the communities that use them.

## Deciding which credentials count

Each community decides what evidence it accepts for its own decisions, as [who can vote in which decisions?](../identity-and-political-governance/who-can-vote-in-which-decisions.md) describes. Rules above the level of the community should set minimum standards, such as keeping non-digital alternatives and not demanding more than is needed, rather than dictate which credentials every community must use.

## Changing the rules

Rules for issuers, wallets and verifiers will need to change as technology and risks change. Changes should be proposed publicly with reasons, open to comment from the people affected, decided by a body accountable to them, and introduced with notice and a transition period.

## Investigating disputes and paying for corrections

* **Who investigates?** Disputes over whether a credential was wrongly issued or revoked need an independent body with the power to require corrections.
* **Who pays?** Where responsibility is established, charge the cost of correction to the party that made the mistake. Issuers that make frequent errors then have a reason to check more carefully.
* **Liability.** If a verifier relies on a credential that was wrongly issued, the rules should say whether the issuer is liable for the loss.

## Could people replace the provider?

Suppose three wallets all use one company's recovery service. The company leaves on Friday and an application deadline falls on Monday. Count independent routes by what still works on Monday. Three logos can mask one point of failure.

| Failure | What should survive | A practical test |
| --- | --- | --- |
| The wallet supplier closes | Accepted evidence and pending claims | Move to an unrelated provider or obtain reissue without signing in to the failed one. |
| An issuer closes | Historical awards, releases and decisions | Ask a records custodian to confirm an earlier award and explain how to challenge an error. |
| A live register is disputed | A way to contest the underlying fact | Use independent evidence and an officer with power to act. A mirror of the same error cannot decide the claim. |
| A phone platform changes its rules | Access for people whose phone or operating system is no longer accepted | Complete the task with a card, on a computer or on a phone without the platform's own services. |
| An accreditor excludes a rival | A fair opportunity to qualify | Publish criteria and reasons, allow appeal outside the accreditor and test genuine interoperability. |

When appointing a supplier, agree the export format, who can take over records, which permissions must stop and how much transition support costs. Test a switch with a person who has no second device. Where copying a credential is inappropriate, arrange reissue with the original rights and deadlines preserved. Verify that the old provider loses its power to act.

## What if the phone decides?

A wallet can come from a public body and still depend on two companies. Most phones run software from Apple or Google. Their shops decide which wallets are offered, and their security checks can decide which phones a wallet will accept.

The [European wallet framework, version 1.7](https://eu-digital-identity-wallet.github.io/eudi-doc-architecture-and-reference-framework/1.7.0/architecture-and-reference-framework-main), prefers distribution through the phone platform's official shop and allows other routes if a person can verify that the wallet is genuine. [Waag, a Dutch organisation that campaigns for public control of technology](https://waag.org/en/article/european-digital-id-wallets-are-gift-google-and-apple/), reports that wallet developers in the Netherlands and Italy used a Google service to check phones. It argues that this can exclude people who use Android without Google's software, and that an open method of checking the hardware is available.

The security check has a purpose. A tampered phone could copy the keys inside a wallet, so an issuer needs some assurance about the device. The open question is who gives it. If only the platform can, a change in its terms could shut out a whole country's wallet users, and no court order against the wallet provider would restore access.

Public wallets should therefore accept more than one way of establishing that a device is safe, publish the reasons for rejecting a type of phone and offer a card for people without an accepted one. A supplier contract cannot remove this dependency. The government or group of countries buying the wallet has the bargaining power to reduce it.

## Who pays when responsibility is disputed?

Suppose a verifier ignored a withdrawal but claims the issuer sent it late. A rule making the party at fault pay gives both an incentive to establish what happened. It can also leave the applicant waiting. For an essential service, give the service responsible for the decision a funded duty to arrange immediate review and interim help. Let it recover costs under agreed terms after the facts are settled. Small community issuers may need insurance or a pooled reserve to meet large claims. Show who contributes and what happens when several claims arrive together.

Publish fees, refusal and reversal rates, recovery times and tests of provider changes in a form that protects individuals. Give users and rival providers a route to propose changes and challenge exclusion. Separate the operator from the final appeal body and give the appointing community power to replace both under published procedures.

## Legal recognition

A club may agree to accept a signed letter under its existing rules. A public office may have less discretion. Check separately whether the evidence can be considered, whether it must be accepted and whether it grants authority for this action. The [European Digital Identity Framework](https://eur-lex.europa.eu/eli/reg/2024/1183/oj) illustrates one legislative approach. Identify any change a particular service needs before relying on it.

## Web3 networks

On Web3 networks, the governance of identity is part of the governance of the network: which credentials are recognised, which issuers are trusted and how disputes are handled. [Governance](https://governance.web3treasuries.org) covers how decisions like these are made.
