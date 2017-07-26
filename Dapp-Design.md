# Table of Contents

1. [Functional Specs](#functional-specs)
1. [User Stories](#user-stories)
1. [IPC Discussion](#ipc-discussion)
1. [Comparables](#comparables)
1. [Potentially Crazy Feature Ideas](#feature-ideas)

## User Stories

```Joe wants emoji on his blog. Joe sees that the project has an existing bug 31337: "Add emoji support." Joe proposes a smart contract: I will invest $9 if I can collect $10 on Sept. 1 if bug 31337 is unfixed. Jane sees the smart contract proposal. She counter-offers: I will invest $1 and collect $10 on Sept. 1 if bug 31337 is fixed. The smart contract is formed automatically. Joe invests $9.25 and Jane invests $1.25. Jane fixes the bug and the project maintainer closes it. She receives $10. The oracle that closed the smart contract receives $0.50.```

## Functional Specs

[[Dapp-V0-Functional-Specs|Dapp-V0-Functional-Specs]] - basic success flow of minimal smart contract

[[Dapp-V0.1-Functional-Specs|Dapp-V0.1-Functional-Specs]] - minimal dapp ui to go with the V0 contract

## IPC Discussion

[[https://github.com/mvscorg/xdmarket/wiki/images/bugmarket_ipc_discussion.png]]

## Comparables

List here projects with design elements that we might want to emulate

- Augur https://app.augur.net/
- Gnosis https://gnosis.pm/
- Good Judgement https://www.gjopen.com/
- Iowa Electronic Markets http://tippie.biz.uiowa.edu/iem/
- Inkling https://home.inklingmarkets.com
- Predictious https://www.predictious.com/
- Predictit https://www.predictit.org/

## Feature ideas

### Dapp Feature ideas

* Futures - as described elsewhere

* Odds - 10:1 - I give you 10 bucks if x happens, you give me 1 if not.

* Payout algo contracts for installment or other payout mechanisms

* Scoring algo contracts for user reputation

* User data - we want pseudonymous users, but it would be nice to allow them to register metdata.

* ERC20 contracts - all bounties and forecasts are tradeable.

* User portfolios - a user contract is created at signup that holds all their bid contracts - it's tradable as well as a derivative.

* Whisper - add secure messaging between users

* Crowdfunding - make it possible to add to a reward or a future contract - join in with others.

* Crowdfunding milestones - make it possible to build a milestone and payout each time an issue that is declared in that milestone is resolved.

* Restrict reward to a github ID - "I will pay X if Y is closed by DATE by PERSON" 

### Oracle feature ideas:

* Feedback to github of market data.  Start with a repo badge (https://github.com/dwyl/repo-badges) to take you to the market, and then see if we can extend that on a per-issue basis somehow, perhaps by allowing the oracle to use labels.

* Restriction modes: Aside from resticting the issues allowed - we might want a setting to restrict the update of issues until they have been checked by the admin.

### Random feature ideas:

* Need to coordinate with Malvika to see what kind data researchers can use to learn how we might collect it into reports.  We need researchy-type questions so we can start to see what should be collected, i.e. How effective are arbitraguers in addressing project management needs?  How effective are they as recruiters?

**See also:** [User Docs](https://github.com/mvscorg/bugmark-design)
