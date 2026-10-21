# Unicity Glossary

## Agent

A software system that acts on a user's or organization's behalf. An AI agent may use models, tools and services to make decisions and initiate payments. In current Unicity terminology, an agent is not a special kind of active asset, token or smart contract. Token predicates and validation rules enforce settlement conditions independently of an agent's reasoning.

## Aggregation Layer

The infrastructure that records spent-state identifiers in an append-only, sharded radix Sparse Merkle Tree. It supplies inclusion and exclusion proofs and proves that updates preserve existing entries. It does not execute every application's transaction logic.

## ALPHA

An early-participation asset discussed in the community update. Its conversion into the eventual native token is not finalized. Earlier fixed conversion ratios must not be presented as current terms.

## Asset

Something represented by a token: for example currency, a collectible, an identity claim or a position in a pool. A token's cryptographic validity does not by itself establish its market value or the truth of an issuer's external claims.

## Astrid

The runtime inside Unicity AOS. Astrid executes WebAssembly capsules, mediates access through capabilities, routes messages and meters resources. AOS packages the runtime with tools, interfaces and integrations for running AI applications.

## Atomic Swap

An exchange whose conditions ensure that all participating transfers complete or the parties can reclaim their assets. Unicity uses programmable predicates and proofs to coordinate settlement without making an order-matching service a trusted custodian.

## Authenticator

Cryptographic evidence, such as a signature, that satisfies an authorization requirement. An authenticator establishes authority under the relevant predicate; the network's uniqueness proofs separately establish that a state has not been spent in a conflicting transition.

## Autonomous Pool

A pool represented by a token containing reserves, outstanding shares and consumed-input information. Anyone can propose a transition, but recipients accept it only if it follows the pool's fixed rules. Separate pools can operate in parallel; updates to one pool still contend for its current state.

## Blockchain Trilemma

The tension between decentralization, security and scalability in architectures where validators replicate transaction execution and state. Unicity reduces this replication by separating recipient validation, uniqueness recording and consensus certification. This does not eliminate availability, implementation or consensus assumptions.

## Byzantine Fault Tolerance and BFT Core

Byzantine fault tolerance is the ability to reach agreement despite some participants failing or acting maliciously, within a protocol's fault and network assumptions. Unicity's BFT Core verifies shard consistency proofs and certifies roots. It maintains the trust base and certified state without an ordinary transaction blockchain.

## Capsule

An installable WebAssembly component in Astrid, accompanied by a manifest declaring its interfaces and requested permissions. Capsules can supply tools, model connections, memory, frontends or workflow components. They access host services through interfaces exposed by the runtime.

## Capability

In Astrid, a scoped authorization to use a resource or perform an operation. Capability enforcement limits what a component may do regardless of what a model asks it to do. Permissions, identity and resource limits complement sandbox isolation.

## CLOB (Central Limit Order Book)

A shared collection of buy and sell orders with matching rules. The whitepaper uses the enshrined EVM partition for applications requiring a single ordered matching queue. Bilateral trades can settle through atomic swaps without requiring a shared order book.

## Consensus Layer

The layer that establishes a unique certified history and live certification tip. The current design combines BFT agreement with Proof of Stake for validator selection and accountability. Certification does not mean that validators execute or learn every private transaction.

## Consistency Proof

Evidence that a new aggregation state extends an earlier state without deleting or modifying previously recorded entries or admitting conflicting registrations. Consistency proofs protect the spent-state registry; application predicates and token-type rules are checked separately by recipients.

## Decentralized Autonomous Organization (DAO)

An organization whose proposal, voting and treasury rules are implemented through verifiable authorization and execution rules. Unicity applications can use programmable tokens, multisignature predicates or contracts on the enshrined EVM partition. An AI agent is not required for a DAO.

## DEX (Decentralized Exchange)

An application for exchanging assets under verifiable settlement rules. Unicity supports designs based on atomic swaps, autonomous pools and shared contracts where ordered state is needed. A protocol design is not evidence that a particular exchange is deployed.

## Enshrined EVM Partition

A certified partition providing an Ethereum-compatible execution environment for shared, ordered state. The whitepaper places governance, staking contracts and native currency here. Its shared execution charges gas; peer-to-peer token transfers use a different access model.

## Exclusion Proof

