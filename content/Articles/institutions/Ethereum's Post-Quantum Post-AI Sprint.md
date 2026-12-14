---
title: "Ethereum's post-quantum post-AI (PQAI) sprint"
tags:
  - DLT
type:
  - Article
permalink: ethereum-post-quantum-sprint
canonical: https://themonsoonledger.com/essays/ethereum-post-quantum-sprint/
date: 2026-12-08
description: "On 7 December 2026 Ethereum's core developers cut the Hegota upgrade down to its post-quantum changes, with a mainnet target of April 2027. How the fork narrowed after September, what breaks, what replaces it, and the trade-offs still open for validators and ordinary accounts."
draft: false
---

On 7 December 2026, Ethereum's core developers cut the Hegota upgrade down to its post-quantum changes and set April 2027 as the target for mainnet ([ACDT #106 summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr.json)). In September Hegota was a broad upgrade, one step towards a quantum-resistant chain by December 2029 ([EF protocol priorities](https://blog.ethereum.org/2026/09/07/protocol-priorities)). Over three months, and much faster after Devcon in November, it narrowed to the smallest change that starts the move to quantum-safe signatures.

April would start that move. Hegota would let ordinary accounts switch to quantum-safe keys and let validators register theirs. Validators would keep signing with today's keys until a later fork, known for now as I\* (I-star), the placeholder before it gets a name. It has no date yet ([consensus breakout transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_cl.vtt), 00:23:38; [PQ-CL #6 summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/pqcl/2026-12-01_006/tldr.json), 01:23:30).

