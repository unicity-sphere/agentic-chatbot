# Unicity Public FAQ

## What is this and why should I care?

Unicity is a settlement protocol in which assets are self-contained tokens, transferred directly between parties and validated by their recipients. It moves ordinary asset transfers and application execution off a shared transaction ledger.

In shared-ledger systems, transactions compete for validator processing capacity, storage and the computation needed to execute smart contracts.

Each token carries its own history, validation rules and cryptographic proofs. A uniqueness service records compact, anonymous identifiers of spent asset states so that the same state cannot be spent twice. A BFT consensus layer certifies the service’s state; validators do not execute the peer-to-peer transactions themselves.

**A Comparison: Bank Accounts vs Physical Cash**

Think about the difference between a bank account and physical cash. When you want to make a transfer with a bank account you send a message to the bank and the bank updates its ledger. This is the model followed by traditional blockchains except there is no single trusted authority maintaining the ledger. Unicity is like physical cash i.e. you simply hand to the recipient the physical cash. No one else needs to know about it, and it is the recipient's responsibility to verify the authenticity of what they receive.

A recipient can verify a certified token locally using its history, proofs and an authenticated trust base. The token type fixes issuance and validation rules, while ownership predicates specify who may spend it and under what conditions. Ordinary settlement relies on the consensus quorum; the recursive proof design additionally supports auditing the integrity of the recorded history. Bridged assets also require verification of their backing on the source chain.

**Why should I care ?**

The main benefits are horizontal scaling, privacy from keeping transaction details off the network, and predictable access costs. A transfer still needs a uniqueness certificate, but the network does not have to execute or store the full transaction.

**User Friction**

Applications can hide the protocol details and let users send certified tokens through familiar channels such as messaging, NFC or QR codes. Verifying an already certified token can happen offline. Creating a new payment while offline requires additional preparation or trusted hardware, as explained below.

**Developer Friction**

Traditional blockchain development often imposes significant friction, forcing developers to contend with gas fees, specialized tooling and bespoke programming languages like Solidity. This creates a steep learning curve and limits the use of familiar Web2 development practices. Unicity drastically reduces this friction as developers can leverage existing Web2 skills and a vast ecosystem of traditional tooling and platforms for asset creation, management, and application logic.

This is what a payment looks like in Unicity

await sphere.send("USDC", 100, "@merchant");



**AI agent payments**

AI agents need wallets, predictable spending costs and a way to verify payments. Unicity lets an agent pay for API calls, data or compute using tokens that the service verifies locally. The same payment interfaces work for ordinary software clients. Spending limits and decisions about what to buy belong to the application and its runtime; the protocol verifies settlement.

**Throughput**

Recipients validate their own transactions, while aggregation shards batch spent-state registrations. Adding shards adds capacity, and consensus processes shard roots rather than every user transaction. Actual throughput depends on the deployment and workload.

## Why is it called Unicity

It comes from Unicity Proof or proof of uniqueness, the core invention.The Unicity infrastructure generates uniqueness proofs.

## What is Unicity Labs, what is Unicity Foundation?

Unicity Labs is a company that employs the core team to continue to develop the protocol. The Unicity Foundation is a Swiss non-profit organization that is responsible for ecosystem and community development.

## Does the world really need another L1?

Unicity addresses a different scaling problem: how to settle peer-to-peer transfers without requiring validators to execute every transaction or maintain a public ledger of every asset. Its purpose-built uniqueness service and BFT consensus support that model. The enshrined EVM partition provides shared, ordered execution where an application needs it.

## What is the history of this project?

The protocol was invented by Vladimir Rogojin (@cryptohog). He was working with Somnium Space, a metaverse company trying to build massive online immersive simulations, researching how to do execution on the client side to reduce the burden on centralized servers and came up with the idea of Unicity.

Most of the team originally worked at Guardtime, an Estonian company founded in 2007 with a background in cryptographic integrity and blockchain systems. That experience informs the Unicity protocol’s emphasis on independently verifiable proofs.

The alpha network launched in June 2024 for testing and early community participation. Its historical distribution model does not define the final mainnet tokenomics. The latest community update supersedes all earlier tokenomics announcements.

Project phases:

- Phase 1: early community participation (ended on 19 February 2026)

- Phase 2: incentivized product testing

- Phase 3: mainnet

## Why do you think this project will be a success story?

<span class="mark">AI agents increasingly discover services, purchase data and compute, and make payments within budgets set by their operators. These workloads call for frequent, small transfers with predictable costs and verification that can run inside the application.</span>

<span class="mark">Shared-ledger systems make these payments compete for transaction processing capacity. Unicity separates local application execution from the network coordination needed to prevent double-spending.</span>

**<span class="mark">Our Solution:</span>**

<span class="mark">Peer-to-Peer Infrastructure for Machine-Speed Commerce</span>

<span class="mark">The Unicity Protocol represents assets as peer-to-peer cryptographic objects and moves their validation to the recipients. The network certifies uniqueness, while wallets and applications execute their own logic. Shared-state applications can use the enshrined EVM partition.</span>

**<span class="mark">What the architecture provides:</span>**

<span class="mark">\* Peer-to-peer asset transfers with recipient-side validation</span>

<span class="mark">\* Programmable tokens and settlement mechanisms for applications such as trading and lending</span>

<span class="mark">\* Deterministic finality, described in the whitepaper as approximately one to two seconds under normal operation</span>

**<span class="mark">Why now?</span>**

