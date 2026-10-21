# Sphere Wallet User Manual

## What Sphere does

Sphere combines a Unicity wallet with direct messaging, group conversations and connections to applications. You can manage assets, receive and send payments, identify contacts by @nametag, and approve requests from connected applications.

Open the official [Sphere application](https://sphere.unicity.network/). Confirm the website address before entering recovery information. Keep the browser and application up to date.

## Create a wallet

Choose the option to create a wallet and follow onboarding. Sphere generates a recovery phrase, asks you to confirm it, and offers password protection and a downloadable recovery backup. Follow any identity, nametag or access-plan steps shown by the deployment.

Write down the recovery phrase and store it somewhere private and recoverable. Anyone with the phrase can derive the wallet's keys. Do not send it to support, an AI assistant, a website requesting payment, or another wallet user.

Keep the recovery backup as well. The current backup filename is `sphere-wallet-recovery.json`. Backup-file encryption is optional: a file exported without an encryption password contains sensitive recovery material in plaintext. A wallet unlock password and a backup encryption password serve different purposes; do not assume setting one automatically protects every exported file.

## Restore an existing wallet

Choose the restore or import option during onboarding. The current application supports recovery-phrase entry and supported text or JSON wallet backups, including encrypted backups when you supply their password. Bitcoin Core `.dat` wallet files are not supported.

For a password-protected backup, first enter the password that decrypts that file. Follow the separate prompt to protect the restored wallet on this device. If a wallet already exists locally, read the replacement or erase prompt carefully and preserve its recovery information before proceeding.

The recovery phrase restores the wallet identity and keys. In the current Sphere architecture, token inventory and payment recovery also depend on the wallet service. Restore the correct identity on the correct network and allow the service connection to complete. A missing balance is not a reason to repeat a previous payment or create a new wallet.

Older imported wallets may lack a recovery phrase. Use the backup options available for that wallet and retain the original supported backup.

## Protect, lock and back up the wallet

Open **Settings → Security** to set or change the wallet password and configure automatic locking. When password protection is enabled, use **Lock Wallet** when leaving the device. Unlocking requires the wallet password.

Use **Backup Wallet** in Settings to inspect the available recovery and export options. Protected wallets require password confirmation before sensitive recovery information is shown or exported. If you encrypt an exported backup, keep its password separately from the file.

Locking protects access on the current device. It does not reverse a payment, revoke a copied recovery phrase or replace a backup. Before logging out, clearing browser storage or replacing a wallet, check that you have usable recovery information.

## Select the correct network

Open **Settings → Network** and choose among the networks available in your deployment. The current source distinguishes test networks, including `testnet2`, from mainnet. Mainnet availability can be restricted by deployment configuration.

Test tokens are for testing and should not be described as real deposits or redeemable assets. Your identity can remain the same across networks, but balances, token inventory and service state are separate. Switching the network does not move assets between networks or bridge them.

Agree on the network before sending or receiving. Resolving an @nametag does not prove that the recipient has selected the same network. If an application asks to switch networks, check that the requested network is appropriate for the operation.

## Receive a payment

Share your @nametag or the supported Unicity chain public key for the wallet you intend to use. **My Public Keys** in Settings exposes the wallet's public identities; use the chain public key for payments, not a messaging key. Supported chain public keys are compressed hexadecimal keys beginning with `02` or `03`.

Ask the sender to use the same network. Wait for the incoming asset to appear in your balance or transaction activity. An @nametag is a convenient way to resolve the recipient identity; it does not change the payment's validation rules.

`DIRECT://` identifiers are used for account identification in integrations such as Quests. They are not supported payment recipients in the current Sphere SDK. If you receive an invalid-recipient error for one, request the recipient's @nametag or chain public key.

## Send a payment

1. Open **Send** and select the asset you want to transfer.
2. Enter the recipient's @nametag or supported chain public key.
3. Enter the amount and any optional memo.
4. Review the recipient, asset, amount and selected network on the confirmation screen.
5. Confirm once and follow the resulting status in the wallet's activity or pending-transfer indicator.

Use the wallet's recipient validation and review screen to catch mistakes. A valid public key does not establish that it belongs to the intended person. If the wallet warns about a possible duplicate payment, inspect the earlier transfer before confirming another one.

The current payment path uses the wallet API for durable transfer processing and delivery. Nostr provides messaging and nametag resolution; a messaging-relay connection is not the payment transport.

## Understand pending transfers and delivery

A payment can be certified before delivery to the recipient has completed. **Sent — delivery pending** means that settlement has succeeded and the system is still completing delivery. Do not send the amount again to fix this status.

Some interruptions leave the final outcome temporarily uncertain. Sphere keeps transfer checkpoints and resumes the same transfer rather than treating every retry as a new payment. Keep or reopen the wallet, restore connectivity, and inspect the pending-transfer indicator and activity. Allow recovery to finish.

If a transfer remains unresolved, record the transfer identifier, selected network and displayed status for support. Do not include recovery phrases, private keys or passwords. A temporary error, stale balance or delayed recipient display is not sufficient evidence that no payment occurred.

## View balances, assets and activity

The wallet displays assets held by the current account on the selected network. Open an asset or activity item to inspect the details available in the application. Supported non-fungible assets may also expose metadata or associated content.

Asset names, symbols, images and displayed prices do not by themselves establish issuer legitimacy or redemption rights. Check the asset identity and provenance before treating an unfamiliar token as a known currency.

If balances appear incomplete, first check the network and wallet identity, then the wallet-service connection and pending transfers. Avoid clearing local data as an initial troubleshooting step.

## Get test tokens and use the test Swap screen

On supported test networks, **Top Up → Get test tokens** mints test assets into the wallet. This is a testing facility, not a way to obtain real mainnet funds. The current application disables this self-mint flow on mainnet.

The current **Swap** screen also uses a test-token minting flow and is restricted to supported test networks and eligible assets. It should not be described as a production exchange or a guaranteed market conversion for bridged or issuer-restricted assets.

Choose the source asset, destination asset and amount, then review the displayed result before proceeding. If the screen reports a stopped or partially completed swap, inspect the payment outcome instead of starting another swap. The outgoing leg may already have completed.

## Bridge assets when the module is available

Deployments that enable the bridge module offer **Bring assets in** and **Send assets out**. Supported chains, assets and routes come from the current bridge configuration; use the options displayed by the application.

For an inbound transfer, select the source network and asset, connect the required external wallet, and follow the approval and lock steps. After the source-chain transaction is accepted, the bridge flow completes issuance of the corresponding Unicity asset. Keep the transaction identifier until completion.

If an inbound flow is interrupted after locking, use its pending or resume flow. Where available, locate the existing lock by transaction identifier. Do not lock the same amount again merely because the page was closed or the final balance has not appeared yet.

For an outbound transfer, select an eligible bridged asset, destination chain and destination address. Review the quoted fees and receive amount before confirming. The flow burns or consumes the Unicity representation and requests release on the destination chain. Some older assets or vault versions may not be eligible for the current route.

Bridging can involve external-chain fees, confirmations and bridge-service availability. The UI may disable a route when its required service is unavailable. Network switching is not bridging, and a bridge transfer should not be assumed to be instantaneous or free.

## Send messages and join groups

Sphere supports direct conversations and group messaging. Start a conversation with a contact or nametag using the messaging interface. Use invitations and the available public or private group controls to join or manage groups.

The messaging stack uses Nostr, including NIP-17 direct messages and NIP-29 groups. Group access settings and direct-message encryption are different mechanisms; do not assume every group has the same confidentiality as a private direct message.

A chat message is not proof that a payment settled. Confirm transfers in wallet activity. Never share recovery information through chat, even with an account claiming to provide support.

## Connect Sphere to applications

An application can request a Sphere connection through a popup or embedded interface. Review the site's origin, requested permissions, network and any signing or payment request shown by Sphere. Approve only the operations you intend to perform.

Open **Settings → Connected Sites** to inspect approved sites and revoke access. This screen also provides controls for network-switch prompts you previously muted. Revoking a connection prevents future use of that approval; it does not reverse completed transactions.

Some integrations use `unicity-connect://` links to open an application through Sphere. Check the destination and approval details before continuing. A deep link is an entry point to an application, not a reason to bypass confirmation.

## Access plans and charges

If your deployment offers subscriptions, inspect **Settings → Subscription** for the current plans, quotas and availability. Plan catalogs can change, and some options may not yet be purchasable.

The protocol's gateway-subscription model does not imply that every product operation is free. External-chain transactions, bridging and application services can have separate charges. Use the current quote or plan terms displayed for the operation.

## Storage and recovery model

Current Sphere uses wallet-api for token inventory, durable payment intents and delivery. Spending keys remain on the user's device. Availability and recovery of the wallet's token inventory depend on the wallet service as well as access to the correct keys.

Older instructions describing IPFS synchronization, a cloud-sync icon, Nostr payment delivery or payments to DIRECT:// addresses do not describe the current implementation. Do not use those instructions to diagnose missing funds or configure recovery.

## Troubleshooting

- **A balance is missing:** check wallet identity, selected network, wallet-service connectivity and pending transfers before changing local storage.
- **A recipient is rejected:** use an @nametag or compressed chain public key; check for extra spaces and confirm the network with the recipient.
- **A transfer is pending or delivery is delayed:** let the existing transfer recover and inspect its status. Do not create a replacement payment until the earlier outcome is established.
- **An encrypted backup will not open:** use the password chosen for that backup file. It may differ from the current wallet unlock password.
- **Top Up or Swap is unavailable:** these self-mint flows are restricted to supported test networks; not every asset is eligible.
- **A bridge operation stalls:** preserve its transaction identifiers and use the existing pending operation's resume path. Check the external-chain transaction and service status before repeating any action.
- **A feature is absent:** check the deployed version and configuration. A feature present in source code or protocol papers may not be enabled in your wallet.

## Source references

- [Sphere application source, ccda10c](https://github.com/unicity-sphere/sphere/tree/ccda10c): onboarding, settings, payment screens, network restrictions, connected sites and the optional bridge module.
- [Sphere SDK source and README, ebd0b63](https://github.com/unicity-sphere/sphere-sdk/tree/ebd0b63): wallet-api payment architecture, delivery recovery, supported recipients, identity and messaging.
- [Network capabilities](https://github.com/unicity-sphere/sphere/blob/ccda10c/src/config/networkCapabilities.ts): test-money and self-mint restrictions.
- [Recovery backup generation](https://github.com/unicity-sphere/sphere/blob/ccda10c/src/components/wallet/onboarding/hooks/buildWalletBackup.ts): backup contents and optional encryption.
