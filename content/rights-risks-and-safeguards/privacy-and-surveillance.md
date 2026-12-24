---
description: >-
  What issuers, wallet providers, verifiers and ledger observers can see in
  Alice's example, and the design choices that limit it.
---

# Privacy, surveillance and uses people did not agree to

Every identity system creates records, and every record can be misused. The design question is who can see what, and how hard it is to combine records into something nobody agreed to.

## What each party can see in Alice's example

| Party                                | What it can see                                                       | What it should not see                                          |
| ------------------------------------ | --------------------------------------------------------------------- | --------------------------------------------------------------- |
| The council, as issuer               | That Alice holds a residency credential                               | Where and when she uses it, or how she votes                    |
| The wallet provider                  | Possibly everything Alice holds and does, depending on the design     | The contents of the wallet or a history of visits. Check support and connection logs separately              |
| The consultation system, as verifier | That an eligible resident took part once                              | Her name, address or other credentials                          |
| The landlord, as verifier            | Her reference and Ben's guarantee                                     | Her record of past roles or her votes                           |
| The council's permit system          | That an assistant is acting for the permit holder, within its mandate | Her other credentials, or what else the assistant does for her  |
| Anyone watching a public ledger      | Transactions linked to her wallet                                     | Her identity, unless the wallet has been linked to it elsewhere |

## How separate records get linked

* **Shared identifiers.** If the same number or key is used everywhere, records can be joined.
* **Issuer tracking.** A request naming both the verifier and the credential tells the issuer where it is used. A shared download of status information can reveal less.
* **Correlation.** Timing, location, device and payment data can link activity even without shared identifiers.
* **Public ledgers.** A wallet linked once to a name, through an exchange or a payment, exposes its whole history.
* **Sharing and sale.** Verifiers can pass on what they learn, legally or not.

## Verifiers demanding more than they need

Even when credentials support selective disclosure, a verifier can ask for everything, and a person who needs the service may have little choice. Remedies include rules that limit what each kind of verifier may request, wallets that warn users when a request looks excessive, and a way to report verifiers that ask for too much. The [European Digital Identity Framework](https://eur-lex.europa.eu/eli/reg/2024/1183/oj) requires organisations that want to rely on a wallet to register and say which data they intend to request. A regulator can compare actual requests with that statement, and people need an independent route to challenge a service that asks for more.

## Identity checks spreading to new uses

A credential designed for one purpose can become required for others. Age checks spread to news sites, residency credentials become needed in shops, records of past roles become a condition of jobs. Each step may seem reasonable, but together they build the comprehensive tracking the system was meant to avoid. New compulsory uses should need a public decision, as [accountability without a social credit system](../identity-reputation-and-collateral/accountability-without-a-social-credit-system.md) argues.

## Could easier proof lead to more demands for it?

Showing a driving licence reveals far more than a single yes or no. It is also a nuisance, and the nuisance limits how often anyone asks. Suppose someone shows a licence twice a month. A credential that proves only "over 18" replaces it, one tap is enough, and services start asking twice a day.

Each check now reveals less, but there are about 60 a month instead of two. Each one can record a time and a place, and each can fail. If one check in 200 wrongly refuses people, that person used to be refused about once every eight years. They are now refused more than three times a year.

Revealing less in each check therefore does not settle whether the check should exist. Three limits deal with the number of checks directly.

* **Justify the check before its method.** A service states what harm the check prevents and why a cheaper change, such as a spending limit or moderation, would not do.
* **Limit who may ask.** Rules name the kinds of service that may demand a particular fact, and a wallet shows when a request falls outside them.
* **Publish the totals.** Services report how many times they asked, how many people were refused and how many gave up. A rising total prompts a review even if every single request was lawful.

More checks can sometimes be worthwhile. A bank that confirms each large transfer may prevent losses its customers care about. The test is whether the people being checked gain enough from it. For sensitive facts such as health, nationality or belief, agree the limits before issuing a credential that makes asking easy.

## Design choices that reduce the risks

* Credentials that can be presented without contacting the issuer.
* A different identifier or code for each verifier or purpose.
* A simple statement of the required fact, or selective disclosure and derived proofs where the additional protection justifies the complexity.
* Wallets that keep data on the person's own device, encrypted.
* Rules limiting what verifiers collect and keep, with penalties for breaches.
* Private payment options on Web3 networks.
* Regular independent audits of issuers, wallets and major verifiers.

Review [what repeated proofs disclose together](../superintelligence-and-identity/inference-across-services.md). Include timing and requests for help across services using the same supplier.

## What should a service remember?

Assume that a future owner, government or intruder may one day read whatever is kept. [Earlier registers](../background/a-short-history-of-identity-and-identification.md#when-a-register-passes-into-other-hands) were turned against the people in them by authorities who had not created them. Records that no longer exist cannot be misused, so each one needs a reason to be kept and a date to be destroyed.

The library may need a link between a reader and an outstanding loan. A return ends the need to send reminders. A dispute about damage may justify keeping the record longer, but only for those handling the dispute. Keep aggregate borrowing statistics separately. A lender asking for the person's reading history has no claim on it merely because the library once needed a name.

An election office may need to record that an eligible voter received a ballot. The count needs valid ballots and a way to check totals. A log linking each voter to a particular choice would defeat secrecy even if access were restricted to an auditor. Test what order of arrival, assistance appointments and the release of small-group totals could reveal.

A benefits office may need to reopen an earlier refusal. Keep the reason, decision date and evidence relied on for the appropriate challenge period. A system that immediately erases every decision makes correction difficult. One that sends every presentation back to the issuer can create a list of services used. [Following a correction through two services](errors-appeals-and-redress.md) shows a way to avoid both extremes.

If a supplier infers health, religion or political views from a pattern of use, ask who can act on that inference, how someone learns it affected a decision and who can correct it. A rule against publishing one central score leaves [several private scores](../identity-reputation-and-collateral/accountability-without-a-social-credit-system.md) possible.
