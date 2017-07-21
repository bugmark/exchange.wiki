# Table of Contents

1. [Functional Specs](#functional-specs)
1. [IPC Discussion](#ipc-discussion)
1. [Comparables](#comparables)
1. [Potentially Crazy Feature Ideas](#feature-ideas)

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

### Dapp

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

### Oracle feature ideas (should move to oracle repo):

* Feedback to github of market data.  Start with a repo badge (https://github.com/dwyl/repo-badges) to take you to the market, and then see if we can extend that on a per-issue basis somehow, perhaps by allowing the oracle to use labels.

* Restriction modes: Aside from resticting the issues allowed - we might want a setting to restrict the update of issues until they have been checked by the admin.

### Random feature ideas:

* Need to coordinate with Malvika to see what kind data researchers can use to learn how we might collect it into reports.  We need researchy-type questions so we can start to see what should be collected, i.e. How effective are arbitraguers in addressing project management needs?  How effective are they as recruiters?

**See also:** [User Docs](https://mvscorg.github.io/mozdm-design/)