Also called a non-inclusion proof: evidence that a state identifier is absent from a particular certified tree root. It describes that state of the registry, not a permanent promise that the identifier will never be registered.

## Execution Layer

The layer where participants construct transactions and recipients verify token histories, predicates, issuance rules and proofs. Most execution occurs off-chain. The enshrined EVM partition serves applications that need shared, ordered execution.

## Finality and Finality Gadget

Finality means that a certified transition is settled under the applicable consensus and verification assumptions. The current whitepaper describes deterministic BFT certification. “Finality gadget” appears in older materials; it should not be used to imply that today's design depends on a separate mining chain.

## Forge

The AOS development workflow for building and connecting capsules into an application. It helps turn an application specification into components that can be run and inspected under Astrid's permissions and resource controls. Generated code still needs review and testing.

## Hash-Based Consistency Proof

A proof based on authenticated tree structure and hashes that demonstrates an allowed append-only update. Its cost depends on the changed paths. Succinct consistency proofs can certify the same kind of integrity statement without exposing all of those paths to each verifier.

## History Compression

Using succinct proofs to replace a growing body of validation history with compact evidence. Token-history compression and recursive aggregation of infrastructure consistency proofs address different histories and should not be treated as interchangeable.

## HotStuff

A family of Byzantine fault-tolerant consensus protocols relevant to the design of the BFT Core. It is a consensus mechanism, not a token type or an application agent. Precise implementation details belong to the current consensus specification.

## Inclusion Proof

Evidence that a state identifier and its associated commitment occur in a particular certified aggregation root. Inclusion is one part of validating a transfer; it does not establish that an arbitrary token obeys its issuance and application rules.

## Ledger

A record of states and transitions. Unicity avoids a single shared ledger of all application transactions: a token carries its own validation history, while public infrastructure records compact spent-state entries and certifies roots.

## Mint Reason

The evidence explaining why a token was validly created under its token type's issuance policy. Examples include issuer authorization, a permitted split or proof of locked backing. Recipients recheck issuance rules; a declared supply limit alone does not enforce scarcity.

## Nametag Tokens and Unicity ID

Nametags provide human-readable identifiers that applications can associate with cryptographic identities. In Sphere, an @nametag resolves a recipient's public key through the messaging and identity infrastructure. A resolved nametag does not establish which network the recipient is currently using; sender and recipient must agree on the network.

## Native Currency

The protocol currency described for the enshrined EVM partition, including gas and staking uses. A backed token representation can circulate in the peer-to-peer execution layer, with locking and redemption preserving supply across representations. ALPHA and XP must not be assumed to have a fixed conversion into this currency.

## Off-chain

Stored or executed outside the consensus-maintained shared state. Off-chain does not mean unverified: Unicity recipients validate token data and proofs locally. Wallet storage and recovery arrangements depend on the product being used.

## On-chain

Recorded or executed in consensus-certified network state. In Unicity, this normally concerns spent-state commitments and certificates, or shared execution in the enshrined EVM partition. It does not imply that private token histories, prompts or application data are publicly stored.

## Oracles

The term has several meanings. An external-data oracle attests to information from outside the protocol; a signature identifies its source but does not prove the information true. Unicity's uniqueness service answers whether an asset state has been registered as spent. An AOS Oracle connects an external AI agent harness to AOS; it is not a blockchain price feed.

## Owner Predicate

The condition that must be satisfied to spend a token's current state. It may require a signature, multiple authorizations or other verifiable conditions. Ownership need not be represented by one fixed public key.

## Predicate

A rule that evaluates whether a proposed transition meets a spending condition. Predicates operate alongside token-type rules, issuance verification and uniqueness proofs. A model's decision is not a substitute for satisfying these rules.

## Principal

An identity on whose behalf Astrid performs an operation. Principals provide a basis for separating permissions, resources and audit attribution between users, agents and services sharing a runtime.

## Programmability

The ability to express verifiable spending conditions and state-transition rules. Unicity uses predicates, token types, proof-based verification and, where shared ordering is required, contracts on the enshrined EVM partition.

## Proof of Stake (PoS)

The current design for validator selection and economic accountability. Validators bond collateral, voting power is stake-weighted, and objective double-signing evidence can trigger slashing. Staking contracts reside on the enshrined EVM partition. An initial authorized validator set may precede activation of the complete PoS mechanism; TGE alone does not establish activation.

