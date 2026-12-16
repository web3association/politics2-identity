---
description: >-
  What issuers, wallet providers, verifiers and ledger observers can see in
  Alice's example, and the design choices that limit it.
---

# Privacy, surveillance and uses people did not agree to

Every identity system creates records, and every record can be misused. The design question is who can see what, and how hard it is to combine records into something nobody agreed to.

<br>

## What each party can see in Alice's example

| Party                                | What it can see                                                       | What it should not see                                          |
| ------------------------------------ | --------------------------------------------------------------------- | --------------------------------------------------------------- |
| The council, as issuer               | That Alice holds a residency credential                               | Where and when she uses it, or how she votes                    |
| The wallet provider                  | Possibly everything Alice holds and does, depending on the design     | Nothing, if the wallet encrypts data on her device              |
| The consultation system, as verifier | That an eligible resident took part once                              | Her name, address or other credentials                          |
| The landlord, as verifier            | Her reference and Ben's guarantee                                     | Her record of past roles or her votes                           |
| The council's permit system          | That an assistant is acting for the permit holder, within its mandate | Her other credentials, or what else the assistant does for her  |
| Anyone watching a public ledger      | Transactions linked to her wallet                                     | Her identity, unless the wallet has been linked to it elsewhere |

<br>

## How separate records get linked

* **Shared identifiers.** If the same number or key is used everywhere, records can be joined.
* **Issuer tracking.** If verifiers check back with the issuer each time, the issuer learns where a credential is used.
* **Correlation.** Timing, location, device and payment data can link activity even without shared identifiers.
* **Public ledgers.** A wallet linked once to a name, through an exchange or a payment, exposes its whole history.
* **Sharing and sale.** Verifiers can pass on what they learn, legally or not.

<br>

## Verifiers demanding more than they need

Even when credentials support selective disclosure, a verifier can ask for everything, and a person who needs the service may have little choice. Remedies include rules that limit what each kind of verifier may request, wallets that warn users when a request looks excessive, and a way to report verifiers that ask for too much. Under the European Digital Identity Wallet regulation, organisations that want to request data from wallets must register and state what they intend to ask for.

<br>

## Identity checks spreading to new uses

A credential designed for one purpose can become required for others. Age checks spread to news sites, residency credentials become needed in shops, records of past roles become a condition of jobs. Each step may seem reasonable, but together they build the comprehensive tracking the system was meant to avoid. New compulsory uses should need a public decision, as [accountability without a social credit system](../identity-reputation-and-collateral/accountability-without-a-social-credit-system.md) argues.

<br>

## Design choices that reduce the risks

* Credentials that can be presented without contacting the issuer.
* A different identifier or code for each verifier or purpose.
* Selective disclosure and zero-knowledge proofs as the default.
* Wallets that keep data on the person's own device, encrypted.
* Rules limiting what verifiers collect and keep, with penalties for breaches.
* Private payment options on Web3 networks.
* Regular independent audits of issuers, wallets and major verifiers.

Review [what repeated proofs disclose together](../superintelligence-and-identity/inference-across-services.md). Include timing and requests for help across services using the same supplier.
