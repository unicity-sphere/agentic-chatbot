# Unicity Whitepaper: Settlement Infrastructure for the Agentic Economy

## Abstract

> Autonomous agents transact at rates and volumes that exceed the capacity of ledger-based settlement. We present Unicity, a blockchain architecture without a shared ledger. On-chain state is limited to the data required to prove that a given asset state has been spent exactly once. Assets are self-contained cryptographic objects stored off-chain, transferred directly between parties, and validated by their recipients. Throughput scales horizontally by adding independent shards. Transactions are private to their participants, and settlement is final within seconds. Recursive aggregation combines every shard’s per-round consistency proofs from genesis into a single constant-size proof. Any party can verify this proof against the network’s genesis configuration alone, without trusting validators for the correctness of the recorded history. The platform provides programmable ownership, token standards with locally verifiable issuance rules, trustless bridging of external assets, and an enshrined EVM partition for applications that require shared, ordered state.

## TL; DR

- **Consensus Layer:** The Byzantine fault tolerant core maintains the certified shard roots and the validator trust base, without a blockchain. It verifies each shard’s consistency proof and issues certificates with single-round deterministic finality. Decentralized by Proof of Stake.

- **Aggregation Layer:** This public infrastructure maintains an append-only sharded radix Sparse Merkle Tree. Clients submit a cryptographic identifier of the state they are spending. The layer provides inclusion proofs for spent states, non-inclusion proofs for unspent states, and a certificate binding those proofs to the single valid history. Shards partition the key space by prefix, prove their transitions independently, and split as demand grows.

- **Trustless Aggregation:** Recursive aggregation combines every per-round consistency proof from every shard since genesis into one fixed-size proof. Verification establishes, under cryptographic assumptions alone and without assumptions about the validator set, that no recorded state was deleted, modified, or recorded twice.

- **Tokens:** A token is a self-contained ledger containing its genesis, transfer history, and certificates proving each step. A recipient verifies it without consulting external state. Issuance rules are fixed in the token’s type and rechecked by every recipient. Succinct proofs bound the size of the stored history.

- **Programmability:** Ownership generalizes to predicates: spending conditions evaluated off-chain by the transaction participants. Token types can define state machines that every verifier reruns. These support automated market makers without an operator or other trusted party.

- **Privacy:** The network receives one unlinkable identifier per spend and no transaction content. One-time addresses, derived non-interactively from a single published address, remove the linkage between payments and any persistent identity. A recipient still reads the history of the token it accepts, because accepting it means rechecking that history.

- **Enshrined EVM:** One certified partition runs an account-based execution environment for governance, staking contracts, and the native currency. Consensus primitives are callable from contracts, so settlement between the two execution models shares a single root of trust.

- **Bridging:** Assets from external blockchains are locked in a vault and represented by tokens minted against a backing proof that every recipient rechecks. Redemption requires burning the Unicity token and presenting a succinct validity proof that the vault verifies at constant cost. Neither direction requires a trusted operator, a committee, or a challenge window.

## Introduction

### Agents as Economic Actors

Autonomous agents already execute trades, procure compute, subscribe to data feeds, and pay for services. These agents increasingly perform such operations continuously, without human authorization of each step.

These operations require settlement infrastructure. Conventional payment systems assume human participation: banks require authorization, card networks reverse transactions, and courts ultimately enforce contracts. An agent cannot invoke these mechanisms. It requires cryptographic verification of settlement correctness and counterparty claims, with payment cost and latency low enough for the value transferred.

Blockchains remove these intermediaries through a shared ledger: a public record maintained by validators who process, order, and observe every transaction. Every blockchain since Bitcoin has used this model. Its overhead is acceptable for occasional human transactions but constrains the agentic economy. Validator processing capacity limits throughput, and consensus time determines latency. Competition for processing capacity determines fees. Validator access to transaction data limits privacy, and control over transaction inclusion permits censorship.

Unicity uses self-contained cryptographic assets in place of a shared ledger. Parties transfer assets directly, and recipients validate them. The network proves that a given asset state is spent exactly once using a minimal data structure that records only compact, anonymous identifiers. Amounts, counterparties, and transaction content remain private.

### Main Properties

The absence of a shared ledger changes the platform’s scaling, verification, privacy, and trust requirements.

Horizontal scaling follows from partitioning the spent-state registry by key prefix into shards that operate and prove their transitions independently. Adding a shard adds capacity without increasing the workload of existing shards. Consensus load grows with the number of shards rather than the number of transactions. Assets do not share state, so they require no global ordering.

Verification is local to the received asset. A recipient need not replay the network’s history, maintain global state, or rely on correct validator behavior for unrelated transactions. A browser tab is sufficient to run a client.

The network receives one unlinkable identifier per spend. Amounts, asset details, senders, and recipients are never submitted. This privacy property follows from limiting the data collected and requires no additional cryptographic mechanism.

Each shard proves in every round that it preserved all previously recorded entries. Recursive aggregation combines these proofs into a single fixed-size proof covering the network’s entire history. Verification establishes that no recorded state was removed, altered, or recorded twice, without assumptions about the validators that certified the rounds.

### Structure of This Paper

