---
description: >-
  People holding their own credentials and peers vouching for what they know, as
  two ways to spread the work of recognition.
---

# User-held credentials and community vouching

Two other approaches spread the work of recognition more widely. In one, people hold their own credentials and present them when needed. In the other, people vouch for one another.

## Credentials people hold themselves

A paper certificate already works this way. A university awards a degree certificate, the graduate keeps it and shows it to employers, and the employer checks the university's seal without needing to contact the university, though it may. Digital credentials can follow the same pattern and allow automated checks for changes after issue. The issuer signs a credential with a cryptographic key, the holder keeps it in a wallet, and a verifier checks the signature against the issuer's published key.

* **Who checks the facts?** The issuer, once.
* **Who maintains the credential?** The holder keeps it, and the issuer can revoke it.
* **Who sees later use?** A verifier sees the presentation. The issuer may see a request for an update and a wallet supplier may see usage information.
* **Who can suspend or restore access?** The issuer can revoke and reissue, and the holder decides when to present.

This is the basis of self-sovereign identity, explained in [what self-sovereign identity is and how it works](../self-sovereign-identity/what-self-sovereign-identity-is-and-how-it-works.md).

## Community vouching

In community vouching, people who know someone attest to facts about them. A neighbour confirms occupancy, a colleague describes a task they watched and a community leader confirms where a family lives in a village with no formal addresses. A promise to pay someone else's debt adds a quite different obligation. Online, web-of-trust systems let people sign one another's keys, and some online communities ask existing members to vouch for new ones.

* **Who checks the facts?** People with direct knowledge.
* **Who maintains the record?** Often no one centrally, because the attestations are the record.
* **Who sees later use?** That depends on whether attestations are public.
* **Who can suspend or restore access?** Attesters can withdraw their vouching, and communities can set rules for challenges.

Vouching reaches people no institution has recorded, draws on real knowledge and needs no single gatekeeper. It also favours people with large or well-connected networks, is open to collusion by groups vouching for fake members, is hard to extend beyond communities whose members know each other, and puts pressure on the people asked to vouch.

## Different sources, different claims

The same person can be described by several sources, each with standing to say different things:

| Source                             | What it can credibly say about Alice                                               | What it cannot say                  |
| ---------------------------------- | ---------------------------------------------------------------------------------- | ----------------------------------- |
| The council                        | She lives in the district                                                          | Whether she is good at her job      |
| A professional body                | She holds a qualification and is in good standing                                  | Where she lives                     |
| A housing cooperative's members    | They appointed her to oversee its automated services for a year, and she completed the term | Whether she pays her rent           |
| A neighbour                        | She has lived next door for two years and is known locally                         | Her legal name, if they never asked |
| A colleague guaranteeing a deposit | They will pay up to £100 if she does not                                           | Anything beyond their own promise   |

A good system lets each source say what it knows, and lets the person combine those statements as each decision requires. A person who can present separate records has less reason to depend on a single register. Where the records conflict, [an independent hearing](../understanding-identity/proving-a-fact-for-the-first-time.md) may matter more than who holds them.