<span class="mark">The autonomous economy is emerging now. AI agents are already conducting transactions, making purchases, and coordinating economic activity. But they're constrained by infrastructure designed for humans.</span>

<span class="mark">We are building settlement infrastructure for frequent, small agent payments. The architecture supports horizontal scaling and local verification; adoption depends on useful products, reliable operation and developer uptake.</span>

## If tokens are stored locally what happens if I lose my device?

Self-custody requires backups of both your private keys and the token data needed to verify and spend your assets. A recovery phrase alone may not recover token histories that were stored only on a lost device, because there is no public ownership ledger from which to reconstruct them. Backups should be encrypted and kept up to date.

Applications can provide storage and recovery services for token data. For key-controlled tokens, storing the data with a service does not by itself give that service spending authority, but unencrypted histories can reveal transaction details. Recovery and custody guarantees depend on the application.

## How do you detach tokens from other chains ?

Unicity is designed to be chain agnostic. Below is the breakdown of how to mint tokens based on asset types and source blockchains.

- **Native currency:** the current design places the native currency on the enshrined EVM partition. A vault locks native currency to back an equal-value token in the peer-to-peer execution layer. A certified burn of that token authorizes release of its backing. Both sides share Unicity’s root of trust, and this movement does not create additional native supply.

- **Tokens issued directly on Unicity:** anyone can define a token type and construct a mint, but recipients must verify that issuance is authorized under the type’s rules. A uniqueness certificate alone does not make a mint legitimate. Supply limits require an enforceable issuance policy, not just a number written into metadata.

- **Assets from external chains:** a bridge locks the source asset and supplies evidence that an execution-layer token is backed by that lock. The security and finality assumptions depend on the source chain and the bridge implementation.

For the bridge specified in the Yellowpaper, the wallet first obtains and stores the certified token genesis, then locks the matching asset in the source-chain vault. Recipients accept the token only after verifying a final lock that matches its identifier, recipient and amount. Certifying the genesis alone does not create a backed asset.

The recipient verifies the source-chain backing using the bridge’s defined finality mechanism, such as carried inclusion proofs or a query to a source-chain node. Using a trusted RPC service introduces that service’s trust assumptions. Unicity’s consensus does not establish another chain’s finality.

To redeem, the owner burns the execution-layer token with a transfer that fixes the release recipient and amount. The vault verifies evidence of valid backing, token history and the certified burn, and prevents the same claim from being redeemed twice. The design supports succinct proofs so a source-chain contract need not replay an arbitrarily long token history. Proof production can be delegated without giving the prover control of the payout.

Proof costs, confirmation times and supported asset types depend on the deployed bridge. The design does not imply that every chain or asset is already supported.

Where a source chain cannot verify the required proofs, a bridge may rely on a custodian or signing committee. Those are additional trust assumptions and must be disclosed by that bridge.

## How does Unicity compare to L2s?

Both approaches separate responsibilities across layers, but they put different work on those layers. A conventional rollup orders transactions and settles them to an underlying chain. Unicity’s peer-to-peer execution layer has the following properties:

1.  Each asset carries its own verifiable history and rules.

2.  Recipients validate transfers; a sequencer is not required for ordinary bilateral transfers.

3.  Spends register compact state identifiers with the aggregation layer, which batches them for certification.

4.  Tokens and their proofs move directly between parties and can be stored independently of the network.

5.  Application logic runs off-chain; applications that need shared, ordered state can use the enshrined EVM partition.

Rollups inherit settlement and data-availability constraints from their underlying chain. Unicity provides its own consensus and purpose-built spent-state registry. Its capacity grows by adding aggregation shards, while users retain responsibility for their token data.

Breakdown by technical aspects:

- How trust and decentralization propagates downwards. This is closest - just like ZK L2s, the Aggregation Layer presents proofs of correct operation to L1.

<!-- -->

- Reduction of validation effort: aggregation proofs establish append-only updates to the spent-state registry. They do not prove that every user transaction or application computation was valid. Recipients check token issuance, ownership, value conservation and application rules.

<!-- -->

- Reduction of state: the aggregation layer records compact spent-state entries and returns proofs. Consensus certifies aggregated roots and checks consistency proofs, independently of transaction contents.

<!-- -->

- Data availability: token owners preserve their assets and histories. Infrastructure operators separately maintain the data needed to serve registry proofs and audit certified transitions.

## Give me a simple explanation of how it works

Unicity separates three jobs. The execution layer transfers tokens between parties, whose wallets validate them. The aggregation layer records spent-state identifiers and proves that existing records were not removed or altered. The BFT consensus layer certifies the resulting roots. The current design uses Proof of Stake for validator selection, with staking and governance contracts on an enshrined EVM partition.

The uniqueness service uses an append-only sparse Merkle tree to record each spent state once. It returns:

1)  Inclusion proofs, showing that a state identifier is recorded with the commitment to its authorized transition.

2)  Non-inclusion proofs, showing that an identifier was absent at a particular certified state. This is not a reservation or a guarantee of future inclusion.

**Example Use Cases**

**Alice transfers a token to Bob**

Alice’s wallet signs a transfer to Bob, obtains its inclusion proof and Unicity Certificate, and attaches them to the token. Bob verifies the token’s issuance, history, spending conditions and certificate against his authenticated trust base. The infrastructure receives compact commitments, not the transfer’s amount or recipient details. Network timing and application metadata still need appropriate privacy protection.