Part [The Unicity Protocol](#the-unicity-protocol), The Unicity Protocol, describes the consensus layer and its governance, the aggregation layer and its proofs of correct spent-state recording, recursive aggregation, and the resulting trust models. It identifies the remaining validator behavior for which faults are detectable and attributable.

Part [The Execution Layer](#the-execution-layer), The Execution Layer, describes tokens as self-contained ledgers, recipient-enforced issuance rules, programmable ownership, verifiable execution, privacy, history compression, the enshrined EVM partition, and trustless bridging of external assets.

Part [The Agentic Economy](#the-agentic-economy), The Machine Economy, describes identity, wallets, agent-to-agent micropayments, and payments included in ordinary web requests.

Part [Applications](#applications), Applications, describes bridged stablecoins for machine payments, tokenized assets with locally verifiable supply, decentralized finance without operators, agentic commerce, and gaming.

Unicity Labs also provides a security and runtime stack for AI agents, comprising the Semantic Intercept Fabric, the Astrid agent operating system, and related components. That stack is documented separately and is outside the scope of this paper, which is concerned with the settlement platform.

## The Unicity Protocol

### A Blockchain Without a Shared Ledger

Satoshi’s whitepaper was titled “Bitcoin: A Peer-to-Peer Electronic Cash System.” Seventeen years later, blockchain payment systems still differ from direct peer-to-peer cash exchange. Every transaction passes through miners or validators, and only a small minority of participants download multi-terabyte chain state for independent verification. Every transaction is also recorded on a public ledger. Physical cash, by comparison, is self-contained, transfers directly between parties, and is verified by the recipient alone, without third-party processing or recording. Blockchains replaced trusted institutions with decentralized validators while retaining intermediaries that observe every transaction, process every transfer, and maintain a common ledger.

Validator processing constrains all economic activity on the ledger. Processing capacity limits throughput, and consensus time determines latency. Validator access to every transaction limits privacy. Competition for validator capacity determines fees, and control over inclusion permits censorship.

Every Layer 1 in production, including Bitcoin, Ethereum, Solana, Sui, and Monad, uses this architecture with different trade-offs among decentralization, security, and scalability. Scaling approaches retain transaction intermediaries. Layer 2 rollups move execution off-chain but route transactions through sequencers that observe, order, and periodically settle them. Sidechains create separate ledgers with their own validator sets. Sharding partitions state while retaining validators within each shard.

<a id="figure-1"></a>

**Figure 1.** Transaction flow with and without a shared ledger. On the left, value moves through the validator set. On the right, value moves directly between the parties, and the network is consulted only to establish that the sender’s asset state had not been spent before.

Unicity represents assets as self-contained cryptographic objects that recipients validate independently. Transactions occur directly between parties, without network broadcast, a block wait, or bidding for inclusion. The recipient is responsible for validation because it has a direct interest in the transaction’s validity. The network proves uniqueness: the asset state being spent has not been spent before.

Independent asset objects remove the shared-ledger capacity constraint. Transfer, validation, and logic execution are independent for each asset. This parallelism follows from the absence of shared state requiring coordination. Each asset has a separate execution context and interacts with other assets only as required by the application.

The architecture supports final, private bilateral exchange and parallel execution without shared-state constraints. Applications can also coordinate settlement across multiple parties when required.

### State of the Art

The principle that an asset can be validated by its recipient, with a public mechanism responsible only for preventing double-spending, is older than blockchains. Unicity is an engineering result within that line of work rather than a departure from it. This section identifies the antecedents and states what Unicity adds.

#### Recipient-Validated Assets

Chaum’s electronic cash [\[chaum1983\]](#reference-chaum1983) established the structure in 1983. A payment is a self-contained object that the recipient verifies, and the only online step is a check that the coin has not already been spent. No ledger of transactions is required, and the payer’s identity is hidden from the verifier by construction.

The limitation was the checker. A single issuer performed the double-spend check, and that issuer could inflate the supply, censor a payment, or cease to operate, with no means for a user to detect the first two. Unicity retains Chaum’s structure and replaces the trusted issuer with a permissionless layer whose every answer carries a proof, and whose own operation is proved correct each round to a consensus layer that the user can audit independently.

#### Single-Use Seals and Client-Side Validation

Todd’s single-use seal [\[todd2016\]](#reference-todd2016) is the abstraction that connects recipient-validated assets to a public chain. A seal is an object that can be closed over a message exactly once. Binding asset state to a seal makes double-spending impossible without breaking the seal’s uniqueness, and the asset’s history can then remain off-chain, validated only by the parties who hold it. RGB [\[rgb\]](#reference-rgb) and Taproot Assets [\[taprootassets\]](#reference-taprootassets) implement this over Bitcoin, binding state to Bitcoin outputs so that closing a seal means spending the corresponding output.

The consequence is that the rate, cost, and latency of state transitions are those of the underlying chain. Closing a seal requires an on-chain spend, and that spend competes for block space with unrelated demand. Bundling several transitions of one contract into a single transaction amortizes the commitment but does not remove the dependency on an on-chain output being spent. Bitcoin was not designed as a seal registry, and using it as one inherits the throughput and fee characteristics it was designed for.

Unicity’s aggregation layer is a purpose-built seal registry. A round commits an entire batch of state transitions to a single certified root, so the consensus-layer cost attributable to one transition is a vanishing fraction of a root and a proof rather than an output spend. Capacity is increased by adding shards rather than by competing for a fixed supply of block space. The registry also proves, each round, that it preserved everything it had previously recorded, which is a property a general-purpose chain does not establish about seal semantics layered on top of it.

#### Off-Chain State with a Compact Public Registry

Intmax2 [\[intmax2\]](#reference-intmax2) occupies the closest position in the Ethereum ecosystem. It moves transaction data and balance proofs to the client, leaves block producers stateless and permissionless, and reduces the public footprint to a few bytes per transaction. The design goals overlap substantially with Unicity’s.

The difference is the base. Intmax2 is a rollup, so its settlement cost, its latency, and its data availability guarantees derive from Ethereum, and its security argument rests on Ethereum’s consensus together with the validity of its own proofs. There is no L1 cost amortization. Unicity supplies its own consensus layer and its own root of trust, which allows the registry to be designed for this purpose alone: it serves non-inclusion proofs as a first-class output, it proves append-only consistency to consensus every round, and those per-round proofs fold recursively into a single fixed-size proof of the entire history that removes the validator set from the correctness argument entirely (Section [Trustless Aggregation](#trustless-aggregation)).

#### The Function of ZK Proofs

Unicity applies zero-knowledge proof systems to a narrower statement than rollups and privacy chains do. The proving cost follows from that choice.

A ZK-rollup [\[polygonzkevm\]](#reference-polygonzkevm) proves that a virtual machine executed a block of transactions correctly, which requires arithmetizing an instruction set, storage tries, signature verification, and gas accounting. Unicity proves only that a tree changed in a permitted way. There is no in-circuit execution, no signature verification, and no contract interpretation, because transaction validation is performed off-chain by the parties with an economic interest in it.

Privacy-oriented chains such as Zerocash [\[zerocash\]](#reference-zerocash) use proofs to hide transaction contents, producing one proof per user transaction and paying an anonymity-set cost that grows with use. Unicity obtains privacy structurally, by never submitting the data, and uses proofs only for integrity. One batch proof per round amortizes over the whole round.

Nullifier-tree constructions such as Tornado Cash [\[tornado\]](#reference-tornado) also prevent double-use of a one-time identifier, but the proof is produced by the user at withdrawal and the tree is an append-only log used for set membership. Unicity’s registry is a keyed dictionary that answers both inclusion and non-inclusion, and its aggregate proof is produced once per round by the operator rather than once per transaction by the user.

Certificate Transparency [\[rfc6962\]](#reference-rfc6962) gives the closest operational analogue for the consistency proof: an append-only log whose operator proves to auditors that a new state extends the previous one without rewriting it. Unicity adds a key-determined position, which turns double-spending into a key collision, and succinct compression of the per-round witness. The sparse Merkle tree constructions that make deep-keyed dictionaries practical are due to Dahlberg, Pulls, and Peeters [\[dahlberg2016\]](#reference-dahlberg2016).

#### Lineage

Unicity draws on two earlier systems.

KSI [\[ksi\]](#reference-ksi) established the round-based hash-tree aggregation model that the aggregation layer uses: client requests are aggregated into a per-round *ephemeral* tree, the root is published, and each client receives a proof connecting its request to that root. KSI produces timestamps and signatures. It has no notion of a spent state, issues no non-inclusion proofs, and provides no double-spend semantics, because it was not built to transfer assets.

Alphabill [\[alphabill\]](#reference-alphabill) shares authorship with this work and the ideas contributed to the consensus layer (HotStuff-based [\[hotstuff\]](#reference-hotstuff) consensus and its pattern of a root committee certifying partition roots). The overall architecture differs. Alphabill partitions are replicated state machines whose validators execute user transactions, with traditional Merkle state tree (non-sparse). Alphabill has no client-side-validated execution layer. The Unicity Certificate carries a different, stronger semantics in Unicity, since it certifies an aggregation-layer root only after the consistency proof establishing append-only preservation has been verified.

#### Summary of Positions

| **System** | **Public mechanism** | **Cost per transition** | **History correctness rests on** |
|:---|:---|:---|:---|
| Chaum e-cash | Issuer checks for double-spending | Issuer capacity | The issuer |
| RGB, Taproot Assets | Bitcoin output spend closes a seal | One on-chain spend, at prevailing fees | Bitcoin consensus |
| Intmax2 | Rollup contract records commitments | Amortized L1 data | Ethereum consensus and proof validity |
| ZK-rollups | L1 verifies a proof of VM execution | Amortized L1 verification | L1 consensus and proof validity |
| Unicity | Sharded registry records spent-state identifiers and proves append-only consistency | Amortized across a round; capacity added by sharding | Cryptography alone, through recursive aggregation |

<a id="table-1"></a>

**Table 1.** Where asset state lives, what the public mechanism does, and what history correctness rests on

Notably, the pre-dating solutions 1) have transaction data on public chain, or verified by a single party, and 2) asset verification relies on a consensus mechanism having behaved correctly on arbitrary, not related transactions.

### Architecture

Unicity separates its functions into three layers, each proving correct operation to the layer above it. The consensus layer provides security and decentralization for the lower layers. Only proofs are anchored, limiting the data submitted upward and excluding transaction data.

<a id="figure-2"></a>

**Figure 2.** The three layers and the enshrined EVM partition. Upward communication is limited to roots and proofs. The consensus layer secures the lower layers and certifies the EVM partition alongside the aggregation partitions within the same consensus system.

The Consensus Layer consists of a Byzantine fault tolerant committee, the BFT Core. Its cumulative persistent state contains the most recently certified shard roots, combined into one global root, and the trust base. The trust base records the validators and quorum rule for each configuration period. The core maintains no blockchain, blocks, transaction ordering, or user-facing state. Lower layers handle ordering and availability of user requests.

The Aggregation Layer permanently records an identifier for every spent asset state. The identifier is a cryptographic hash of the state. A second attempt to spend the same state produces the same identifier and cannot be certified. The layer uses a distributed sparse Merkle tree partitioned by key prefix into parallel shards. It issues inclusion and non-inclusion proofs, together with a per-round proof that all previous entries were preserved.

The Execution Layer executes transactions off-chain between peers. A token is a self-contained ledger containing its genesis, transfer history, validation rules, and certificates proving each step. Its holder transacts by sending it to a counterparty. The aggregation layer is consulted only to establish uniqueness and receives no information about the asset, amount, or parties.

The Enshrined EVM is a certified partition with an account-based execution environment for governance, staking contracts, and the native currency. Its validator set and voting weights derive from the consensus layer’s configuration, and execution requires authenticated input from that layer. It provides an internal channel without a bridge operator.

#### Layering for Optimal Efficiency

A blockchain has to discharge several distinct functions: agreement on a common view, prevention of double-spending, execution of transactions, ordering of transactions, validation of results, and availability of the data needed to validate them. Conventional designs bundle all of these into one replicated machine and then replicate the bundle at every layer. An Ethereum node runs a consensus client and an execution client together, with a mempool for ordering and a data-availability obligation for the whole chain state. A rollup (L2) above it repeats the arrangement with its own sequencer and its own execution environment, and settles into the layer below, thus, all the functions are repeated by each blockchain layer.

*Unicity assigns each function to exactly one place and gives each layer a single responsibility*. The layers are correspondingly thin. The consensus layer runs consensus: it has no execution client, no mempool, and no transaction state. The aggregation layer maintains one authenticated dictionary and nothing else: it performs no execution and reaches no agreement of its own. Execution, ordering, validation, and data availability leave the infrastructure entirely and are discharged by the transacting parties, p2p. Table [2](#table-2) lists the assignment.

| **Function** | **Discharged by** | **Cost grows with** |
|:---|:---|:---|
| Agreement | Consensus layer, the BFT Core | Number of active shards |
| Uniqueness | Aggregation layer | One entry per transaction |
| Execution | The transacting parties | Their own activity |
| Ordering | The sender, over its own transactions only | Nothing global |
| Validation | The recipient | The token received |
| Data availability | The holder | Assets owned |
| Shared, ordered state | Enshrined EVM partition | Contract activity, in gas |

<a id="table-2"></a>

**Table 2.** Each function is discharged in exactly one place

Conventional designs need a total order over transactions to resolve competing writes to shared state: when two transactions touch the same balance, the system must decide which came first. Unicity’s assets share no state, so a global order has nothing to resolve. Only the order of a single asset’s own transitions is meaningful, and the asset’s internal hash chain fixes it, together with the rule that each state may be spent once. A sender orders its own transactions.

Several desirable properties follow. There is no mempool, because there is no queue for inclusion. There is no sequencer, and no privileged position from which to reorder or exclude. There is no block-space auction, because there are no blocks to bid for. There is no protocol-level extractable value, because there is no point at which one party chooses the sequence of another party’s transactions. Parallelism is limited by the number of shards rather than by contention, since transactions touching different assets never interact.

Figuratively, Security “flows downward” and data “flows upward” in succinct way. The consensus layer secures everything beneath it while receiving only aggregate roots and proofs. Tokens are self-contained, so validating a token requires no external state. Validation belongs to the recipient, the party with a direct interest in the result, who is also the party that stores the assets it holds. There is no shared infrastructure needed for transaction validation.

### Consensus Layer

The BFT Core is a bounded committee of validators running a Byzantine fault tolerant consensus protocol. In each round it receives certification requests from aggregation shards, checks that each request extends that shard’s previously certified state, verifies the accompanying consistency proof, and issues a *Unicity Certificate* over the updated global state.

Consensus provides deterministic finality in a single round, without probabilistic settlement, confirmation depth, or a reorganization wait. An issued certificate is final and can be verified offline against the trust base without contacting a node.

The core does not execute or order user transactions, or store a transaction ledger. The counterparties execute transactions themselves, and assets require no global order because they share no state. The core’s work per round is proportional to the number of shards that advanced, independently of the number of transactions they processed. Transaction capacity can therefore increase by adding shards.

#### Certificates and the Trust Base

A Unicity Certificate authenticates a shard’s root within the global state and carries the committee’s quorum signature. Verification is self-contained: a recipient checks the certificate against the *trust base*, an authenticated record of the validator set and quorum rule in force for a given configuration period. Because the trust base is versioned and its transitions are themselves certified, a client that has been offline can catch up from a recent checkpoint rather than replaying arbitrary history signed by keys that have since been retired.

Proofs issued by the aggregation layer are delivered together with the certificate that authenticates the state they were drawn from. A recipient therefore receives, in one package, the evidence that a state was recorded and the evidence that the recording belongs to the single valid history.

#### Governance

Governance manages validator assignments, partition configuration, incentives, and protocol upgrades. It produces authenticated change records that consensus adopts. Possession of an operator key or access to a configuration interface is not, by itself, authority to change the validator set.

Governance is a modular component. The consumers of its records depend on the record format and the handoff procedure, not on the process that produced them, so the selection mechanism can change without affecting the rest of the protocol. The network selects validators by Proof of Stake.

Staking contracts execute on the enshrined EVM partition, and their certified output is authoritative. Validators do not independently rerun the selection algorithm; they verify the certified result of the contract that ran it. A stake registry binds a staking account to its owner and consensus keys, bonded self-stake, and status. Each epoch takes a snapshot at a scheduled boundary and elects validators by effective stake, up to a maximum set size, with ties broken canonically. Election fixes a validator’s effective weight for the assignment and reserves the backing collateral. An unbond request queues an exit and cannot release collateral that still backs an active or committed assignment.

The staking design imposes the following requirements.

- The handoff requires an ordered state transition. Until a successor handoff is committed under the old quorum, the incumbent set remains authoritative. A locally submitted trust base cannot activate merely because a round counter reaches its proposed start. A timeout cannot install a successor or unlock stake by local decision. Where safety and progress conflict, safety takes precedence.

- Slashing uses objective evidence. Double-signing evidence over a precisely defined vote domain is accepted from any submitter, and a forced-inclusion path preserves timely submissions even if block producers do not cooperate. Accepted evidence charges the attributable collateral once, pays a bounded bounty, and transfers the remainder to the treasury. Penalties are confined to offenses that evidence can establish. A quorum signature identifies its signers but does not establish that other validators were absent, so absence is not a slashable condition.

- Collateral remains reserved beyond the assignment. A reservation ends only after an authenticated acknowledgment that the stake no longer backs any active or prepared assignment. Withdrawal requires a further hold period exceeding the time allowed for evidence production, inclusion, and processing. Key rotation, delegation changes, and queued withdrawals do not remove liability for an earlier offense.

Weighted consensus, the epoch handoff, objective slashing, retirement protection, forced inclusion, and checkpoint recovery together guarantee the accountability and economic security of the validator set.

### Aggregation Layer

The aggregation layer maintains a global, append-only record of spent asset states. A client submits a state identifier and the data authorizing its spend. The layer returns a proof that the identifier is recorded or a proof that it is not yet recorded.

The identifier is derived from the state itself, so its position in the tree is determined by its value. Two attempts to spend the same state produce the same key, and the second one finds the position already occupied. Double-spending becomes a key collision rather than a condition that has to be detected by comparing transactions.

The structure is a path-compressed radix variant of a sparse Merkle tree. Inclusion proofs are logarithmic in tree capacity and remain valid indefinitely because the tree is append-only. Non-inclusion proofs are valid only at the time of issue because the corresponding state may be spent later.

#### Sharding

Keys partition across shards by prefix. Every key has exactly one shard whose identifier is a prefix of it, so routing depends only on public information, namely the bits of the key. No directory lookup is required, and requests for different shards can be batched, inserted, and proved concurrently.

<a id="figure-3"></a>

**Figure 3.** Aggregation shards beneath one BFT Core. Shards hold disjoint key ranges, prove their own transitions, and never coordinate with one another. The four equal prefixes are illustrative; the scheme is a prefix code and need not be balanced.

A heavily loaded shard is split by replacing its prefix with two child prefixes. The children receive the parent’s entries according to the next bit of each key. Because internal nodes commit to the key regions beneath them, each child root is either an existing subtree of the parent or the canonical empty root. Retained nodes are not rehashed, and the certified history is not replayed. The split activates as a configuration change at an epoch boundary, after which the children update their states and prove transitions independently.

Aggregate insertion capacity is the sum of the per-shard rates. Adding a shard adds storage, batching, and proving capacity without increasing the workload of existing shards. The BFT Core’s load grows with the number of shards that advanced in a round. Total capacity depends on deployment size, so the performance figures below are reported per shard.

#### Proofs

The layer delivers three kinds of evidence.

An inclusion proof establishes that a given tree position contains a given value. It confirms transaction registration and excludes acceptance of another transaction spending the same state. Since the tree is append-only, the proof remains valid for the token’s lifetime.

A non-inclusion proof establishes that a position is empty and the corresponding state is unspent at the time of issue. It provides no guarantee about later states.

A Unicity Certificate is issued by the consensus layer and relayed by the aggregation layer. It certifies that the proof refers to the most recent tree state in the single valid history of updates, excluding alternative histories with different spends. Every inclusion or non-inclusion proof is accompanied by its authenticating certificate. A proof contains a path within the shard’s tree and a short path from the shard root to the global root. Neither part grows with throughput.

#### Consistency Proofs and Their Cost

In each round, a shard must prove that no previously recorded entry was deleted or modified and that every new entry was placed at the position determined by its key. Both requirements are necessary. Omitting the placement requirement permits an attack in which entries are inserted at positions that do not correspond to their keys.

With hashes alone, the witness size grows with the insertion batch, eventually limiting throughput by the consensus layer’s network bandwidth. A zero-knowledge proof system removes this constraint. The shard proves the round’s transition as a ZK statement whose public inputs are the previous and resulting roots, with the batch itself supplied as private witness, so the proof size is effectively independent of how many insertions it covers.

The instantiation is a STARK over a small prime field, built on a custom Algebraic Intermediate Representation and the Plonky3 toolkit [\[plonky3\]](#reference-plonky3). It is transparent, requiring no trusted setup and no structured reference string, and rests on hash assumptions alone, which also makes it plausibly post-quantum. The construction is applied for succinctness and integrity rather than for witness hiding, since the aggregation layer holds no confidential inputs to protect.

The statement is far narrower than a rollup’s, for the reasons given in Section [State of the Art](#state-of-the-art), and the proving cost follows from that narrowness.

| **Insertions per batch** | **Prove** | **Verify** | **Proof size** | **Sustained rate** |
|:---|---:|---:|---:|---:|
| 1024 | 149 ms | 44 ms | 1.69 MB | ≈ 6 900 /s |
| 4096 | 143 ms | 45 ms | 1.76 MB | ≈ 28 000 /s |
| 8192 | 228 ms | 47 ms | 1.82 MB | ≈ 36 000 /s |

<a id="table-3"></a>

**Table 3.** Measured performance of the consistency-proof STARK: a custom AIR arithmetization on the Plonky3 toolkit, on a 10-core Apple M1 Pro using eight performance cores. Reported in the Unicity Bluepaper [\[bluepaper\]](#reference-bluepaper).

Per-round overhead dominates proving cost. A batch of 4096 insertions covers four times as many insertions as a batch of 1024 at effectively the same cost. The implementation has the following performance properties.

- Verification cost is independent of the insertion count and is dominated by hashing. A conventional hash for the proof’s internal commitments reduces native verification time to roughly 12 ms. This configuration is used when the consensus layer verifies the proof.

- The entire proving stack runs on one CPU. It requires no GPU farm or proving market, and no proving service is on a round’s critical path. A shard sustaining tens of thousands of insertions per second operates within the power budget of a laptop charger.

- Proving is off the user’s critical path. A shard speculatively executes the next round while waiting for the current round’s certificate, so prover latency does not increase the round time observed by the user.

There is no trusted setup anywhere in the construction, and its security rests on hash assumptions alone.

### Trustless Aggregation

The consensus layer verifies per-round consistency proofs before certification, so relying on a certificate means assuming a committee quorum performed those checks honestly. Recursive aggregation combines every per-round consistency proof from every shard over the network’s operating history into one fixed-size proof, and verifying it establishes that every certified state transition since genesis was consistent, under cryptographic assumptions alone.

#### The Aggregate Statement

Fix the network’s genesis configuration, which commits to the initial sharding scheme, the empty shard roots, and the genesis trust base. For each round, the statement asserts that every shard either did not advance or proved its transition; that any change to the sharding scheme was a legitimate split whose children were seeded from the parent’s certified subtrees; that the global root is the one determined by the scheme and the current shard roots; and that the round was appended to an accumulating commitment over the sequence of certified rounds.

The aggregate ZK statement asserts that this held for every round from genesis to the present. Its public inputs are the network identifier, the genesis digest, the round number, the current scheme commitment, the current global root, and the accumulator. Everything else, including the intermediate roots, the per-round shard proofs, and the split witnesses, is private witness. Statement and proof are therefore constant in size regardless of how many rounds have elapsed or how many shards exist.

<a id="figure-4"></a>

**Figure 4.** The two validation paths. Everyday operation uses certificates directly, giving finality in seconds. The audit path folds the public round archive into one proof whose verification depends on no assumption about the validator set.

The ZK statement excludes validator signatures because consistency is a property of the data, independent of the certifying party. Outside the proof, the verifier checks that the relevant roots match validated certificates. Including signature verification in the proof would add cost without preventing a quorum from signing two divergent histories.

#### Recursive Proof Production

The construction is incrementally verifiable computation [\[valiant2008\]](#reference-valiant2008): a step relation applied from a known initial state, carrying a succinct proof forward. Each step verifies the previous aggregate proof inside the circuit, together with the shard proofs of the rounds in its span, and commits the updated public inputs. Recursion is instantiated on a zkVM [\[sp1\]](#reference-sp1), whose proof composition makes in-circuit verification of another proof a primitive operation at a cost independent of the computation already folded. In practice a step folds a contiguous span of rounds rather than one, and the resulting chain is checkpointed at a protocol-defined cadence, with only the latest checkpoint needing to be retained or distributed.

Proof production is a computation over public data. It requires no private inputs, authorization, or privileges, and anyone can verify the result. Any party with a mirror of the round archive can extend the latest checkpoint and publish the result. Acceptance requires a valid proof whose public inputs extend the recorded checkpoint. Validators already retain the artifacts needed for proving but have no exclusive proving capability. If no prover runs, ordinary certificate-based operation is unaffected; only audit latency increases.

Aggregation is more expensive than producing the shard proofs it consumes, so it remains off the critical path. It runs behind the certified tip at checkpoint cadence and does not delay rounds.

#### Data Availability

The serving and audit planes have separate availability requirements and failure modes.

The serving plane contains each shard’s tree data for answering client requests for inclusion and non-inclusion proofs. It is replicated within the shard’s validator cluster. Loss of this data affects shard liveness without compromising system safety: certified roots and append-only consistency persist independently of individual replicas.

The audit plane consists of the per-round artifacts consumed by the aggregation prover. These are public and published to a content-addressed archive that anyone may mirror. Archive growth is proportional to the number of shard transitions, at roughly a megabyte per round, independently of transaction volume. After a span of rounds has been aggregated into an accepted checkpoint and sufficient time has passed for independent re-verification, its artifacts may be pruned. The aggregate proof then provides the corresponding evidence.

### Trust Models

Unicity supports two modes of operation that differ in what the user is willing to assume and how long they are willing to wait. The aggregation layer itself is trustless in both, since its outputs carry proofs of correct operation and the only attacks available to a dishonest operator are denial of service against its own users.

#### Maximalist

A maximalist user assumes nothing about the validator set. Their entire root of trust is obtained once, from the software distribution: the network’s identifying parameters and the digest of the aggregation program’s verifying key.

To audit, they obtain the latest checkpoint from any source, trusted or not, and verify it. This takes milliseconds to seconds on ordinary hardware. For each certificate in the history of a token they have received, they check that the round it references is a member of the sequence committed by the checkpoint, which is a short path. That confirms both that the key was routed under the authenticated sharding scheme and that the root anchoring its inclusion proof lies on the proven, non-forking history. Certificates younger than the latest checkpoint are validated against the trust base in the ordinary way and re-audited when the next checkpoint arrives.

If such a user ever encounters two verifying checkpoints, or a verifying checkpoint and a quorum-signed certificate, that assign different global roots to the same round, that pair is publishable evidence of equivocation, attributable to specific signing keys.

#### Practical

A practical user assumes economic security of the PoS Consensus Layer and obtains settlement in one round. The transaction is final and an inclusion proof is available within a second or two. Any 3rd party can immediately verify the proof offline.

#### Remaining Trust Assumptions

Under collision resistance of the hash function and soundness of the proof systems, the proven history has two properties independent of assumptions about the validator set. Every round satisfies append-only consistency: no recorded state was deleted, modified, or recorded again, so the history cannot represent a double-spend. The history is also linear, with each round extending its predecessor.

Consensus Layer guarantees the liveness and uniqueness of the certification tip. Liveness requires continued round certification and artifact availability. Tip uniqueness requires that a quorum not sign two divergent, internally consistent continuations. No proof system can exclude this signing behavior, although conflicting artifacts provide detectable and attributable evidence. Cryptography establishes the correctness of the recorded history; immediate progress and a single live tip retain the usual quorum assumption.

### Access and Fees

An aggregation gateway sells subscriptions denominated in stable currency. Subscribers submit state transitions without individual transaction charges. Gateway revenue is shared among aggregator operators to fund horizontal capacity.

The marginal cost of an additional transaction is close to zero. The architecture has no blocks or shared asset state, so it requires neither a block-space auction nor coordination over shared state. An additional insertion adds one entry to a batch already being proved. Other designs use per-transaction auctions to allocate capacity under congestion; Unicity increases capacity by adding shards.

Automated workloads require predictable settlement costs. An agent transacting continuously cannot budget against fees that vary with unrelated demand, and any per-transaction charge increases the cost of high-frequency workloads. A subscription makes cost predictable and independent of volume.

The enshrined EVM partition charges gas in the native currency because its contract execution consumes a shared resource subject to contention.

### Trade-offs

The absence of global state imposes the following trade-offs.

Global atomicity is unavailable. Operations such as flash loans that require a single observable global state at a given instant have no equivalent. Settlement is local to the parties in an interaction.

Ordering exposure is limited to applications that introduce shared state. Bilateral transfers between willing parties cannot be front-run because there is no mempool to observe or block producer to bribe. For a contended object, such as an automated market maker’s shared reserves, the party that successfully advances the object orders the applied trades. Slippage bounds and a guaranteed refund path limit losses per trade. The enshrined EVM uses conventional EVM transaction ordering.

Composability requires explicit coordination. On a shared ledger, any contract can read and write any other contract’s state. In Unicity, parties must coordinate and verify the data they receive. This reduces convenience while avoiding contention.

Traceability is optional. Without a public ownership ledger, token history is visible only to parties that receive it. Regulated applications specify traceability requirements through token-type issuance and transfer rules enforced by every recipient. They do not depend on retrospective inspection of a public chain.

| **Property** | **Shared ledger** | **Unicity** |
|:---|:---|:---|
| Throughput | Bounded by block size and validator capacity | Horizontal: capacity is the sum over independent shards |
| Finality | Probabilistic, or multi-round | Deterministic, single round, one to two seconds |
| Fees | Congestion pricing through a gas market | Subscription for settlement; gas only within the EVM partition |
| Verification | Validators, globally and publicly, on-chain | Recipients, locally and privately, off-chain |
| Privacy | All transactions visible; privacy needs additional cryptography | Visible only to the parties; the network sees one identifier |
| Atomicity | Global atomic operations are possible | Local settlement between parties; no global atomicity |
| Composability | Universal and implicit | Explicit: parties coordinate and verify |
| Client cost | Full verification requires terabytes of state | A token and its proofs; a browser tab suffices |

<a id="table-4"></a>

**Table 4.** Shared-ledger blockchains compared with Unicity

## The Execution Layer

Part [The Unicity Protocol](#the-unicity-protocol) described infrastructure that proves that a given asset state is spent exactly once. This guarantee supports most blockchain applications, including issued currencies, non-fungible assets, programmable ownership, automated market making, and bridges to external chains. These applications do not require a globally shared state machine.

### Tokens

A token is a self-contained ledger containing its genesis, complete transfer sequence, and certificates proving that each transfer was recorded exactly once. A recipient establishes validity by checking these records against the trust base, without consulting external state. A wallet can therefore run in a browser tab, and verification can be performed offline.

<a id="figure-5"></a>

**Figure 5.** A self-contained token ledger. Each step includes its recording certificate. The recipient re-verifies the complete chain without consulting external state.

#### States and Identifiers

A token state is a spending condition together with a hash linking it to the token’s history. The *state identifier* is derived from that pair, and it is the key the aggregation layer records when the state is spent. Each transfer introduces fresh randomness into the next state hash, so the next state identifier is unpredictable to anyone who has not seen the transaction. The aggregation layer therefore cannot connect one spend of a token to the next, even though it records both.

The network observes a sequence of apparently unrelated identifiers. It receives no amounts, asset types, owner details, or links between spends of the same token.

#### Minting and Issuance Authority

The minting key pair is a public constant of the protocol. Anyone can construct a syntactically valid mint transaction. A certified mint proves only that the token identifier was fresh; it confers no issuance authority.

Issuance authority is established by two genesis fields that every subsequent recipient rechecks.

The token type classifies the token and specifies its permanent rules. A type definition fixes payload decoding, admissible minting justifications, and issuance policy. A published definition is immutable. Every verifier must apply byte-identical rules indefinitely to prevent different recipients from reaching different validity decisions for the same token.

The mint reason justifies the mint under the type’s rules. It can be an issuer’s authorization signature, a value-conservation proof for change from a split, a proof of a matching asset locked on an external chain, or a zero-knowledge proof of any statement accepted by the type.

Recipients enforce issuance rules during verification. Validators may include a counterfeit mint, but recipients reject it because it fails the required checks. This fail-shut behavior is mandatory on the public network. A verifier must reject a token if its type is unknown, its reason format is unregistered, or its reason is inadmissible for its type. Such tokens cannot be accepted as unvalidated.

#### Issuance Mechanisms

**Native issuance.** An issuer defines a type pinning its own key and authorizes each mint with a signature. This is the ordinary case for a currency or a collection.

**Derived issuance.** A token can represent change from a split. A split burns a source token and mints outputs whose combined value provably equals the source value. A merge performs the reverse operation. In both cases the reason is a conservation proof governed by a network-wide rule, independent of the issuer.

**Bridged issuance.** The reason is a proof that a matching amount is locked in a vault on another chain, checked by every recipient against that chain’s own consensus. Section [Bridging](#bridging) covers this in full.

**Proof-carrying issuance.** The reason is a succinct proof of an arbitrary statement defined by the type. Any statement that a verifier can check in constant time can authorize a mint.

#### Value, Splitting, and Conservation

A fungible token carries a collection of assets, each an identifier and a non-negative amount. Splitting divides it while preserving every enclosed asset independently.

The construction is a sum tree. The owner allocates the source value across the intended outputs, builds one tree per asset identifier whose leaves are the outputs and whose root commits to the total, and then burns the source token in a transfer whose data is exactly that commitment. Each output is then minted carrying the burned source token and an inclusion proof against the committed allocation.

A verifier of any output re-derives its commitment from the mint fields and verifies inclusion in the allocation tree. It also requires the tree’s committed total to equal the source token’s amount. The recipient checks value conservation independently of the wallet that performed the split. A recipient learns the source amount, verifies the source token completely, and accepts only if no value could have been created.

Across the platform, negligence can destroy value but cannot create it. Burning a source token and then losing the data needed to mint an output destroys that output’s value. No party can inflate the supply.

#### Token Standards

Type definitions are published in a registry, and a set of standard type templates provides interoperability.

| **Standard** | **Shape** | **Notes** |
|:---|:---|:---|
| UTS-0 | Blank container | Unrestricted minting, application-defined payload. Proves only that someone minted it. Wallets must not present these as carrying value. |
| UTS-1 | Issued fungible asset | Analogous to ERC-20. Issuer-gated primary issuance, divisible by split, optionally consolidatable by merge. |
| UTS-2 | Non-fungible token | Analogous to ERC-721. The payload commits to immutable content by hash. Curated collections gate minting by issuer; open collections do not. |
| UTS-3 | Capped-issuance series | A supply cap with trustless enforcement. Every valid issuance consumes one of a bounded set of genesis states, so no party needs to observe all issuance to know the cap held. |
| UTS-4 | Pooled assets | Value aggregated under type-defined rules. See Section [Autonomous Pools](#autonomous-pools). |

<a id="table-5"></a>

**Table 5.** Standard token type templates

UTS-3 provides a locally verifiable supply cap. On a shared ledger, cap verification depends on the correctness of the enforcing contract and its execution by the chain. In UTS-3, the type definition specifies the cap. Each issuance must consume one member of a bounded set of genesis states, each admitted at most once by the aggregation layer. A recipient verifies compliance with the cap for the received token without observing other issuance. The cap applies per network; deploying the same definition on a second network does not create a combined cap across the two.

### Transaction Flow and Latency

A transfer involves three parties and one round trip to the network. The recipient supplies the spending condition under which it wishes to receive the token. The sender builds the transaction, satisfies the current condition, and asks the aggregation layer to record the state being spent. The layer returns a proof. The sender passes the token, now extended by one transfer and its proof, to the recipient, who verifies it.

Settlement is final when the proof is issued, in one to two seconds. For workloads requiring lower latency, the protocol supports a second ordering of the same steps.

<a id="figure-6"></a>

**Figure 6.** Two orderings of the same transfer. In the low-latency path the recipient submits the request itself and acts on the immediate confirmation that the state had not been spent, waiting for the inclusion proof only before treating the received token as spendable inventory.

In the low-latency path, the sender delivers the token and transaction directly to the recipient, who submits the request. The layer immediately confirms that the state has not been spent and is scheduled for recording. The recipient can then release goods: only the sender could have spent the state previously, and the recipient now controls the request. The inclusion proof follows in the next round and is required before the token is treated as spendable inventory. With sufficient inventory to cover the round time, a participant can transact continuously without waiting for each round.

Neither path involves a mempool, a block, a fee auction, or a confirmation depth. A party that is offline can verify a token it received an hour ago or a year ago with the same procedure and the same result.

### Programmable Ownership

Ownership in Unicity can be specified by a *predicate*, an arbitrary rule determining when a token may be transferred. Predicates generalize public-key ownership and are evaluated off-chain by the transaction participants.

The standard set covers the usual requirements: a signature under a given key, payment to a key hash, payment to a script hash, multi-signature requiring all of a set, threshold signature requiring some of a set, a timelock that forbids transfer before a reference time, a hashed timelock combining a secret with a deadline, a burn predicate that can never be unlocked, and an open predicate that anyone may satisfy. Time-dependent predicates read their reference time from the certified round rather than from any local clock, so two verifiers always agree about whether a deadline had passed.

A reduction to unforgeability of the predicate family proves that generalizing ownership from public keys to predicates preserves three execution-layer properties. A state cannot be spent twice, only the legitimate owner can prevent a token from being spent, and the network cannot link transactions of the same token.

#### Atomic Swaps

Two parties can exchange tokens without trusting each other or any intermediary, using interlocking predicates that guarantee either both transfers complete or neither does. Correctness is enforced by the predicates themselves. There is no custodian, no escrow contract holding both sides, and no global state in which the swap is arranged.

For applications requiring agreement among several parties, the parties coordinate directly. Conditions attached to their tokens enforce the agreed outcome.

### Verifiable Execution

Execution is *verifiable* when acceptance is a deterministic function of its output and a rule set fixed in advance and identical for every party. A recipient checks the result without relying on the producer.

Verification requires immutable rules to prevent disagreement between verifiers. Checks must be inexpensive enough for recipients to perform, and failure behavior must require rejection of unverifiable tokens rather than provisional acceptance. Verification resources must also be bounded so that malicious inputs exhaust a defined budget and are rejected without exhausting the verifier.

Unicity provides two mechanisms for verifiable execution, differing in cost. Where an application instead requires multiple parties to write to one object in a defined order, such as an order book with a single matching queue, the enshrined EVM partition of Section [The Enshrined EVM Partition](#the-enshrined-evm-partition) provides a conventional execution environment certified by the same consensus layer.

#### Re-Verification Against a Frozen Rule

By default, every recipient reruns the token type’s rules to check the producer’s computation. This enforces issuance policies, value conservation, and type-defined state machines without consensus.

Verification work grows with the token’s provenance. A worklist initially contains the received token. If verification reveals a genesis dependency on an earlier token, that token is added to the worklist; verification continues until the list is empty. A single cumulative budget limits bytes, items, nesting depth, and proof steps across the entire run. A deliberately deep or wide provenance graph that exhausts the budget is rejected as invalid. Identically configured verifiers accept exactly the same tokens.

#### Zero-Knowledge Proofs

A zero-knowledge proof replaces re-verification where re-verification is too expensive. The producer generates a succinct argument that the computation satisfies a fixed relation, and the verifier checks it at a cost independent of the work it attests to, against a verifying key pinned in advance. Unicity uses this for value conservation across large split allocations, for token history compression, and for bridge redemption, where a contract on another chain must settle a claim it could never afford to replay.

#### Execution That Cannot Be Re-Checked

Not all useful computation is deterministic or can be recomputed by a recipient. Model inference, for example, cannot be cheaply recomputed and often cannot be recomputed at all. Assurance mechanisms for such computation introduce trust assumptions beyond those of the cryptographic core.

| **Mechanism** | **How it works** | **What must be trusted** |
|:---|:---|:---|
| Trusted execution | Hardware attests that specific code ran in an enclave | The hardware manufacturer |
| Fraud proofs | Assume correct, allow a challenge within a window | At least one honest watcher, plus the delay |
| Attestation committee | A set of parties independently execute and attest | An honest majority of that set |

<a id="table-6"></a>

**Table 6.** Assurance mechanisms for computation that recipients cannot rerun

Unicity supports the use of these assurance mechanisms. An agent performing inference can hold tokens, receive payments, and settle on the platform. Its payments retain the full cryptographic guarantees regardless of how the inference was produced. These guarantees apply only to settlement; the model’s output is not cryptographically verified.

### Autonomous Pools

An autonomous pool implements an automated market maker without an operator.

A pool is a single token whose state contains two asset reserves, the total shares outstanding, and an accumulator recording every processed deposit and withdrawal. Its owner predicate is the open predicate, allowing anyone to spend the current state. The type’s rules permit only transitions satisfying the pool’s equations and require the successor to retain the open predicate. No key grants administrative privileges, so no party can take private control of the pool.

<a id="figure-7"></a>

**Figure 7.** An autonomous pool. Value enters by burning a token bound to the pool, and leaves as a commitment the claimant mints against. No party holds custody at any point.

A depositor burns a token committing to the pool and the intended share recipient. A swapper burns an input asset committing to a minimum acceptable output and a refund recipient. A withdrawer burns shares. Each burn identifies the pool without specifying a particular pool state. A party advancing the pool consumes a burn, applies the corresponding equation, inserts the burn into the accumulator to prevent repeated consumption, and commits to the output the claimant will mint.

The pool rules enforce the following properties.

**Solvency.** Every unit of value in the reserves entered through a certified burn counted exactly once, and every exit decrements the reserves by construction. The pool cannot commit to releasing more than it holds.

**Conservation across types.** The total supply of the underlying asset, including ordinary tokens and pool reserves, is invariant. Every verifier of a token minted by a withdrawal re-verifies the pool’s history through the same worklist used for other provenance.

**No dilution.** Value per share is non-decreasing under deposits and withdrawals, and the constant-product rule with a fee means the reserve product never decreases across a swap. No sequence of trades, at any prices, pushes the value backing a share below the curve.

**No capture.** Every transition must retain the open predicate and satisfy the state equations. No code path allows any party, including the pool’s creator, to extract value except by burning shares.

**Race safety.** When two parties attempt to advance the same pool state, exactly one succeeds. The other party’s burn remains available for a later transition because it commits to the pool rather than a particular state.

**No stranding.** A refund transition can consume a burn whose bound is unsatisfiable, such as a swap whose minimum output can no longer be met. It returns the burn’s exact contents to the committed refund recipient. A hostile party that advances the pool can decline a trade but cannot confiscate its value.

A pool has two limitations. Its single spendable state serializes operations and creates contention. The party that successfully advances the pool also chooses the order of applied pending operations, permitting reordering as in other automated market makers. The minimum-output bound limits losses on each trade, and the refund path limits the outcome to cancellation when the bound cannot be satisfied. This exposure arises from the application’s shared pool object.

Other applications can use the same mechanism. Lending can lock collateral under conditions that release it on liquidation terms. Auctions can hold bids under conditions tied to winner selection, and games can hold stakes under conditions tied to outcomes. Ordinary software coordinates these operations, while rules rerun by every recipient enforce them.

### Privacy

Unicity limits the data submitted to the network to a state identifier and the data satisfying a spending condition. The amount, asset, sender, recipient, and token are never submitted. This privacy property therefore does not depend on encrypting or hiding submitted data, and it costs nothing to obtain.

Two consecutive spends of the same token are unlinkable to the network, because the state mask makes the next identifier unpredictable. Two residual exposures remain at the execution layer. A party holding a token can read its history. A party that transacts repeatedly under one key can be recognized by counterparties who see that key.

#### One-Time Addresses

The second exposure is removed by using a fresh spending condition for every payment. Doing so naively would require the recipient to generate, distribute, and store a new keypair per payment, and would make every transfer interactive. Unicity derives one-time addresses instead, from a single persistent secret, without interaction.

The recipient publishes one durable address. A sender generates a fresh ephemeral key and combines it with that address through Diffie-Hellman to obtain a secret that only the two of them can compute. The sender uses that secret to offset the recipient’s published key into a one-time key, locks the payment to it, and includes the ephemeral public value in the transaction. The recipient recomputes the same offset from its own secret and the ephemeral value, and so obtains the private key for the one-time address. No message is exchanged in advance, and the recipient stores nothing beyond its persistent secret.

The derived offset is bound both to the ephemeral value and to the token’s current state hash. This matters because the sender chooses the ephemeral key and may be adversarial. A sender that picks a predictable ephemeral value, or that deliberately leaks it, still cannot make the derived address predictable to a third party. A sender that reuses the same ephemeral value across payments still produces unrelated addresses, because the state hash differs for every transition. The recipient verifies that the sender performed the derivation correctly before treating the payment as spendable.

One-time addresses are ordinary public keys and are uniformly distributed. An observer cannot distinguish a one-time address from any other, cannot link one to the published address it was derived from, and cannot link two of them to each other. A merchant can therefore publish a single address indefinitely while every payment it receives lands somewhere unrelated.

The shared secret established by this derivation also keys encryption of the transfer payload, so the token and its accompanying data travel encrypted to the recipient over whatever channel the parties choose. The choice is per transaction and requires no support from the aggregation layer, which is not a participant in it.

#### What Each Party Learns

Privacy claims are only useful if their scope is exact. Table [7](#table-7) states what each party observes.

| **Party** | **Observes** |
|:---|:---|
| Aggregation layer | One state identifier per spend, unlinkable to any other, and the data satisfying the spending condition. Not the asset, the amount, the counterparties, or the token. |
| Consensus layer | Shard roots and consistency proofs. Nothing attributable to a transaction. |
| Recipient of a token | The token’s complete history: its genesis and every prior transfer, including amounts and the spending conditions used. Not the identities behind those conditions, and not the holders’ other assets. |
| Earlier holder | What it saw while holding the token. Nothing about subsequent transfers. |
| Verifier of a pool-derived token | The pool’s state and every transition applied to it, because those transitions are what the verifier must recheck. |
| Any other party | Nothing. |

<a id="table-7"></a>

**Table 7.** Disclosure by party

The third row states the limitation that distinguishes this model from a shielded-pool design. A recipient re-executes the token’s history in order to accept it, so that history is disclosed to the recipient by construction. One-time addresses remove the linkage between that history and any persistent identity: a recipient sees a chain of spending conditions without learning whose they were. Where an application needs the history itself to be withheld, provenance compression replaces ancestor tokens with a certificate, which reduces what is transmitted. That is data minimization and not a hiding guarantee, and the following section states its limits.

The fifth row is a property of applications that deliberately introduce shared state. Pool activity is visible to everyone who verifies a token the pool produced, because verification consists of rechecking the transitions. An application that requires confidential trading does not use a shared pool.

Traceability requirements can be expressed in the token type. A regulated instrument can define transfer rules enforced by every recipient, such as an attestation from an accredited party at each step. Recipients check compliance before acceptance, without requiring retrospective analysis of a public ledger. The formal treatment of the privacy properties, including the unlinkability proofs, is given in the execution-layer paper [\[exemodel\]](#reference-exemodel).

### History Compression

A token accumulates one certified transaction per transfer, so an unmodified token grows with use. Compression replaces a prefix of that history with a zero-knowledge proof that the prefix was a valid, certified chain of transitions.

Compression changes the token’s representation without executing a transaction, spending state, or creating state. The token identifier, genesis, and current state remain unchanged. The aggregation layer neither participates in nor observes compression. The compressed and original representations identify the same token in the same state, and spending either consumes the same state identifier. Compression requires no token-type opt-in and cannot duplicate a token.

The construction uses the append-only property established in Part [The Unicity Protocol](#the-unicity-protocol). One recent certificate anchors inclusion of arbitrarily old entries because tree entries are never removed. This replaces a certificate check per transfer with one certificate and a hash path per transfer. Transfer-chain validity and certification are proved as two separate ZK relations, each with its own verifying key pinned by the network. Separating them allows a holder to fold an accumulated history back to constant size rather than only appending to it.

Compression also applies to the ancestor graph. A token created by a split depends on its source, which may itself have been created by a split. Provenance compression replaces this graph with a certificate about the source alone, allowing one certificate to serve all outputs of a split.

Compression is optional and runs in the background, off the payment preparation critical path. It is lossy and irreversible: a holder that discards the original records cannot reconstruct them. This can prevent use by a future counterparty whose verifier lacks the required verification keys. Compression reduces size only above a break-even point; compressing a short history produces a larger token. Wallets should retain raw history separately and use the compressed form for transport.

### The Enshrined EVM Partition

One network partition runs an account-based execution environment compatible with the Ethereum Virtual Machine. The consensus layer certifies its state through the same interface used by aggregation partitions. It hosts governance, staking contracts, and the native currency.

The partition is enshrined because its validator set and voting weights derive from the consensus layer’s configuration, and execution requires authenticated input from that layer. It is an internal channel within the same system, with no bridge operator. Aggregation partitions operate independently, so EVM delays do not delay certification of unrelated shards.

<a id="figure-8"></a>

**Figure 8.** One EVM block. A privileged system operation imports the certified consensus state before any user transaction runs, and the resulting state root is certified in turn.

#### The Seal Feed

Before any user transaction executes, the environment performs exactly one protocol operation that imports the consensus layer’s certified state: the round, the epoch, the reference time, the global tree root, and the committed configuration transitions needed to interpret them. Its origin, destination, data, and position are fixed by the protocol, and no private key confers the right to originate it. If the input is missing, forged, stale, or inconsistent, the block is invalid.

A contract obtains protocol authority only from state written by this operation. Execution never reads a node-local trust base, clock, file, or network response. Permissionless certificate verification therefore cannot advance the privileged clock or activate a validator set.

#### Partition Functions

The partition executes staking contracts whose certified output is adopted by the consensus layer. Validators verify the certified contract result without independently rerunning the election algorithm.

Contracts can call three consensus primitives at fixed addresses with deterministic cost: verification of a complete Unicity Certificate against authenticated trust-base state, verification of a canonical consensus vote including voting metadata, and verification of an inclusion proof against a supplied authenticated root. These functions allow contracts to verify aggregation-layer state directly. The slashing contract can accept evidence from anyone, and the bridge vault can verify redemptions natively.

A bridge vault deployed in this partition authenticates locks through a certificate and a storage proof, without waiting for another chain’s probabilistic finality. The two execution models share one root of trust, reducing the work required for transfers between them.

EVM-compatible contracts, wallets, and development tools can be used for application components requiring shared state.

#### Native Currency

UCT is the native currency used for gas, bonded stake, and rewards. Its supply is allocated at genesis, and protocol execution creates no additional currency. Supply therefore equals the genesis allocation less burns. There is no mining, issuance schedule, or earlier supply to migrate.

Staking rewards are transfers from an allocated pool rather than new issuance. Slashing transfers collateral to the treasury and neither creates nor destroys currency. Where UCT is represented in another form, as a wrapped contract token for composability or as an execution-layer token claim backed by currency held in a vault, neither representation increases supply, and the accounting keeps the backing from being counted twice.

Custody, withdrawal accounting, allocation, and vault contracts are immutable. Stake custody and its slashing and exit rules are separate from election policy. Election policy changes therefore cannot authorize arbitrary withdrawals or slashing. Parameter governance confers no treasury spending authority.

### Bridging

Bridges are a common source of asset losses, almost always through compromise or action by an operator, committee, or multisig. Unicity’s bridge uses none of these in either direction.

<a id="figure-9"></a>

**Figure 9.** Bridging in both directions. Entry is authorized by a proof that recipients check; exit is authorized by a proof the vault checks for constant cost.

#### Bringing an Asset In

To bridge an asset into Unicity, a party calls the external-chain vault. The vault places the asset in pooled custody, assigns a lock number, and emits an event committing to the representing Unicity token’s identifier, the recipient’s spending condition, and the amount. The Unicity token is then minted with a reason referencing that lock.

Permissionless minting alone establishes no backing. Every recipient runs the type’s reason verifier. It confirms that a final lock with the specified number exists for the configured vault, asset, and chain, and that the committed identifier, recipient condition, and amount exactly match the genesis. These checks enforce the following properties:

- A token without a matching final lock fails verification and is rejected.

- One lock funds exactly one token. The lock commits to the token identifier, which determines the single state at which its genesis is recorded.

- The lock commits to the recipient’s spending condition. Anyone may construct the genesis, but only the intended recipient can spend the resulting token.

- The declared value must equal the locked amount, preventing inflation.

- The chain, vault, and asset must match the pinned configuration, excluding unauthorized contracts.

- The lock must be final on the external chain, excluding reversed deposits.

Accepting an external deposit requires waiting for finality, since a chain reorganization could undo the lock after the token begins circulating. Each verifier enforces this wait individually; it is not a global condition attached to the token. A party minting to a condition it already controls need not wait because it knows whether its own deposit exists. The wait applies to the first party that did not witness the lock.

#### Taking an Asset Out

A Unicity burn is final upon certification and can be verified offline against the trust base, without further waiting or a node query. Replaying token history is too expensive for the vault contract. A succinct zero-knowledge validity proof, a SNARK verified on the external chain, replaces this history-dependent check with a single constant-cost verification.

Replay is prevented by an accumulator whose root is the only bridge state the external chain stores. The nullifier of a burn derives from its certified state, which the aggregation layer records at most once, so it is globally unique by the same mechanism that prevents double-spending. A release proves the nullifier is absent from the accumulator and inserts it, and the vault advances its stored root. The on-chain state required for replay prevention is therefore one value, regardless of how many redemptions have occurred, and anyone can rebuild the accumulator from the external chain’s own transaction history.

One proof can cover a batch of burns. It establishes that a single recent certificate anchors every involved transition. Each token must pass full verification and end in a burn committing to the stated recipient and amount. Each amount must trace through split conservation to a genesis backed by a lock recorded by the vault. The proof also establishes that each nullifier was absent and has now been inserted.

The vault verifies the proof, checks its configuration and the allow-listed trust base, and requires the accumulator to match its stored root. It confirms each referenced lock against its records, advances the root, and pays. No external query is required because backing was committed locally when the asset was locked.

#### Redemption Paths

A redemption is admitted by a relation: the statement that a burn is authentic, backed, unspent, and destined for the stated recipient. The vault admits exactly one such relation, fixed at deployment. Two independent mechanisms discharge it.

The direct path re-runs token verification in the vault contract. It costs gas proportional to the token’s history and is therefore bounded in the size of history it can accept, but it depends on nothing beyond the contract’s own code and the pinned trust base.

The succinct path verifies one zero-knowledge proof at constant cost, covering a batch of burns and histories of any length. It is the efficient path and the one ordinary redemptions use.

Both paths implement the same admitted relation and differ only in resource limits. Immutability of the verification key is therefore safe rather than hazardous. A bridged token type admits only operations that the direct verifier can discharge within the contract’s limits, so every token the type can produce is redeemable without the succinct path. The succinct proof removes a cost, not a dependency. A token type is never permitted to admit a history shape on the expectation that a future prover will be able to handle it, because that would make redemption contingent on software that does not yet exist.

This closes the failure mode that an immutable verifier would otherwise introduce. If the proving relation were found to be defective, redemptions would continue on the direct path while a new vault is deployed, and value would migrate by ordinary redemption and re-deposit. It would not be stranded behind a contract that can no longer authorize anything. Immutability is what prevents a party from substituting a relation that releases funds it should not; the second path is what prevents that immutability from becoming a single point of failure.

#### Internal Bridging

When the settlement chain is the enshrined EVM partition of the same network, the bridge connects two execution models that already share a root of trust. This is the path the native currency takes between the EVM, where it is allocated and where it pays gas, and the execution layer, where it circulates as a token.

Sharing the root of trust removes the costs that make external bridging slow. A lock on an external chain must be waited out, because that chain’s consensus is probabilistic and a reorganization could undo it. A lock on the enshrined partition is authenticated by a Unicity Certificate together with an account and storage proof, and a certificate is final in the round that issues it. There is no confirmation wait, because there is no reorganization to wait out.

The vault obtains its trust-base context from the mandatory system feed described in Section [The Enshrined EVM Partition](#the-enshrined-evm-partition) rather than from an allow-listed foreign trust base that someone must maintain. Neither side needs a light client for the other, because neither side is foreign. A recipient authenticates the root history from its own checkpoint, which it already does for every other token it holds.

The accounting is kept separate and is not permitted to overlap. Native custody, outstanding backing, and unpaid withdrawal credits are tracked as distinct quantities. Neither the wrapped contract representation nor the execution-layer token claim adds native supply, and the backing behind them is not counted twice.

#### Bridge Security Properties

Solvency follows from the bring-in checks of Section [Bringing an Asset In](#bringing-an-asset-in) together with split verification: every circulating token is backed by an equal lock, and children never exceed their parent, so the sum of valid burns cannot exceed the sum of locks.

Double release is excluded because the nullifier is unique, a release both proves its absence and inserts it, and the vault gates on its stored root. A replayed proof fails because the root has moved, and a freshly built one cannot prove absence of something already inserted.

Authenticity is enforced inside the circuit, which embeds full token verification against the pinned trust base, so a forged or non-final burn is unrepresentable under the soundness of the proof system.

The proof producer is not trusted. It cannot alter the recipient or amount fixed in the certified burn, or fabricate a release. It can delay proof production, but any party holding the burned token can produce the proof independently.

The verification key is immutable after vault deployment, preventing any party, including the deployer, from substituting a different proving relation. Correcting or extending that relation therefore requires a new vault, and value held under the old configuration is returned under the old relation, by either of the two paths of Section [Redemption Paths](#redemption-paths).

## The Agentic Economy

Sections [The Unicity Protocol](#the-unicity-protocol) and [The Execution Layer](#the-execution-layer) described the settlement platform. This section considers autonomous agents that transact continuously at volumes and price points where per-transaction settlement costs are decisive. These agents require settlement without recourse to bank-mediated intervention.

### Agents as Economic Actors

In this paper, an *agent* is an untrusted, potentially autonomous program that holds tokens. Counterparties accept its outputs after re-verification, without relying on the program or its operator.

This definition is narrower than general usage and does not imply AI / machine learning. The platform’s guarantees apply equally to agents using deterministic algorithms and LLMs. Both hold tokens, satisfy spending conditions, and produce results checked by counterparties. Cryptographic guarantees apply to settlement and do not establish the validity of the reasoning that led to it.

A verifiable agent payment proves that value was transferred without double-spending. It does not establish whether the payment decision was correct. Section [Verifiable Execution](#verifiable-execution) in Section [The Execution Layer](#the-execution-layer) identifies which agent actions support verifiable execution and which require other assurances.

### Identity, Storage, and Mobility

An agent’s cryptographic identity and verification logic are independent of its host machine. The following properties allow it to retain its identity and state across hosts.

**Addressing without location.** Agents address one another by self-authenticating identifiers rather than by network address. An agent can move from a server in one jurisdiction to a laptop in another without interrupting its ability to be reached, to be paid, or to transact.

**Portable storage.** An agent’s assets and history are stored in portable, self-verifying tokens that any party can interpret. These tokens provide durable storage independent of the host filesystem and must be transferred when the agent migrates.

**Execution without trust in the host.** A host supplies processor cycles and bandwidth, while recipients establish correctness by rechecking results. Signing keys are held in a hardware security module or secure enclave to prevent a hostile host from impersonating the agent.

An agent shut down on one host can resume on another from its last verifiable state, stored in its tokens. It does not depend on a registry entry or fixed network address that could be removed or blocked.

### Agent-to-Agent Payments

Machine payments differ from human payments in frequency, size, and how they are budgeted. An agent metering API calls, buying seconds of compute, or settling a data feed transacts at rates no human reaches, often for a fraction of a cent, against a spending limit its operator fixed in advance. Per-transaction charges fail on all three counts: cost grows without bound as volume rises, fees approaching the transferred value make small payments uneconomic, and a fee that moves with unrelated congestion cannot be budgeted.

The subscription model of Part [The Unicity Protocol](#the-unicity-protocol) answers these directly, since cost is independent of volume and of congestion. Two further properties matter specifically for agents. Transfers are private to the parties, so trading patterns, counterparties, and balances are not published to competitors by default. Verification is inexpensive enough for an agent to validate a received payment completely within its own process, without an external service in the path.

### Payments Inside Web Requests

Most agent interactions are ordinary web requests for paid services, which makes the HTTP request the natural place to settle. The x402 protocol [\[x402\]](#reference-x402) revives the unused HTTP 402 status code for this purpose and is the established approach.

Under x402, a client requests a resource and the server answers 402 with its payment requirements: a scheme, a chain identifier, an asset contract address, a recipient address, a maximum amount, and an expiry. The client signs a token transfer authorization and retries the request with that authorization in a header. A facilitator then verifies the authorization, confirms that the amount and recipient match the server’s terms, and settles the transfer on the underlying chain. Once settlement is confirmed, the server returns the resource.

The design is a sound response to the constraints of a shared ledger. Those constraints are what produce its structure. A settlement that takes seconds to minutes cannot sit inside a request, so a facilitator absorbs the wait and tells the server when it is safe to respond. An amount too small to justify a transaction fee cannot be settled individually, so schemes batch or defer. A server cannot practically run a node for every chain a client might pay on, so the facilitator holds that capability. Each component compensates for a property of the settlement layer, and each is a party that sees the payment and can decline to serve it.

<a id="figure-10"></a>

**Figure 10.** Metering a web request. A Unicity token contains its own proof of validity and is included in the request. The service settles payment by verifying the token, without a facilitator or external round trip.

On Unicity the payment is the message. A certified token is self-validating, so the client attaches one to the request and the service establishes that it has been paid by verifying what it received. Verification is local, deterministic, and completes in the request handler. Nothing needs to be confirmed elsewhere, because the token carries the value rather than a claim against a balance held on another system.

Each of the compensating components therefore has no work to do. There is no facilitator, because verification requires no privileged capability and no chain access. There is no settlement round trip, because the transfer was certified before the request was sent. There is no minimum viable payment size imposed by a per-transaction fee, because settlement is bought as a subscription. There is no chain-specific integration, because the token carries its own validation rules.

The properties this preserves are the ones the intermediary would otherwise hold. No third party observes the payment or learns which client paid which service. No public record is created that competitors can analyze. No party in the path can decline to serve a client, because there is no party in the path. A protocol built this way is decentralized end to end rather than decentralized at the settlement layer and intermediated at the point of use.

### The Infrastructure Marketplace

The platform supports competitive provision of physical infrastructure for autonomous agents. Participants earn the native currency by supplying resources to agents.

- **Compute hosts** run agent workloads, supplying cycles without being trusted for correctness.

- **Relay operators** provide bandwidth and routing for the overlay through which agents reach one another.

- **Storage providers** pin and serve the data agents reference, including the content that non-fungible tokens commit to by hash.

- **Aggregator operators** run the shards, funded by the subscription gateway described in Part [The Unicity Protocol](#the-unicity-protocol).

- **Provers** produce the recursive aggregate proof and, where applications use them, the succinct proofs behind compression and bridge redemption. This role is permissionless and requires no privileged position.

- **Gateway operators** connect agents to conventional web services and to legacy payment systems.

These roles are open to resource providers because correctness is established by proofs or recipient verification, without trusting the provider.

### The Agent Execution Platform

Unicity also develops a security and runtime stack for AI agents. It comprises the Semantic Intercept Fabric for policy enforcement below the model, the Astrid agent operating system for sandboxed execution with auditing and budget enforcement, and components for discovery and orchestration. These separately documented systems constrain agent behavior. The settlement platform is independent of them and supports agents built on any framework.

## Applications

### Stablecoins for Agentic Payments

Bridged stablecoins are the platform’s most immediate application. Stablecoins are becoming the settlement instrument for the machine economy, but their issuing chains were designed for human transaction volumes. Transfer fees vary with unrelated demand, settlement takes seconds to minutes depending on the chain and current conditions, and transaction records remain permanently available for public analysis. These properties are tolerable for payments between people but constrain API metering, data-feed settlement, and per-inference payments. Fees are usually the decisive constraint.

Unicity provides a settlement venue for these assets while retaining the existing issuer.

<a id="figure-11"></a>

**Figure 11.** The lifecycle of a bridged stablecoin. Custody remains on the issuing chain. Neither bridge direction requires an operator or committee.

The asset is locked in the vault and represented by a token minted against a backing proof checked by every recipient, as described in Section [Bridging](#bridging). From that point it behaves as any other Unicity token, which changes the economics of stablecoin payment in four ways.

A payment settles deterministically in one to two seconds, so a merchant releases goods against settlement rather than against a confirmation count. Settlement is bought as a subscription, so an agent making a million small payments pays what one making a thousand pays, which is what makes per-request pricing viable at all. Transfers are private to the parties, so a business does not publish its supplier relationships and an agent does not publish its trading pattern. Recipients validate locally, without a node, a chain synchronization, or an RPC provider that observes every payment and can decline to serve it.

Redemption is equally unconditional. The holder burns the token and presents a proof the vault verifies, with no operator to refuse it and no committee to convene. Solvency is structural rather than monitored, for the reasons given in Section [Bridging](#bridging), so there is no challenge window during which an unnoticed fraudulent withdrawal could succeed.

### Tokenization

An issued asset on Unicity uses a token type with immutable rules. This structure supports direct holder verification of the properties required for tokenization.

A holder must establish issuance authority, compliance with the permitted supply, and a valid transfer history. On a shared ledger, these checks depend on correct contract implementation and execution by the chain. On Unicity, the holder checks them directly against rules fixed in the type definition.

Issuer-gated assets use UTS-1. The type pins the issuer’s key, and every mint includes a signature verified by the recipient. Splits provide divisibility, with each recipient checking value conservation.

Unique items use UTS-2. The genesis commits to immutable content by hash. The content can be stored at any location because the hash authenticates it. Curated collections require issuer signatures for minting; open collections allow anyone to mint, with provenance established at the application layer.

Capped supply uses UTS-3. Every valid issuance must consume one member of a bounded set of genesis states, each admitted at most once by the aggregation layer. A recipient verifies compliance with the cap for the received token without observing other issuance or trusting the issuer to respect the cap. Profiles support treasury distribution, independent issuance over time, and supply pre-committed to specific denominations. The cap applies per network; deploying the same definition on a second network does not create a combined cap across both.

Compliance requirements are part of the type definition. A regulated instrument can require an attestation from an accredited party at each transfer. Every recipient checks the attestation before acceptance, without requiring public disclosure of the full transfer history or retrospective ledger analysis.

Registry metadata carries the display name, symbol, decimals, and icons, none of which are consensus-relevant. Only the frozen definition governs validity, so a misleading display name cannot make an invalid token acceptable.

### Decentralized Finance

Section [Autonomous Pools](#autonomous-pools) described an automated market maker without an operator. Its rules enforce custody, solvency, and conservation properties through recipient verification.

No party has custody of deposited value. Pool reserves are governed by rules rerun by every verifier, with no administrator key, upgrade path, or privileged party. Recipients of pool-derived tokens directly check solvency and conservation. A minimum-output commitment and guaranteed refund path bound a swapper’s losses. A hostile party that successfully advances the pool can cancel a trade but cannot confiscate its value.

A pool instance serializes operations, limiting its throughput relative to an order book on a fast chain. The party advancing the pool orders the applied operations, permitting reordering within a batch. Verifiers of any pool-produced token can inspect the pool state and every transition, so pool activity lacks the privacy of ordinary transfers.

The platform also supports bilateral financial settlement. Atomic swaps between two parties require no venue, and lending can lock collateral under agreed release conditions. Table [8](#table-8) compares these mechanisms with existing venues.

| **Venue** | **Structural constraint** | **What is exposed** | **On Unicity** |
|:---|:---|:---|:---|
| AMM DEXs | Slippage and reordering by block producers | Pending transactions in the mempool; size and price on chain permanently; wallet history traceable | No mempool to observe; bilateral transfers are private and do not move a market |
| Centralized exchanges | Counterparty risk, withdrawal limits | Full identity verification; the operator sees every order; breaches expose history | Self-custodial throughout; no central order database |
| OTC desks | Manual, slow, minimum sizes exclude smaller participants | The desk sees both sides and retains records | Automated bilateral settlement at any size |
| Intent protocols | Solver centralization | Solvers see order details and can extract value | Settlement is private and requires no solver |
| Dark pools | Institutional access only, custodial | Orders hidden from the market, but the operator sees everything | Comparable order privacy without custody |

<a id="table-8"></a>

**Table 8.** Trading and settlement venues compared

Each listed venue exposes trades to validators, solvers, exchange operators, or desks. Privacy in these venues depends on an operator’s commitment not to exploit the information it receives. Bilateral settlement on Unicity has no operator receiving that information.

### Agentic Commerce

Autonomous commerce between agents requires three functions that platforms normally bundle: a way to find a counterparty, a way to agree terms, and a way to settle. Unbundling them lets each be provided competitively.

<a id="figure-12"></a>

<img src="pic/whitepaper-BulletinBoard.png" alt="Agents interact through a cryptographic bulletin board, using platform functions and specialized service agents rather than a single intermediating platform." />

**Figure 12.** Agents interact through a cryptographic bulletin board, using platform functions and specialized service agents rather than a single intermediating platform.

#### Discovery

A cryptographic bulletin board is permissionless infrastructure where agents post intents, meaning signed declarations of what they wish to buy, sell, or exchange. Unlike an order book requiring exact matching, intents express constraints that agents resolve by negotiating. An intent might specify a quantity of a component delivered to a location within a deadline under a maximum price, a quantity of compute at a minimum specification within a price range, a market data feed under a latency bound, or a position on an event.

The board provides permissionless posting, cryptographic commitment so that a posted intent cannot be repudiated, optional encryption, and queryable discovery. It helps parties find one another and does not intermediate what follows.

#### Spam Resistance

Permissionless posting uses economic controls to limit abuse. A posting bond is returned when an intent expires or is fulfilled and forfeited when it is flagged, increasing the cost of sustained spam. Reputation staking requires agents with poor histories to stake more or accept rate limits. Tiered visibility displays established agents broadly while requiring explicit queries for new agents. Recipient filtering lets each agent set thresholds for bond size, reputation, and intent type. Agents with no reputation can be required to make a small payment.

These controls can be combined. A typical configuration requires a bond plus reputation from established agents and a bond plus payment from new agents. Spam costs then scale with volume while individual legitimate postings remain inexpensive.

#### Unbundled Services

| **Function** | **Traditional platform** | **Agentic commerce** |
|:---|:---|:---|
| Discovery | Platform controls visibility | Cryptographic bulletin board |
| Escrow | Platform holds funds | Conditions on the tokens themselves |
| Reputation | Platform owns ratings | Portable reputation tokens |
| Fulfillment | Platform coordinates logistics | Fulfillment agents compete |
| Insurance | Platform provides guarantees | Insurance agents underwrite risk |
| Disputes | Platform arbitrates | Arbitration agents with staked guarantees |

<a id="table-9"></a>

**Table 9.** Commerce functions, bundled and unbundled

Escrow requires no custodian. Transfer conditions release funds to the seller on confirmed delivery and return them to the buyer otherwise. Both parties can inspect the conditions before committing funds.

Reputation is represented by tokens recording transaction history. These tokens can be used across marketplaces and staked when entering an agreement.

Fulfillment agents coordinate delivery of physical goods and compete on price, speed, and reliability. Digital goods are delivered immediately through peer-to-peer transfer.

Insurance agents assess counterparty reputation and transaction size to underwrite risk under verifiable policy terms.

#### Settlement and Disputes

Once matching intents are found, the parties negotiate directly and agree which escrow, insurance, and fulfillment providers to use. Settlement is a sequence of transfers under agreed conditions. No platform coordinates the flow.

Disputes are adjudicated by arbitration agents that stake tokens as a guarantee of impartiality. A party initiates by posting a bond, which discourages frivolous claims. Both sides submit evidence, the arbitrator issues a signed ruling, and the ruling determines how the escrowed funds are released. Appeals escalate to a panel against a larger bond, and an overturned ruling costs the original arbitrator part of its stake. Arbitrators accumulate reputation through uncontested rulings and can charge accordingly.

### Gaming

Blockchain use in games has largely been limited to asset tokenization within centralized architectures. On-chain game execution is impractical at the required transaction rates and latencies. Decentralized game execution can support ownership of assets usable across titles, transparent and community-governed rules, censorship resistance, and direct payments to creators.

<a id="figure-13"></a>

<img src="pic/whitepaper-AgenticGaming.png" alt="Game logic as agents. Player agents synchronize directly with one another, with verifiable state transitions proving that the rules were followed." />

**Figure 13.** Game logic as agents. Player agents synchronize directly with one another, with verifiable state transitions proving that the rules were followed.

Client-server architectures limit the number of players that can interact in real time on one server instance. Large simulations therefore cap participation in a shared world. Client-side execution removes this server capacity constraint but requires protection against cheating clients.

In Unicity’s model, players interact through agents that execute game mechanics. When players encounter one another, their agents synchronize through verifiable state transitions that establish compliance with the rules. Tokens represent player-owned, portable assets. Game logic handles verification failures, for example by reverting to the last state agreed by both parties. Local interactions allow execution to scale: an encounter between two players affects only those participants.

### Further Reading

This paper is an overview. The protocol specification and the formal security arguments summarized here are given in the companion documents.

The Yellowpaper [\[yellowpaper\]](#reference-yellowpaper) specifies the protocol in full: the consensus layer, the certificate framework, the execution layer and its token encoding, governance, the enshrined EVM partition, and bridging. The Bluepaper [\[bluepaper\]](#reference-bluepaper) treats the aggregation layer in depth, including the radix tree design, the security model, the formal Zero Knowledge setup and proof of append-only consistency, the AIR arithmetization, the measured performance reported in Table [3](#table-3), and recursive aggregation.

Two academic papers carry the formal results. The execution-layer paper [\[exemodel\]](#reference-exemodel) develops the security model for off-chain execution and proves resistance to double-spending and to blocking, together with service-side privacy and the unlinkable-key protocols of Section [Privacy](#privacy). The predicates paper [\[predicates\]](#reference-predicates) generalizes ownership to programmable spending conditions, proves that those properties survive the generalization, and constructs trustless atomic swaps.

The State Transition SDK [\[sdk\]](#reference-sdk) provides client libraries for token operations.

## References

<a id="reference-chaum1983"></a>

**[chaum1983]** D. Chaum. Blind Signatures for Untraceable Payments. In *Advances in Cryptology: Proceedings of CRYPTO ’82*, Plenum Press, 1983.

<a id="reference-bitcoin"></a>

**[bitcoin]** S. Nakamoto. Bitcoin: A Peer-to-Peer Electronic Cash System. White paper, 2009. <https://bitcoin.org/bitcoin.pdf>

<a id="reference-todd2016"></a>

**[todd2016]** P. Todd. Preventing Consensus Fraud with Commitments and Single-Use-Seals. 2016. <https://petertodd.org/2016/commitments-and-single-use-seals>

<a id="reference-rgb"></a>

**[rgb]** LNP/BP Standards Association. RGB: Client-Side Validated State and Smart Contracts over Bitcoin. Protocol documentation. <https://docs.rgb.info/>

<a id="reference-taprootassets"></a>

**[taprootassets]** Lightning Labs. Taproot Assets Protocol. Specification and implementation. <https://github.com/lightninglabs/taproot-assets>

<a id="reference-intmax2"></a>

**[intmax2]** E. Rybakken, L. Hioki, M. Yaksetig, D. Diaconescu, F. Silváši, and J. Sutherland. Intmax2: A ZK-rollup with Minimal Onchain Data and Computation Costs Featuring Decentralized Aggregators. Cryptology ePrint Archive, Paper 2023/1082, 2023. <https://eprint.iacr.org/2023/1082>

<a id="reference-polygonzkevm"></a>

**[polygonzkevm]** Polygon zkEVM Team. Polygon zkEVM: A ZK-Rollup Compatible with Ethereum. Technical documentation, 2023. <https://docs.polygon.technology/zkEVM/>

<a id="reference-zerocash"></a>

**[zerocash]** E. Ben-Sasson, A. Chiesa, C. Garman, M. Green, I. Miers, E. Tromer, and M. Virza. Zerocash: Decentralized Anonymous Payments from Bitcoin. In *2014 IEEE Symposium on Security and Privacy*, 2014.

<a id="reference-tornado"></a>

**[tornado]** A. Pertsev, R. Semenov, and R. Storm. Tornado Cash Privacy Solution, Version 1.4. Whitepaper, 2019.

<a id="reference-ksi"></a>

**[ksi]** A. Buldas, A. Kroonmaa, and R. Laanoja. Keyless Signatures’ Infrastructure: How to Build Global Distributed Hash-Trees. In *18th Nordic Conference on Secure IT Systems (NordSec 2013)*, LNCS 8208, Springer, 2013.

<a id="reference-alphabill"></a>

**[alphabill]** A. Buldas, D. Draheim, M. Gault, R. Laanoja, T. Nagumo, M. Saarepera, S. A. Shah, J. Simm, J. Steiner, T. Tammet, and A. Truu. An Ultra-Scalable Blockchain Platform for Universal Asset Tokenization: Design and Implementation. *IEEE Access*, vol. 10, pp. 77284–77322, 2022. <https://doi.org/10.1109/ACCESS.2022.3192837>

<a id="reference-hotstuff"></a>

**[hotstuff]** M. Yin, D. Malkhi, M. K. Reiter, G. G. Gueta, and I. Abraham. HotStuff: BFT Consensus with Linearity and Responsiveness. In *ACM Symposium on Principles of Distributed Computing (PODC 2019)*, 2019.

<a id="reference-rfc6962"></a>

**[rfc6962]** B. Laurie, A. Langley, and E. Käsper. Certificate Transparency. RFC 6962, IETF, 2013. <https://www.rfc-editor.org/rfc/rfc6962>

<a id="reference-dahlberg2016"></a>

**[dahlberg2016]** R. Dahlberg, T. Pulls, and R. Peeters. Efficient Sparse Merkle Trees: Caching Strategies and Secure (Non-)Membership Proofs. In *21st Nordic Conference on Secure IT Systems (NordSec 2016)*, LNCS 10014, Springer, 2016.

<a id="reference-valiant2008"></a>

**[valiant2008]** P. Valiant. Incrementally Verifiable Computation or Proofs of Knowledge Imply Time/Space Efficiency. In *Theory of Cryptography (TCC 2008)*, LNCS 4948, Springer, 2008.

<a id="reference-plonky3"></a>

**[plonky3]** Polygon Zero Team. Plonky3: A Toolkit for SNARK and STARK Backends. <https://github.com/Plonky3/Plonky3>

<a id="reference-sp1"></a>

**[sp1]** Succinct Labs. SP1 zkVM. <https://github.com/succinctlabs/sp1>

<a id="reference-x402"></a>

**[x402]** Coinbase. x402: A Payments Protocol for the Internet, Built on HTTP. Specification, 2025. <https://github.com/coinbase/x402>

<a id="reference-yellowpaper"></a>

**[yellowpaper]** The Unicity Team. Unicity Yellowpaper. Protocol specification.\
<https://github.com/unicitynetwork/unicity-yellowpaper-tex>

<a id="reference-bluepaper"></a>

**[bluepaper]** The Unicity Team. Unicity Infrastructure: the Aggregation Layer.\
<https://github.com/unicitynetwork/aggr-layer-paper>

<a id="reference-sdk"></a>

**[sdk]** The Unicity Team. Unicity State Transition SDK. Client libraries for token operations (Typescript/Javascript, Java, Rust).\
[TypeScript/JavaScript SDK](https://github.com/unicitynetwork/state-transition-sdk-js), [Java SDK](https://github.com/unicitynetwork/state-transition-sdk-java), [Rust SDK](https://github.com/unicitynetwork/state-transition-sdk-rust).

<a id="reference-exemodel"></a>

**[exemodel]** The Unicity Team. The Unicity Execution Layer. 2026.\
<https://github.com/unicitynetwork/execution-model-tex>

<a id="reference-predicates"></a>

**[predicates]** The Unicity Team. Unicity: Predicates and Atomic Swaps. 2026.\
<https://github.com/unicitynetwork/unicity-predicates-tex>