## Recursive Aggregation

Combining shard consistency proofs across rounds, from genesis, into a compact proof of the recorded history's integrity. Verification can establish preservation and uniqueness without trusting validators for those properties. It does not prove data availability, censorship resistance, timely progress or the truth of external inputs.

## Software Development Kit (SDK)

Libraries for integrating a product or protocol. The State Transition SDK deals with token construction, proofs and verification; the Sphere SDK provides wallet, payment and messaging integration; Astrid's development interfaces support capsules and agent applications. Their APIs and guarantees are different. Use documentation for the exact package and version.

## Sparse Merkle Tree (SMT)

An authenticated key-value structure with efficient inclusion and non-inclusion proofs. The current aggregation design uses a sharded radix SMT, partitioning identifiers by key prefix so shards can update and prove their state independently.

## Sphere

Unicity's wallet and communications application. The current Sphere SDK uses wallet-api for durable token inventory and payment delivery, while spending keys remain local. Nostr handles messaging and nametag bindings, not the payment transport. A DIRECT:// identifier is not a supported payment recipient; use an @nametag or the supported chain public key.

## State Transition

A change from one token state to another. The sender satisfies the current spending predicate and obtains uniqueness evidence; the recipient verifies the transition and applicable token rules. Identifiers are derived with fresh randomness so public spent-state entries need not reveal a linkable transaction history.

## Subscription and Gateway

A gateway provides access to aggregation services. The whitepaper describes subscriptions denominated in stable currency, allowing submissions without a separate network charge on every transfer. Provider limits and pricing vary. EVM gas, application charges, bridge charges and external-chain fees are separate.

## TGE (Token Generation Event)

The event associated with launching and distributing the native token. As recorded in the public FAQ reviewed on 2026-10-21, the target is Q2 2027 and updated tokenomics are targeted for Q1 2027. Final supply, allocations, conversion terms, claim mechanics, KYC requirements and exchange listings must come from subsequent official announcements.

## Token

A self-contained cryptographic object carrying its genesis, state and evidence needed to validate ownership and transfers. It can represent value or another application-defined asset. Recipients verify its type and issuance rules as well as authorization and uniqueness evidence.

## Token Type and Unicity Token Standard (UTS)

A definition of the validation and issuance rules recipients enforce for a token. The whitepaper distinguishes UTS-0 blank tokens with no intrinsic value, UTS-1 fungible assets, UTS-2 non-fungible assets, UTS-3 capped-issuance series and UTS-4 pools. UTS-3 enforces a supply cap through a bounded set of genesis states, each usable at most once. A wallet must understand a type before accepting its claims.

## Trust Base

The validator identities, weights and configuration needed to check network certificates. Practical verification uses certificates and the applicable trust base for fast finality. Recursive audit proofs provide a different route for checking historical aggregation integrity against genesis.

## Unicity

A settlement architecture in which assets are held off-chain and validated by recipients, while the network certifies compact evidence preventing conflicting spends. Separating execution, aggregation and consensus allows independent transactions to proceed without replicating all application state across validators.

## Unicity AOS

An environment for AI agents and their tools, data and services. AOS packages Astrid with interfaces, integrations, capsules and development workflows. It provides common permission and audit mechanisms while allowing models and workflows to be replaced.

## Unicity Audit

An integration for anchoring eligible audit evidence to the Unicity Network and returning a verification proof. Astrid's local signed, hash-linked audit trail is not automatically anchored. An anchored commitment protects the integrity of the committed evidence; it does not prove that the recorded claim was true or that an agent's action was appropriate.

## XP

Participation points covered by the community update. Participation is intended to be rewarded, but the XP-to-token ratio and final reward schedule remain undecided in the FAQ reviewed on 2026-10-21.

## Zero-Knowledge and Succinct Consistency Proofs

Cryptographic proofs can certify that an aggregation update preserves the registry's rules without requiring every verifier to replay all updates. The current design describes STARK-based consistency proving and recursive aggregation. Succinctness reduces verification work; the use of zero-knowledge technology does not by itself mean that all transaction or application information is confidential. Unicity's off-chain data model and disclosure rules separately determine who sees token data.