**Alice mints an NFT**

Alice’s wallet creates an NFT with a token type, content commitment and mint authorization. It registers the genesis with the uniqueness service. A recipient checks both the uniqueness certificate and the type’s issuance rules; a claimed collection size in metadata alone does not enforce a supply cap.

**An AI assistant pays for a data request**

An AI assistant needs a result from a paid data API. Its wallet obtains a certified transfer to the service and attaches the token to the web request. The service checks the token’s rules, payment details and proofs locally before returning the result. This verifies payment without requiring the service to trust the AI assistant’s reasoning or a separate payment facilitator.

## Can Unicity be an L2 of another blockchain?

The recipient-validation model could be anchored to another chain, but the resulting system would inherit that chain’s security, cost and finality properties. Unicity’s own infrastructure is designed to provide:

- Deterministic certification: the whitepaper describes settlement in approximately one to two seconds under normal operation. Once a certificate is issued, no confirmation-depth wait is required under the consensus security assumptions.

- Compact verification: recipients check certificates against an authenticated validator trust base and verify the token’s own proofs, without downloading a global transaction ledger.

Anchoring the model elsewhere would require a suitable uniqueness registry and a way for recipients to authenticate that chain’s state. It is an architectural possibility, not a claim of a deployed L2 integration.

## What does the consensus layer store and certify?

The BFT Core certifies aggregated shard roots and maintains the state needed for consensus, validator configurations and certified handoffs. It does not maintain a global ledger of peer-to-peer user transactions. Aggregation shards retain the spent-state registry; tokens and their transaction histories remain with their holders. The enshrined EVM partition separately maintains conventional account and contract state for shared execution, including staking and governance.

## What can Unicity not do? What are the tradeoffs?

1.  Peer-to-peer execution has no global atomic transaction spanning every asset, so operations such as flash loans do not carry over directly. Ordinary bilateral transfers have no public mempool to front-run, but applications with contended shared objects can have ordering exposure. The enshrined EVM uses conventional transaction ordering.

2.  There is no public global ledger of peer-to-peer asset ownership. Token histories are visible to recipients unless compressed or otherwise protected, and applications may require additional disclosure or identity checks. Privacy from the infrastructure does not mean that all application data is hidden from every participant.

3.  Recipients must validate incoming tokens and preserve their data. Multi-party operations require explicit coordination and appropriate recovery paths. Cryptographic proofs establish the integrity of recorded state; timely service and a unique live certification history still depend on consensus and data availability.

## If there is no shared state how to support atomic transactions ?

**Short answer**

Predicates. Predicates can implement a 2-phase commit protocol, where the Uniqueness Oracle Layer provides synchronization support.

**Long answer**

In general case, parties A, B, C, …, Z plan to perform an "atomic swap" of their tokens with each other. By "atomic swap" we mean that by the end of the swap session, either all tokens change their owners or all of them remain with their original owners i.e. a partial ownership change where some tokens change their owners, while others remain at their original owners should not happen.

For simplicity, in order to explain the core principle, we only consider here A and B exchanging their tokens such that after the "atomic swap" A's token ends up at B's custody and B's token ends up at A's custody. We consider special type of predicate called "escrow" facilitating conditional unlock of the token: A's token can be unlocked and spent to B if B's token has been locked to the analogous escrow predicate meant to be unlocked by A. Thus, successful atomic token swap happens like this: A and B lock their tokens to the respective escrow predicates and demonstrate this to each other. Then, B can unlock the escrow predicate with a token from A by showing to the escrow the proof of the B's token locked to the escrow as well. Symmetrically, A can unlock the escrow with B's token. However, if some of the parties, A or B did not lock their tokens to the escrow predicate within predetermined time window, A or B should be able to reclaim their tokens back by proving to the escrow predicate the counterparty's token has not been locked to the respective escrow predicate. For instance, A can reclaim her token back, if she proves to the predicate that B never locked his token in the escrow. The proof of parties locking their tokens to the escrow predicates is achieved by means of the unicity proof whose position in the Merkle tree is uniquely defined by the respective swap session id and token id. I.e., it is always possible to prove whether a given party has locked or never locked his/her token to the escrow predicate. Note, that we should not present to the escrow predicate the counterparty's token itself, but only the fact that it was (or never was) locked to the counterparty's escrow (unicity proof), thus preserving the local verifiability of all the tokens participating in the atomic swap session.

## If there is no shared state how do smart contracts work?

Unicity supports programmable tokens and shared smart contracts. In the peer-to-peer execution layer, a token type defines its issuance and transition rules, while an ownership predicate defines the conditions for spending it. Recipients verify those rules locally. Applications that need shared, ordered account state can use the enshrined EVM partition.

Single Assets are programmed using predicates, or functions that return a single TRUE or FALSE depending on whether the input meets some condition. Predicates are used by assets to enable customization and programmability, similar to Bitcoin locking and unlocking scripts. The most basic form of a predicate that defines ownership would be the verification of a digital signature, i.e., in order to transfer ownership, the transition needs to be signed by a private key that matches the public key stored as part of the predicate.

Predicates can express shared ownership. A token might require a signature from either key A or key B, or require both signatures for a transfer. Wallets and application software evaluate the predicate as part of token verification; this does not require a special agent runtime.

There can be many types of predicates (an ownership predicate defines ownership, a data predicate defines the mutability of data inside an NFT etc.) but the common characteristic is that they are applied at the token level. They exist as part of the transaction validation rules for individual tokens.

