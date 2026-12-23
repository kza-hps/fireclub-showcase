# FIRECLUB

**Can a home work financially when each person only needs it for part of the week?**

[Explore FIRECLUB](https://fireclubhouse.com) · [Kauri Willie Tukere](https://github.com/kza-hps) · Prototype and pilot planning

Imagine travelling to Auckland every Tuesday and Wednesday. A full week’s rent buys five nights you won’t use. A nightly booking leaves you looking for a room again next week. FIRECLUB explores a third option, a recurring subscription for those same two nights.

As founder, I designed the subscription model, led AI-assisted development and tested what would have to be true before committing to a property.

## Two decisions, two tools

| Tool | Decision | What the prototype does |
| --- | --- | --- |
| FIRECLUB | Does this home fit my week? | Lets a commuter compare flexible stays with a recurring subscription, choose nights and see the price. |
| FIREPROOF | Could this home support those commitments? | Models the booking mix, operating costs, owner return and subscriber cost before a decision to open. |

I kept property modelling separate from the booking journey. A commuter needs to know whether a room is available and what it costs. The person assessing the home needs to understand what happens if several people want the same nights.

## The test that matters most

Averages can hide a bad week. For the proposed pilot I set an opening criterion of at least 105% cost coverage from committed income in **each of 13 weeks**. These are illustrative test inputs.

| Scenario | First 12 weeks | Week 13 | Decision on cost coverage |
| --- | ---: | ---: | --- |
| Steady demand | 105% each | 105% | Pass |
| Late shortfall | 110% each | 100% | Hold |
| Revised commitments | 110% each | 106% | Pass |

The second home would look healthy on average. The weekly check flags the gap while there is still time to revisit the proposed bookings or costs. Passing this test alone does not authorise a home to open.

## What changed during testing

I used coding agents to implement changes, reviewed proposed changes and checked user journeys with simulated bookings and payments.

- **Cancellation.** A single refund figure was hard to reconcile when someone paid partly with credit. I had the screen separate the original amount, simulated cash refund, restored credit and remaining balance, then checked the figures against the ledger.
- **Household decisions.** When the proposed group changes, a person’s earlier decision may no longer apply. I introduced a fresh sharing step for the new group while preserving existing agreements.

## What a pilot still needs to prove

Will commuters commit to regular nights at a price that works for them? Can enough different schedules fit together in one home? How much time does a host actually spend on changeovers?

Those questions need evidence from a real pilot. The scenarios above describe prototype behaviour and do not represent revenue, occupancy results or legal approval. The application source and operating records remain private.