Nearly every item on the All Core Devs Testing (ACDT) [agenda](https://ethereum-magicians.org/t/all-core-devs-testing-acdt-106-december-7-2026/30560) bent toward one goal: ship that first step as fast as the client teams can safely test it. Since 23 November the Ethereum Foundation (EF) has grouped this work under the label PQAI, post-quantum and post-AI, a term it credits to Ethlabs ([PQAI #0](https://blog.ethereum.org/2026/11/23/pqai-0)). The threat now has two sources, quantum hardware and AI-assisted cryptanalysis.

## Hegota narrowed over three months

In September Hegota had two headline features. Frame Transactions let an account choose how it signs, which gives ordinary accounts a route to post-quantum keys, and FOCIL forces block builders to include transactions they would rather leave out ([ACDE #245 summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acde/2026-09-10_245/tldr.json), 00:23:06).

**How Hegota narrowed**

| Date | Step | What changed |
|---|---|---|
| 10 Sep 2026 | [Frames headliner](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acde/2026-09-10_245/tldr.json) | Accounts can choose how they sign |
| 8 Oct 2026 | [Account migration in](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acde/2026-10-08_247/tldr.json) | EIP-8298 and EIP-8151; lattice precompile out |
| 3 Nov 2026 | [Devcon](https://blog.ethereum.org/2026/11/25/devcon-mumbai-wrap) | Transition goal moves to late 2028 |
| 12 Nov 2026 | [Post-quantum first](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdc/2026-11-12_191/tldr.json) | Quick Slots withdrawn; key registration proposed |
| 7 Dec 2026 | [Post-quantum only](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr.json) | Every other EIP leaves the devnets |
| April 2027 | [Hegota on mainnet](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr.json) | Accounts can move; validators register keys |
| No date | [I\* (I-star)](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/pqcl/2026-12-01_006/tldr.json) | Validators sign with hash-based keys |

*Source: [ethereum/pm call summaries](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts); EF blog.*

The working target is to "really aim for March, so that we ship it on mainnet on April", with the first joint consensus and execution post-quantum devnet due on Friday 11 December ([transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_corrected.vtt), 00:24:07). One researcher said an end-of-March fork is feasible only with "two, three tiny EIPs", and anything larger points to May or June.

## The threat is forged signatures

### What exactly breaks if PQAI goes unaddressed?

Ethereum runs on two kinds of elliptic-curve signature, and both would break. Every user account signs transactions with the Elliptic Curve Digital Signature Algorithm (ECDSA) on the secp256k1 curve. Every validator, a node that has staked ETH to propose and vote on blocks, signs with BLS on the BLS12-381 curve, which lets thousands of votes fold into one small aggregate.

Both rest on the assumption that nobody can work out a private key from its public key. Shor's algorithm on a large enough quantum computer breaks that assumption. Hash functions like Keccak survive it, so hashing, Merkle trees and addresses are fine.

### Is my account exposed?

It is once it has sent a transaction, because its public key goes onchain with that first transaction. Until then only a hash of the key is visible, and the hash protects it. From then on, anyone with a working attack can derive the private key and sign as that account. For a user that means stolen funds. For a validator it means conflicting votes signed in its name, which get its stake slashed.

### Can someone record my data now and decrypt it later?

No, because Ethereum does no encryption. Nothing recorded today can be decrypted later, so the danger is limited to forged signatures ([transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_corrected.vtt), 00:34:49).

### Why not wait until an attack is real?

Waiting would leave users no time to move, because the first proof of a working attack will probably be a theft. Switching ECDSA off for everyone now would lock most users out of their accounts. Hegota takes the path between the two and builds the way out first. Accounts can add quantum-safe keys, wallets can support them, and under EIP-8151 the old key stops working only for accounts that have moved.

### How much warning will there be?

Probably less than a quantum timeline suggests, because an attack found with AI-assisted cryptanalysis needs no quantum computer and has no hardware milestone to watch. On 6 December the EF [warned](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning) that BN254, a curve used by zero-knowledge proof systems on Ethereum, should be treated as insecure against classical attackers, while saying Ethereum's base layer is not at risk.

## The replacement is a hash-based signature

### What replaces today's signatures?

Ethereum is moving to signatures built only from hash functions, which it already relies on for addresses and state. Their security rests on one property, that nobody can find two inputs with the same hash, which has held up through decades of attack. That makes them the most conservative choice available, and they don't depend on the lattice maths behind most of the post-quantum standards from the US National Institute of Standards and Technology (NIST).

### How does a hash-based signature work?

Ethereum's schemes belong to the XMSS family, the eXtended Merkle Signature Scheme. A key pair is a large Merkle tree of one-time keys, and the public key is just the tree's 32-byte root. Each signature spends one leaf, so the signer has to keep track of which leaves are used, and signing twice with the same leaf can leak the key.

```mermaid
flowchart TD
R["Root<br/>Public key, 32 bytes<br/>Registered onchain"] --> H1["Hash"]
R --> H2["Hash"]
H1 --> L1["Leaf 1<br/>Used"]
H1 --> L2["Leaf 2<br/>Used"]
H2 --> L3["Leaf 3<br/>Next"]
H2 --> L4["Leaf 4<br/>Unused"]
```

*An XMSS key pair. The public key is the root of a tree of one-time keys. Each signature uses one leaf, and the signer records which leaves are spent. A real key has far more leaves than this.*

### Has Ethereum settled on the exact scheme?

The call settled the parameters for both of Ethereum's schemes, leanSPHINCS and leanXMSS: a single-layer tree at 144-bit security, with the specs to soft-freeze by the end of the day. Signatures come to about 5.7KB, down from about 8KB for the earlier 128-bit version, and a two-layer tree would have roughly doubled the size ([summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr.json), 00:14:00 and 00:16:28). The search for external auditors of the Solidity verifier starts on Thursday ([transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_corrected.vtt)).

### What does the switch cost?

| Scheme | Signature size, in bytes |
|---|---:|
| ECDSA (today) | 65 |
| Hegota's leanSig | 5,700 |
| ML-DSA-44 | 2,420 |
| SLH-DSA | 7,856 |

*One signature under each scheme. SLH-DSA is shown at its smallest parameter set; its largest is 49,856 bytes. Source: NIST FIPS 204 and 205; [ACDT #106 summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr.json).*

A 5.7KB signature is nearly 90 times the 65 bytes of an ECDSA signature, which means bigger transactions and more data per block. Checking one in a Solidity contract costs about 400,000 gas, against 3,000 for [ecrecover](https://www.evm.codes/precompiled), and generating a key took about 50 seconds on a Ledger Nano S, with signing at about 20 seconds ([summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr.json), 00:50:01). That matters for anyone who keeps funds on a hardware wallet.

### Why not use the NIST standards?

NIST's two signature standards stayed out of the minimal set. One developer called SLH-DSA ([FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)) too large to be practical onchain and proposed dropping it. The same developer said verifiers for ML-DSA ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)), a lattice scheme with 2,420-byte signatures, now cost under 1 million gas, and suggested revisiting it later; another expected it could still arrive by the end of 2027 ([transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_corrected.vtt)). A client developer argued against adding anything beyond the minimal change, while another argued that shipping one scheme leaves Ethereum no fallback.

## Validators need fewer keys and a kill switch

### Why can't validators simply switch to the new signature?

BLS lets the network squeeze thousands of validator votes into one tiny aggregate, and XMSS can't do that, so the consensus layer's problem is volume. The draft [EIP-8530](https://eips.ethereum.org/EIPS/eip-8530), posted on 3 December, replaces aggregate signatures with STARK proofs, but that switch belongs to the I\* fork.

### What changes for validators in April?

Hegota only prepares validators: they register their XMSS keys ahead of time through [EIP-8483](https://eips.ethereum.org/EIPS/eip-8483), new deposits with old-style BLS withdrawal credentials are blocked, and old deposit data is removed ([summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr.json), 00:23:18). Whether the I\* fork keeps today's consensus design with new signatures or moves to a new design is due to be decided by the end of January ([PQ-CL #6 summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/pqcl/2026-12-01_006/tldr.json), 01:08:13).

### Why does the number of validators matter?

Every validator still signs, so fewer validators means less work for the provers that compress their signatures into STARK proofs. Since the Pectra upgrade a single validator can hold up to 2,048 ETH ([EIP-7251](https://eips.ethereum.org/EIPS/eip-7251)), so operators running many 32 ETH validators can merge them. An analysis cited in the consensus breakout counted about 50,000 unique withdrawal credentials, so full consolidation would leave around 50,000 validators ([breakout transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_cl.vtt), 00:29:54). The protocol rate-limits that merging through a churn limit.

### How fast can validators merge?

On current settings, 75% of stake would sit in consolidated validators by mid-March. Raising the churn limit about 1.5 times in Glamsterdam would bring that to the end of February, a month gained at best, and going further would need a change to the consolidation contract in Hegota ([transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_corrected.vtt), 00:57:06). Client teams on the consensus breakout preferred not to touch Glamsterdam this late, and the decision went to Thursday ([breakout summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr_cl.json)). Another option is to use pre-registration itself: validators that register the same post-quantum key would signal that they mean to merge, and would be consolidated at the I\* fork ([breakout transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_cl.vtt), 00:18:31 and 00:19:12).

### What if an attacker breaks a validator's key before the switch?

The attacker can sign two conflicting votes in the validator's name and get it slashed, which burns stake and ejects it. That risk lasts until the I\* fork, because validators keep their BLS keys after Hegota. One client developer said that cracking a single key would let an attacker slash the entire validator set ([breakout transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_cl.vtt), 00:04:56). The proposed kill switch is for clients to treat any block that contains a slashing as invalid, with a middle ground that accepts up to 5 attester slashings per block.

### What does the kill switch give up?

The kill switch protects honest validators from forged evidence, at the cost of removing the penalty for real double-signing. I read it as censorship written into fork choice, which cuts against Ethereum's own censorship-resistance work, and one researcher on the call offered "protocol-required censorship" as a way to think about it ([transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_corrected.vtt), 01:04:36). Prysm already has an opt-in flag. The call summary records a proposal to make it the default in a release after Glamsterdam, with the decision on Thursday ([summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr.json), 01:05:14).

> if you just crack a single key, then it's already too late
>
> [ACDT #106 transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_corrected.vtt), 7 December 2026, 01:05:03

## User accounts are the unresolved fight

### What does moving my account involve?

The account needs a quantum-safe key, and its old ECDSA key has to stop working everywhere. Switching off the old key is the hard part, because an ordinary account's ECDSA key is its identity, and adding a new key doesn't revoke the old one.

### Which changes make that possible?

On the execution side the core set is a handful of Ethereum Improvement Proposals (EIPs):

- [EIP-8141](https://eips.ethereum.org/EIPS/eip-8141), Frame Transactions, lets an account define its own validation logic, including a post-quantum signature check.
- [EIP-8298](https://eips.ethereum.org/EIPS/eip-8298), SETCODEFROM, lets an account adopt the code of an existing contract, so an account that has delegated to wallet code under EIP-7702 can lock that code in permanently.
- [EIP-8151](https://eips.ethereum.org/EIPS/eip-8151) changes ecrecover, the function contracts use to check an ordinary account's signature, so it stops honouring the old key for accounts that have moved.

### What paths are on the table?

The execution breakout weighed several paths ([summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr.json), 01:08:19). One keeps SETCODEFROM as written, and another folds it into the default account code that Frames provides. The bare minimum writes "a small marker, plus the key to storage", uses that default account code, and switches ECDSA off through [EIP-3607](https://eips.ethereum.org/EIPS/eip-3607) rules and a restricted ecrecover ([transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_corrected.vtt)).

### Why can't developers agree?

Each path protects something different. One developer pushed for the EIP-7702 path, arguing that wallets could "sprint to it" while other integrations would take months. Others favoured a minimal SETCODEFROM, or the least code possible now and fixes in the next fork.

A further view held that the minimal path should be a shrunken Frames: a single frame that verifies a proof, with no EVM execution, in place of a separate post-quantum account scheme. One developer relayed that Frames should be spec and code ready by January. The question went to a post-quantum execution breakout on 8 December, with wallet developers invited.

### Could moving my account break the apps I use?

It could, if EIP-8151 ships as written. Many apps let you approve things by signing a message instead of sending a transaction, such as token approvals, gasless transactions and signed trading orders. The app's contract checks the signature with ecrecover, which returns the address that signed it, and compares that address with the owner it expects. Under EIP-8151, ecrecover returns zero for an account that has moved, so the old key can no longer approve anything.

An analysis of the entire state, presented on the call, found older contracts that would break in two ways ([transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_corrected.vtt)). Contracts that don't check for a zero result can mistake it for a valid signature and be drained. Contracts that hard-code ecrecover's gas cost would fail on every call once its price changes, which would "lock an insane amount of ETH". A contract that only accepts the owner's ECDSA signature also stops recognising an owner who has moved, as the sequence below shows.

```mermaid
sequenceDiagram
participant O as Account owner
participant E as Ethereum
participant C as Older contract (can't be upgraded)
O->>E: 1. Adds a post-quantum key (EIP-8141 or EIP-8298)
Note over E: 2. Stops honouring the old ECDSA key (EIP-8151)
C->>E: 3. Checks the owner's signature with ecrecover
E->>C: 4. Returns zero for the moved account
Note over C: 5. Funds that need that signature are stuck. A contract that mishandles zero can be drained
```

*An account moves, and an older contract stops recognising it. Under EIP-8151, ecrecover returns zero for an account that has code. A contract that cannot be upgraded and has no other way to authorise its owner keeps the funds. Source: [EIP-8151](https://eips.ethereum.org/EIPS/eip-8151) and ACDT #106 transcript.*

The counterargument is that nothing changes for accounts that don't move. Both are true: the owner opts in, but the contracts holding the owner's tokens never agreed to the new behaviour, and many of them can't be upgraded. EIP-8151 stays in the devnet for now, and its inclusion turns on the breakout's analysis ([summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr.json), 01:39:01). Until that is settled, anyone moving an account would need to check that the contracts holding their assets can verify signatures from a smart account, which contracts that support [ERC-1271](https://eips.ethereum.org/EIPS/eip-1271) can.

## Open questions for the coming weeks

The decisions still open will decide how much of Ethereum's existing software survives the switch.

- Thursday's call: the formal FOCIL decision, the consolidation churn increase, and possibly the slashing switch
- The I\* fork: whether validators move to post-quantum signatures under today's consensus design or a new one, due by the end of January, and when it ships
- The account path: SETCODEFROM, self-delegation through [EIP-7851](https://eips.ethereum.org/EIPS/eip-7851), the EIP-7702 route, or a shrunken Frames, settled in the breakouts
- EIP-8151: whether the state analysis holds up, and what happens to contracts that hard-code ecrecover
- External audits of the Solidity verifier for the 144-bit parameters
- Any official word on whether AI-assisted cryptanalysis reaches secp256k1 or BLS12-381

## Sources

- [ACDT #106 agenda and notes, Ethereum Magicians](https://ethereum-magicians.org/t/all-core-devs-testing-acdt-106-december-7-2026/30560)
- [ACDT #106 summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr.json) and [transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_corrected.vtt)
- [ACDT #106 consensus breakout summary](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/tldr_cl.json) and [transcript](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdt/2026-12-07_106/transcript_cl.vtt)
- [ACDE #245 summary, 10 September 2026](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acde/2026-09-10_245/tldr.json)
- [ACDE #247 summary, 8 October 2026](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acde/2026-10-08_247/tldr.json)
- [ACDC #191 summary, 12 November 2026](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/acdc/2026-11-12_191/tldr.json)
- [PQ-CL breakout summary, 1 December 2026](https://github.com/ethereum/pm/blob/master/.github/ACDbot/artifacts/pqcl/2026-12-01_006/tldr.json)
- [EF Devcon 8 recap, 25 November 2026](https://blog.ethereum.org/2026/11/25/devcon-mumbai-wrap)
- [PQAI #0, EF blog, 23 November 2026](https://blog.ethereum.org/2026/11/23/pqai-0)
- [Hegota roadmap page, ethereum.org](https://ethereum.org/roadmap/hegota/)
- [EF Protocol priorities, September 2026](https://blog.ethereum.org/2026/09/07/protocol-priorities)
- [EF BN254 security warning, 6 December 2026](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning)
- [EIP-8141: Frame Transactions](https://eips.ethereum.org/EIPS/eip-8141)
- [EIP-8298: SETCODEFROM](https://eips.ethereum.org/EIPS/eip-8298)
- [EIP-8151: Account Code Restricted ecRecover](https://eips.ethereum.org/EIPS/eip-8151)
- [EIP-8530: Post-Quantum Consensus Signatures](https://eips.ethereum.org/EIPS/eip-8530)
- [EIP-8483: Post-Quantum Material Registration](https://eips.ethereum.org/EIPS/eip-8483)
- [NIST FIPS 204, ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) and [FIPS 205, SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)
- [Vitalik Buterin on X, 8 December 2026](https://x.com/VitalikButerin/status/2130154239066562998)