For multi-asset operations, applications coordinate transfers using explicit conditions and proofs, such as the interlocking predicates used for atomic swaps. AI agents can participate through the same wallet and SDK interfaces as other users. AI reasoning is not the mechanism that enforces the token’s rules.

## Is there anyone else doing something similar to you?

Yes. Client-side validation has precedents in electronic cash and single-use seals. RGB and Taproot Assets combine client-side asset data with Bitcoin-based commitments. Unicity builds a purpose-specific uniqueness registry so ordinary transfers do not require a separate transaction on an external chain.

The whitepaper also compares Unicity with Intmax2, which moves transaction data and balance proofs to clients while settling through Ethereum. Unicity supplies its own consensus and shards its spent-state registry. These systems share some goals but differ in their settlement dependencies and proof models.

Unicity’s infrastructure proofs establish correct, append-only changes to the spent-state registry. Recipients validate transaction logic. Ordinary transfers do not need a client-generated privacy proof, because the network does not receive their contents. Succinct proofs can also support history compression and bridge redemption.

The aim is portable, independently verifiable assets and direct transfers between their holders. Interoperability still depends on the rules and trust assumptions of each bridge and asset type.

## Walk me through a transaction

There is the technical flow and the user experience. If a user needs to know anything about the details we have failed.

<img src="pic/faq-image5.png" alt="Unicity protocol illustration" />

**Simple explanation**

Payer A’s wallet creates and signs a transfer to Payee B. It sends the aggregation layer a registration request containing the spent-state identifier, a commitment to the transition and its authorization, rather than the full token or transaction. Once certified, the wallet receives an inclusion proof bound to that transition. A conflicting transition spending the same state cannot receive a valid proof against the same append-only history.

The inclusion proof is then added to the token and sent to the Payee who can verify with different levels of trust assumptions, that the token and proof is valid. At that point only the Payee can execute a valid transaction to further spend the token.

The token can be sent through any channel: email, SNS, messaging app, NFC etc.

**More Technical Description**

Suppose the payer A has a token T and wants to send it to the payee B. Let's first examine the steps needed in the online payment case and then review the offline cases. In all cases, the fact that A owns the token is denoted by the token’s “owner predicate” attribute (the “locking script” in Bitcoin terminology) being “the next transition of this token must be signed by A” (where A is identified by their public key).

In case of simple online payment, the transfer of T from A to B happens in the following steps:

- A requests transfer of T to B from their wallet.

- A’s wallet creates a state transition that replaces the current owner predicate with “the next transition must be signed by B” and signs the transition with its private key.

- A’s wallet registers the state identifier and transition commitment with the aggregation layer. It receives an inclusion proof and a Unicity Certificate authenticating the relevant root. These show that this spend is recorded in the certified history and that a conflicting spend cannot occupy the same state identifier.

- A’s wallet appends the signed transition and the inclusion proof to the token’s history and sends the whole package to B’s wallet.

- B’s wallet checks the token type and mint authorization, every required transition and spending condition, value conservation, and the proofs and certificates against its authenticated trust base. It accepts the token only if those checks pass and B controls the resulting spending condition.

**Low-latency transfers**

<img src="pic/faq-image6.png" alt="Unicity protocol illustration" />

In the low-latency path described in the whitepaper, the payer sends the token and signed transfer to the recipient, who submits the registration request. The service confirms that the state has not been spent and that the request is scheduled for recording. The recipient can use this early response to act before the certification round completes, under the application’s early-acceptance assumptions.

A non-inclusion proof alone is a statement about absence at a particular state, not final settlement. The certified inclusion proof follows, normally in approximately one to two seconds, and is required before the received token is treated as spendable. Applications must distinguish early acceptance from certified finality.

## Walk me through an offline transaction

