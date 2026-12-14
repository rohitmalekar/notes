---
title: "Crypto as money and crypto as infrastructure"
tags:
  - DLT
type:
  - Article
permalink: crypto-as-money-and-infrastructure
canonical: https://themonsoonledger.com/essays/crypto-as-money-and-infrastructure/
date: 2026-12-02
description: "Crypto as money is a store of value that competes with the rupee and gold, and it fills the news because its price moves every day. Crypto as infrastructure is one record that institutions who do not trust each other can all write to, and it is changing how assets are defined, stored, moved and settled. India taxes the first and builds the second, on ledgers it owns."
draft: false
---

Most of the coverage on crypto is about money, because a price is easy to report and a scam gets more clicks. A token crashes, an exchange fails, or, if you are in India, an enforcement agency raids a startup for breaking rules the regulator has not yet written.

Crypto as money is an asset held as a store of value outside the banking system. It competes with the rupee, the dollar and gold.

Crypto as infrastructure, on the other hand, is a coordination layer. Simply put, it is a shared record that many institutions can write to without trusting each other, and without appointing a middleman to hold the master copy. It moves at the pace of regulators and back offices. At the same time, it is changing assumptions finance has run on for decades: how an asset is defined, where it is stored, how it moves and when it is settled.

Most people will meet crypto as infrastructure only when they see the change themselves, like a mutual fund they can redeem at midnight, or money sent to family abroad that arrives within minutes on a Sunday, at a fraction of today's cost.

Since September, I have tracked what is brewing in crypto as infrastructure across five Asian markets for [The Monsoon Ledger](https://themonsoonledger.com/). Crypto as money and crypto as infrastructure use the same technology and ask different questions.

| | Crypto as money | Crypto as infrastructure |
|---|---|---|
| Question it answers | What is this worth? | Who keeps the record? |
| Main users | Individuals and funds | Central banks, depositories, banks, fund houses |
| What it replaces | A currency, or gold | Reconciliation between separate ledgers |
| How India's state meets it | Tax and enforcement | Ledgers it builds and owns |

My read is that crypto as infrastructure can succeed whether or not crypto as money does. What is succeeding so far in Asia is the shared ledger without the open network around it.

## India taxes one and builds the other

Crypto as money reaches Indians through [the tax regime announced in the 2022 Budget](https://www.indiabudget.gov.in/budget2022-23/doc/Budget_Speech.pdf) (paragraph 131), which taxes gains at 30 per cent and deducts 1 per cent at source on transfers above a threshold, and through [FIU-IND's notices to 15 offshore platforms](https://themonsoonledger.com/wire/2026-09-09-in-fiu-notices-15-vda-service-providers/) in September. In the same month SEBI and the Reserve Bank of India (RBI) launched [Demat 2.0](https://themonsoonledger.com/under-the-hood/2026-09-demat-2-tokenised-bonds/), which issued Rs 1,025 crore of tokenised corporate bonds in its first week and settles them against the RBI's wholesale e-rupee at the same moment. The RBI also runs its own Unified Markets Interface for tokenised assets. FWIW, a state that taxes every cryptoasset transfer at source is among the most active builders of shared ledgers.

Those ledgers belong to the state. Demat 2.0's bonds sit on a [[Ethereum Is Winning the Venue and Losing the Settlement Layer in Asia|ledger the depositories own]], and no regulated pilot in India uses a [public chain](https://themonsoonledger.com/state-of-play/public-chains/). India has kept the shared record and left out the open network.

## Defined, stored, moved, settled

Until now, the law alone defined an asset. All five markets still treat a [tokenised security](https://themonsoonledger.com/state-of-play/tokenised-securities-rules/) as the same security under existing law, but the token contract now also defines what a holder can do with it: who it may pass to, and when it can be frozen. What is much less clear is which right the token carries. At [[Tokenizing Bharat - Rules Rails and Rollouts|Devcon in Mumbai]], Pramod Mishra separated a digital twin, which carries the economic right while legal title stays with today's registries, from a token carrying both, which he called far harder to regulate.

Where an asset was stored used to decide who controlled it: a depository or custodian held the record and acted on instructions. On Ethereum mainnet the record sits on a chain no single party runs, so Singapore and Hong Kong put the control in the token. They let regulated issuers use [Ethereum mainnet](https://themonsoonledger.com/state-of-play/public-chains/) if the token carries a holder whitelist, an issuer power to freeze and an issuer power to correct. The chain stores the asset, and the contract does part of the custodian's job.

An asset used to move as a message between separate ledgers, each updated by its owner and reconciled afterwards. On a shared ledger it moves as one change to one record. The firm that built the old model is making the switch. Swift's messaging network let every bank keep its own books for fifty years, and since 9 July 2026 Swift has run a [[Why Some Money Moves in Seconds and Some Takes Days|shared ledger for 17 banks]], including DBS, OCBC, UOB, HSBC and Citi.

Settlement is the slowest to shift. When the asset and the payment sit on one record, both move at the same instant or neither does. Pramod Rao, formerly of SEBI, [[Tokenizing Bharat - Rules Rails and Rollouts|named the cost]]: each trade then settles gross where an exchange nets them today, and a regulator would need to know whether that raises risk across the system. None of the five central banks [[Ethereum Is Winning the Venue and Losing the Settlement Layer in Asia|settles on a public chain]].

## The overlap on Ethereum

On Ethereum the two share a chain. Ether pays for the blockspace a whitelisted fund token uses. Regulators keep their distance from the public chain itself. In Singapore and Hong Kong, Ether has no issuer and so stays out of the lighter treatment given to permissioned tokens. Under the Basel cryptoasset standard, even a bank's own token on a permissionless chain can carry a [risk weight of up to 1,250%](https://themonsoonledger.com/state-of-play/bank-crypto-exposure/). What surprised me is that the software travels further than the network. Japan's DCJPY plans to run on Hyperledger Besu, an Ethereum client, as a [[Ethereum Is Winning the Venue and Losing the Settlement Layer in Asia|consortium chain]]. LF Decentralized Trust, the Linux Foundation body that hosts Besu, says in a [2026 report it commissioned from Ledger Insights](https://www.lfdecentralizedtrust.org/ledger-insights-report-2026) that the three largest central securities depositories, Clearstream, DTCC and Euroclear, have all built projects on Besu, and that Project Agorá, backed by eight central banks including all G7 economies, runs on it.

A bank that runs the EVM privately adopts Ethereum's standard without holding Ether or paying into its fee market. That works for finance. For Ethereum the open question is how much of it stays on mainnet. A permissioned token there still pays gas in Ether, which pays for the network's security. A private copy of the EVM pays nothing.
