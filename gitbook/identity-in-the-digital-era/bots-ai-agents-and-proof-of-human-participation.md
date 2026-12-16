---
description: >-
  Three different assurances, a human present, a unique person and an authorised
  agent, and where AI makes each harder to give.
---

# Bots, AI agents and proof of human participation

Automated accounts have long been a nuisance online. Capable AI agents change the problem. They can write, talk, solve puzzles and hold conversations well enough to pass as people, and they can also do useful work on people's behalf. The question is no longer only whether something is a bot, but what assurance a particular decision needs.

<br>

## Three different assurances

* **A human is present now.** A live check that a real person, rather than a program, is taking part in this interaction. Useful for a community discussion that wants human voices, or for slowing automated sign-ups.
* **A unique person enrolled once.** Evidence that this participant is one person who has not enrolled before under another name. Needed for a referendum or a one-off payment. [Counting each person once](../self-sovereign-identity/counting-each-person-once.md) covers how this can be done.
* **An authorised agent is acting for a person.** Evidence that a program is acting on behalf of a specific, accountable person, within limits that person has set. Needed when an AI assistant books appointments, pays recurring bills or votes according to standing instructions.

The three are independent. A unique person may delegate to an agent, a human present now may have enrolled many times, and an agent may be entirely legitimate. Asking for the wrong assurance either shuts out legitimate uses or lets the real risk through.

| Decision                                    | Assurance needed                                               |
| ------------------------------------------- | -------------------------------------------------------------- |
| An online discussion about a local park     | A human is present, and ideally a resident                     |
| A binding referendum                        | A unique, eligible person, voting once                         |
| A recurring payment made by an AI assistant | An authorised agent acting within limits set by a known person |

<br>

## Where existing checks are weakening

* **Puzzles.** CAPTCHAs ask people to read distorted text or pick out images. Research has found that automated solvers now pass many of them faster and more accurately than people do, so solving one shows little.
* **Photos and video.** A selfie compared with a document photo can be defeated by generated faces and real-time video deepfakes. Liveness checks, which ask the person to move or respond, raise the cost of an attack without removing it.
* **Voice.** Voice recognition used as a password has been fooled by voice-cloning software.
* **Writing.** Text can no longer be assumed to come from a person, so a stream of convincing comments says nothing about how many people wrote them.

<br>

## What this means for the proposals here

AI makes it both more important and harder to show that a participant is a real, distinct person. It is more important because communities and votes need a way to count people rather than accounts. It is harder because the cheapest signs of humanity are now easy to fake. Registers that already count each person once, such as a council's register of residents, are much less affected, which is one reason to build on them.

The answer is not to treat all automation as hostile. An agent acting for a known person, with a credential that states what it may do, can be welcomed in many places where an anonymous bot cannot. [Online communities, age checks and human-only spaces](../wider-uses-of-identity/online-communities-age-checks-and-human-only-spaces.md) looks at how a forum might allow authorised agents while keeping some spaces for humans only, and [acting with authority](../wider-uses-of-identity/acting-with-authority.md) at how authority to act for someone else is shown.

Eligibility adds a further question. Someone can satisfy an interaction check and still live outside the voting district. Compare [imitation](../superintelligence-and-identity/convincing-impersonation.md), [one count per entitlement](../superintelligence-and-identity/proof-of-personhood.md) and [an agent acting with permission](../superintelligence-and-identity/agent-authority.md).