Here is the actual user experience for an offline payment: [https://youtu.be/ufpySNMCpsU](https://youtu.be/ufpySNMCpsU)

Offline verification and offline creation of a payment are different. A recipient can verify an already certified token without contacting the network. Creating a new transfer while both parties are offline requires additional conditions; the two approaches below rely on trusted hardware or advance locking for a known recipient. They are not the default online protocol.

The first protocol is based on certified hardware. The additional condition in this protocol is that the payers in offline transactions have such hardware and the payees in offline transactions trust the hardware to operate correctly (even though the payer who controls the device is incentivized to tamper with it). If the recipient of such an offline payment also has a certified hardware wallet, they can issue further offline payments with the received tokens without needing to go online. In case a device is breached, the protocol allows identifying the malfunctioning device (and thus also its owner/operator) when a sequence of offline transactions is eventually posted online by the final recipient.

The second approach uses advance preparation rather than special hardware. Before going offline, the payer locks tokens for a known recipient and a deadline. The recipient must go online and register a valid claim before that deadline; if no claim is made in time, the payer can regain control. Offline receipt alone does not remove that time limit.

**Certified hardware**

The first protocol is based on certified hardware. The starting point is once more that the token’s owner predicate is “the next transition must be signed by A”, but with the additional provision that the private key of A is managed by a specifically designed signing module and is not directly accessible by the user. A digitally signed certificate on the public key (issued by a trusted authority) confirms that the corresponding private key is managed this way. The transfer then happens in the following steps:

- A requests transfer of T to B from their wallet.

- A’s wallet creates a state transition that replaces the current owner predicate with “the next transition must be signed by B” and has the signing module sign the transition.

- The module keeps a cryptographic summary of the source states of all transitions that it has ever signed and checks that the state (T owned by A) is not among them. If the state has already been spent previously, the module refuses to sign the new transition. If the state is not previously spent, the module signs the transition and adds the state to its cryptographic summary. (Essentially, the module is a mini-validator just for the subset of transitions initiated by A.)

- A’s wallet appends the signed transition and the certificate on the public key to the token’s history and sends the whole package to B’s wallet.

- B’s wallet validates the chain of transitions from the token’s creation to its current state. Each transition must be signed by the previous owner and accompanied by either an online inclusion proof or a certificate of the signing module.

- In this case, a chain of offline transitions may continue either indefinitely or up to some limit defined by the risk management policy of the signing modules (indicated in the corresponding certificates).

- Eventually some final payee X will be online. Then X’s wallet can post all the offline transitions to online validators and replace the certificates of the signing modules with the inclusion proofs received from the validators.

See a detailed description of the offline payments model here

[Unicity_Offline.pdf](https://drive.google.com/file/d/1eY3sYs_wpGehqzau-7M04mTU8TpaR_Bv/view?usp=sharing)

The second protocol does not assume special hardware, the double-spending check is performed by the recipient. The additional condition in this protocol is that the payer needs to take extra steps while still online to prepare for the offline transactions.

The steps are as follows:

<img src="pic/faq-image1.png" alt="Unicity protocol illustration" />

- Before going offline, A instructs their wallet to lock some amounts of tokens for some specified recipients for some time period.

- To prepare for possible offline payment of token T to B, A’s wallet creates, signs, and posts to validators a transition that changes the owner predicate of the token to “if the next transition is posted before deadline D, it must be signed by B; otherwise it must be signed by A”. A’s wallet then appends the transition and its inclusion proof to the token’s history locally in the wallet’s own storage. (It is important for the security in this case that when a transition is posted to the validators, the token’s new state is represented by a hash value and the state itself does not become public.)

- If A orders their wallet to execute the payment, the wallet sends the whole package to B’s wallet. B’s wallet then has to go online before the deadline D and can execute any valid transitions (including taking unconditional ownership of the token by replacing its owner predicate with “the next transition must be signed by B”).

- If the payment does not take place, A just needs to refrain from sending the token to B. After the deadline D passes, control of the token reverts back to A (the next transition has to be signed by A again).

Note that in both scenarios, the transitions initially executed offline will eventually be registered online and the token states will no longer need to contain any special conditions.

## How does an AI agent pay for a service?

Consider an AI research assistant buying a result from a paid data API. It uses a wallet and the State Transition SDK to make a payment. The settlement protocol is independent of the AI framework and also supports ordinary software clients.

First, the assistant selects a service and agrees the price and payment asset within the spending policy set by its operator. The application controls what it is allowed to buy and which services it may use. A supported bridged stablecoin can provide a familiar unit of account.

Next, its wallet creates a transfer to the service and obtains the inclusion proof and Unicity Certificate. The assistant then includes the certified token with its web request. Certification happens before the request is sent; the service does not have to wait for a new consensus round after receiving it.

The service verifies the token’s type, value, recipient, history and proofs against its authenticated trust base. If the payment meets the agreed terms, it returns the result. Verification runs locally in the request handler, without a separate payment facilitator.

This model supports per-request payments for APIs, data feeds and compute. Aggregation subscriptions make settlement costs predictable without an individual network charge for each transfer, while recipients verify payments themselves. Application charges and any bridge or external-chain fees still apply.

The proof establishes that the payment is valid and has not been double-spent. It does not establish that the AI chose a useful service, that its reasoning was correct, or that the returned data is true. Budget enforcement, sandboxing and service-quality checks remain application and runtime responsibilities. The whitepaper describes Unicity’s AI security and runtime stack separately from the settlement protocol.

## What are the biggest security threats and how are you dealing with them?

Important risks include loss of keys or token data, incorrect token verification, unsafe application predicates, unavailable infrastructure, and failures in consensus or external bridges. Wallets must reject unknown token types and invalid proofs, enforce bounded verification work, and preserve recoverable backups. The infrastructure uses append-only consistency proofs and BFT certification; the PoS design adds bonded stake, accountable double-signing and protected validator handoffs. These mechanisms do not remove the need for a live quorum, available data or correct implementations.

## How to implement the major primitives in traditional blockchains?

A predicate is a rule that evaluates to true or false for a proposed token transfer. A signature predicate, for example, checks that the transfer was signed by an authorized key. Wallets and application software supply the required inputs and verify the result. Token types define additional rules, including issuance policy and value conservation.

Transfers - described above.

**NFTs:** an issuer defines a token type and its issuance rules, then mints tokens carrying the required authorization and content commitments. Recipients verify those rules and each token’s proofs. Tokens and content can be stored off-chain, but a metadata field declaring a maximum supply is not sufficient to enforce that limit.

**SWAP**: generic multiple token exchange protocol where all participants either swap with each other all the tokens or no token participating in the swap event changes their owner. This protocol is implemented by the type of predicate called “escrow” that encodes specific token unlock conditions, where the other party unlocks the escrow predicate and claims the token if all the tokens participating in the swap event have been committed to the escrow predicates and other case-specific conditions have been satisfied. Otherwise, if at least one of the swapping conditions has not been satisfied, every token owner can reclaim their tokens back (no swap happens).

**Order books:** applications can discover and match orders, while token conditions and proofs govern settlement. For a single shared matching queue that requires ordered updates, the whitepaper points to the enshrined EVM partition. Independent bilateral trades can settle through atomic swaps. An order-matching service does not become trustworthy merely by being called an agent.

**DEX / AMM:** the current design includes autonomous pools represented by tokens containing reserves, outstanding shares and a record of consumed inputs. Anyone can propose a transition, but recipients accept it only if it satisfies the pool’s fixed rules and conserves value. Independent pools can operate in parallel; trades within a single pool still contend for its current state. Wallets and trading applications construct and submit these operations.

**Lend/Borrow:** bilateral lending can lock collateral under agreed release conditions. Application software coordinates the offer, repayment and any required proofs. The token rules specify when collateral may be released; any external price or default information needs an explicitly defined source and trust model.

**Staking / yield applications:** application-specific predicates can define deposits, rewards and withdrawal conditions. These are separate from protocol security staking, whose contracts run on the enshrined EVM partition in the PoS design. Reward rates, distribution parameters and any delegation support should not be assumed before they are announced.

**Identity / Reputation**: similar to ENS, in Unicity we have so-called nametag tokens that are addressable self-authenticated data structures encoded within Unicity tokens and are mapping arbitrary names into app-specific values (like addresses, personal data, etc.). Unicity assures that once someone has claimed a specific name (minted the nametag token), it will never be possible to claim the same name by someone else again. Nametags are not public and are stored locally by the nametag owner or any interested party. The reputation system may be implemented since the token can store app-specific data that can be modified (authorization as usual by means of the state predicate). In particular, we can store some reputation information certified by the respective reputation protocols.

**DAOs:** voting and treasury rules can use programmable tokens, multi-signature predicates or shared contracts on the enshrined EVM partition. Applications provide the interface and coordinate proposals. Participants verify the applicable rules and authorization rather than relying on an AI model to enforce them.

**Bridges:** a token’s issuance rules can require proof of backing locked on another chain, and a certified burn can authorize redemption. Security depends on the source chain, the vault and verifier, and the chosen finality mechanism. A bridge using a signing committee introduces additional trust.

**Oracles:** external data providers can sign information that token rules consume. A signature proves who attested to the data, not that it is true. The application must specify which sources it trusts and how it handles disputed or unavailable inputs.

**Application software:** wallets and services use the SDK to store tokens, construct transfers, exchange proofs and validate incoming payments. AI agents can call those same interfaces to act on a user’s behalf. Token predicates, type rules and cryptographic proofs provide the settlement guarantees.

## Does Unicity have transaction fees? How is the system sustained?

The current access model uses aggregation-gateway subscriptions denominated in stable currency. Subscribers can submit state transitions without an individual network charge for each transfer.

Gateway revenue is shared among aggregator operators to fund capacity. Adding shards expands capacity without requiring a block-space auction for peer-to-peer transfers. Subscription prices and service limits depend on the provider.

The enshrined EVM partition charges gas in the native currency because shared contract execution consumes a contended resource. Protocol validator incentives are part of the tokenomics being revised; previous reward shares and emission figures should not be treated as current.

The architecture makes the marginal cost of an additional registration low, but this FAQ does not specify a universal per-transaction price. Application, bridge and external-chain charges may also apply.

## How do I start a transaction with someone else?

A wallet needs the intended recipient’s spending condition, usually derived from a public key or address. An application can resolve a contact name, phone number or email to that information, so users need not handle technical addresses directly. An open predicate lets anyone spend a token and should not be mistaken for exclusive ownership.

We have designed a name tag mechanism that allows a user’s name (or other identifier that makes business sense) to be resolved to their technical wallet address.

If you’re both online, physical distance does not matter. Your wallet can use any suitable communication mechanism to send the updated token to the recipient’s wallet. For offline payments, you indeed need to establish some point-to-point link between your wallets.

Please use AgentSphere [https://sphere.unicity.network/](https://sphere.unicity.network/) for payments on Unicity.

## How can Unicity be so efficient?

Unicity separates transaction execution, uniqueness recording and consensus certification. Each layer handles only the information needed for its role.

Transactions are validated only by their recipients—the most interested parties. There is no need for a shared global state, since each incoming transaction carries all the context required for validation.

The aggregation layer records compact spent-state entries and proves that updates preserve earlier entries. It does not execute every application’s logic. Proving this limited statement can be batched across many registrations.

The BFT Core verifies shard consistency proofs and certifies roots, with work proportional to the shards that advance rather than to their transaction counts. Recursive aggregation can combine historical consistency proofs into a compact audit proof. That proves the integrity of the recorded history; availability and a unique live certification tip still depend on consensus.

The consequence is that the transaction processing path is much shortened and there are far less validators performing redundant verification than traditional blockchains. See the Figures below.

<img src="pic/faq-image4.png" alt="Unicity protocol illustration" />

Figure: Transaction flow of a “traditional” blockchain

<img src="pic/faq-image2.png" alt="Unicity protocol illustration" />

Figure: Transaction flow in Unicity

## What is the total supply and tokenomics plan?

The tokenomics are being revised. Previous initial-circulation, inflation and release-schedule figures should not be treated as current. The team is aiming to publish updated tokenomics in Q1 2027; incoming investors may also affect the final structure.

XP participation will be rewarded, but the XP-to-token ratio is still undecided. The community update does not establish a fixed conversion rate or reward schedule.

## What is TGE, when is it planned, and how will tokens be transferred? Will there be KYC?

TGE means Token Generation Event. The current target is Q2 2027, allowing more time to build product revenue, traction and community engagement. Token distribution and claim mechanics, including any KYC requirements, are not confirmed in the latest community update. Follow official announcements for the final requirements and process.

## How will the network be secured after TGE?

The current architecture uses BFT consensus with Proof of Stake for validator selection. Validators bond collateral, votes are weighted by stake, and objective double-signing evidence can trigger slashing. TGE and activation of authoritative PoS are separate milestones: the rollout design allows an initial authorized validator set until the complete PoS mechanism is validated. Staking rewards and other economic parameters remain subject to the updated tokenomics.

## What is one ALPHA equivalent to at TGE?

The ALPHA conversion rate has not been finalized. The team says the details will be worked out with early participants. Previous conversion ratios are superseded; follow the official community channels for the registration process and agreed terms.

## How will the native currency be transferred and traded?

The current design supports the native currency on the enshrined EVM partition and an equivalent, backed token in the peer-to-peer execution layer. A vault locks native currency for that token, and a certified burn permits redemption. Once backed, the token can be transferred directly between wallets or used in applications under its validation rules. Moving between the two representations does not increase native supply.

Exchange and application support depend on their integrations. The architecture does not imply that a particular venue has listed the token or that a trading date has been confirmed.

## When CEX?

No centralized-exchange listing date is confirmed in the latest community update. The current TGE target is Q2 2027. Follow official announcements for any confirmed exchange support and trading arrangements.

## Unicity AOS: Agent Runtime and Applications

### What is Unicity AOS, and how does it relate to Astrid?

Unicity AOS gives AI agents a shared environment for tools, data and services, with explicit permissions and an audit trail. Community Edition packages the command-line tools, Command Center, integrations and capsules into one open-source installation.

Astrid is the runtime inside AOS. It runs capsules, checks permissions, routes messages and meters resources. Model providers, memory and agent workflows live in replaceable components above that runtime. You can change how your agent works while keeping the same permission system. See the [product and runtime architecture](https://aos.unicity.ai/developers/architecture/).

### What is a capsule, and why does it matter?

A capsule is an installable WebAssembly component with a manifest describing its interfaces and requested permissions. It can provide a tool, a model connection, memory, a frontend or part of an agent workflow. Astrid runs it in a sandbox and checks its access to host resources.

This makes capabilities reusable building blocks: a new connector can serve several agents, and a model provider can be replaced without rebuilding the whole application. Each component has an explicit contract and a limited scope of access. The [capsule anatomy guide](https://aos.unicity.ai/developers/capsule-anatomy/) shows how the pieces fit together.

### How does AOS keep agent actions under control?

AOS enforces permissions in the runtime. A capsule can request access to a particular directory or API, but its manifest cannot grant that access to itself. The runtime checks the caller’s identity and granted capabilities when it uses protected resources. Separate principals give agents their own environments; the operator controls provisioning and approvals.

The practical benefit is narrower access: a document-processing tool can read its input folder without receiving permission to read every file on your machine. Prompts cannot create new permissions. These controls limit what an agent can do through AOS; they do not guarantee that its answers or decisions are correct. See [manifest and capabilities](https://aos.unicity.ai/developers/manifest/).

### What is an Oracle? Can I keep using my existing AI agent?

An AOS Oracle connects an existing coding agent to AOS. The current integrations cover Claude Code, Codex and Grok Build. They give the host a named AOS identity and access to selected services through MCP, so you can keep your familiar agent interface and add AOS capabilities behind it.

Here, Oracle means a host integration. The blockchain data oracles discussed elsewhere in this FAQ serve a different purpose. The integration applies AOS controls to actions routed through AOS; it does not automatically sandbox every native tool in the connected host. See the [Oracle integrations](https://github.com/unicity-aos/oracles).

### How do I get started with AOS?

Install Community Edition using the official installer, then initialize it and check its status:

```sh
curl --proto '=https' --tlsv1.2 -fsSL https://aos.unicity.ai/install.sh | sh
export PATH="$HOME/.aos/bin:$PATH"
aos init
aos status
```

The installer brings in AOS, its matched Astrid runtime and the Community Edition capsules. Select the supported host integration you want, start that host and follow its setup prompts. Use `aos doctor` if something needs attention. The [getting-started guide](https://aos.unicity.ai/developers/get-started/) and [CE README](https://github.com/unicity-aos/aos-ce) cover platform requirements and installation details.

### How do I build my first application, and what does Forge do?

Start with a small useful capability, such as a tool that searches an approved folder of project notes. Ask your connected agent to use Forge to inspect the available services and build the missing piece. Forge supplies capsule-authoring guidance, scaffolding, interface discovery and manifest validation.

Your agent can write the capsule in Rust with the Astrid SDK, declare the required permissions, test the behavior and build an installable package with aos capsule build. Check both a successful request and an attempt to access a forbidden path before activation. You can then compose the capsule with existing model, memory and frontend components. Generated code receives permissions through the normal AOS controls. See the [Forge workflow](https://github.com/unicity-aos/aos-ce/blob/main/docs/meta-harness.md) and [build-and-package guide](https://aos.unicity.ai/developers/build-package/).

### Can I inspect what my agents did? How does Unicity Audit fit in?

Astrid produces local runtime audit records for enforcement and diagnostics. They help operators investigate actions and permission decisions. Unicity Audit adds a separate route to durable evidence backed by the Unicity blockchain.

An integration must explicitly anchor eligible records and return the corresponding proof. Local logging alone does not put an event on-chain. With anchoring in place, a verifier can check the recorded evidence without relying solely on the AOS service’s account of it. This is useful when agent activity needs to be reviewed across organizational boundaries. See [host integrations and Unicity Audit](https://aos.unicity.ai/developers/integrations/).

### Why use WebAssembly capsules instead of Linux containers?

AOS isolates individual capabilities inside a shared runtime. A capsule packages compiled WebAssembly code and a permission manifest, without needing a separate Linux container image, Linux userspace or OS process for each capsule. Agents can reuse common services while keeping their identities, data and permissions separate.

This architecture targets faster starts, a smaller memory footprint and higher agent density than deploying a separate containerized application stack for each agent. It makes fine-grained isolation practical for small tools and connectors, with fewer environments to provision and maintain. The savings concern runtime and deployment overhead; model inference still has its own compute cost.

Containers remain useful for existing native software, and AOS also uses OS sandboxing for native subprocesses. See the [AOS architecture overview](https://aos.unicity.ai/how-it-works/) and [Astrid runtime](https://github.com/astrid-runtime/astrid).

### How does the Unicity Network strengthen AOS security?

Unicity integration adds independently verifiable evidence to the controls enforced on the machine. Astrid restricts access through capabilities and sandboxing, and records activity in signed, hash-linked audit chains. Unicity Audit can anchor eligible records to the Unicity Network, giving a verifier an external reference against which to check the evidence.

Once an anchoring proof has been issued, changing the committed record makes it fail verification against that proof. This helps customers, service providers and auditors check the same evidence without depending solely on the operator’s current logs. An integration can commit digests after privacy filtering, so verification need not require publishing private prompts or business data.

Anchoring must be explicitly integrated and completed; a local audit entry alone is not blockchain-backed evidence. The proof protects the integrity of the committed record, while runtime controls govern access and application checks establish whether the recorded action was appropriate. See [Unicity Audit integration](https://aos.unicity.ai/developers/integrations/).

### How does AOS compare with Hermes Agent?

Hermes is a complete assistant with persistent memory, reusable skills, scheduled tasks, messaging integrations and a learning loop that helps it retain useful experience. It also offers command approvals and several execution backends, including containers.

AOS focuses on the environment in which agents and their capabilities run. Its distinctive combination is isolated WebAssembly capsules, explicit runtime permissions, shared services for connected hosts and Forge for building new capabilities. Choose AOS when you want to compose and extend the agent’s tools and execution environment while retaining control over each component’s access. See the [Hermes documentation](https://hermes-agent.nousresearch.com/docs) and [AOS architecture](https://aos.unicity.ai/developers/architecture/).

### How does AOS compare with OpenClaw?

OpenClaw centers on a self-hosted gateway that connects messaging apps to AI agents. Its strengths include channel integrations, sessions, automation and an extensible assistant experience. It has its own access controls, tool policies and sandboxing options.

AOS centers on reusable capabilities with permissions enforced by Astrid. A team can connect its coding hosts to AOS services, add a narrowly scoped capsule and inspect the resulting activity. The distinction is the component model: AOS makes tools, providers and agent workflows composable within the same runtime permission system. See the [OpenClaw overview](https://docs.openclaw.ai/), its [security documentation](https://docs.openclaw.ai/gateway/security) and [AOS capsule guide](https://aos.unicity.ai/developers/capsules/).

### How does AOS compare with NVIDIA OpenShell?

NVIDIA OpenShell runs agents in sandboxed environments with filesystem, network, process and credential controls. It is designed to constrain existing agent workloads and supports containerized environments.

AOS combines execution controls with an application component system. Its WebAssembly capsules package individual capabilities with declared interfaces and permissions; Oracle integrations connect coding hosts, and Forge helps build extensions. Both enforce controls outside the model. AOS is especially relevant when you want to build and share the capabilities themselves, with permissions checked at the capsule and runtime boundary. See the [OpenShell overview](https://docs.nvidia.com/openshell/latest/about/overview) and [AOS developer guide](https://aos.unicity.ai/developers/).

## What are the official links / socials?

- Protocol Website: [https://unicity.network/](https://unicity.network/)

- AOS Website: [https://aos.unicity.ai/](https://aos.unicity.ai/)

- GitHub:

  - [https://github.com/unicitynetwork](https://github.com/unicitynetwork)

  - [https://github.com/unicity-sphere](https://github.com/unicity-sphere)

- AgentSphere: [https://sphere.unicity.network/](https://sphere.unicity.network/)

- X: [https://x.com/unicity_labs](https://x.com/unicity_labs)

- Discord: [https://discord.gg/8VxMhVA3](https://discord.gg/8VxMhVA3)

- YouTube: [https://www.youtube.com/@unicity-labs](https://www.youtube.com/@unicity-labs)

## Where can I read more about Unicity?

- Whitepaper: [https://github.com/unicitynetwork/whitepaper/releases/download/latest/Unicity.pdf](https://github.com/unicitynetwork/whitepaper/releases/download/latest/Unicity.pdf)

- Yellowpaper: [https://github.com/unicitynetwork/unicity-yellowpaper-tex/releases/download/latest/unicity-yellowpaper.pdf](https://github.com/unicitynetwork/unicity-yellowpaper-tex/releases/download/latest/unicity-yellowpaper.pdf)
