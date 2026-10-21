# Unicity AOS and Astrid

## What Unicity AOS provides

Unicity AOS gives AI agents a common environment for tools, data and services. It brings permissions, isolation, resource controls and audit records into the runtime, so applications can share services without giving every agent unrestricted access to the machine.

Community Edition packages the command-line tools, Command Center, integrations and capsules into an open-source installation. Models, memory and workflows are replaceable components. Developers can change an agent's reasoning or interface while retaining the same controls over its actions.

## AOS and Astrid

Astrid is the runtime inside AOS. It executes capsules, checks permissions, routes messages and meters resources. AOS is the broader product environment that makes the runtime usable for building and operating agent applications. The names refer to different layers of the same stack, not competing products. See the [architecture](https://aos.unicity.ai/developers/architecture/).

## Capsules: reusable application components

A capsule is an installable WebAssembly component with a manifest describing its interfaces and requested permissions. A capsule can provide a tool, a model connection, memory, a frontend or part of a workflow. Applications compose these components instead of rebuilding every integration and security boundary themselves.

Astrid runs capsules in a sandbox. Host resources are exposed through runtime interfaces, so installing code does not automatically grant it filesystem, network or credential access. The manifest makes requested access reviewable. See [capsule anatomy](https://aos.unicity.ai/developers/capsule-anatomy/) and [manifests](https://aos.unicity.ai/developers/manifest/).

## Security: control over agent actions

AOS separates what a model proposes from what the runtime permits. Scoped capabilities govern access to resources; identities distinguish who is acting; resource limits constrain execution; and audit records provide evidence of activity and permission decisions. An application should grant only the access needed for its task.

WebAssembly isolation provides a boundary around capsule code. Native subprocesses require a different boundary, and Astrid also uses operating-system sandboxing for that purpose. These controls reduce the consequences of an erroneous or manipulated agent, but an authorized operation can still be harmful if an application grants excessive permissions.

## Efficiency: small components in a shared runtime

A WebAssembly capsule packages compiled code and its manifest without requiring a separate Linux container image, Linux userspace or operating-system process for each capsule. Multiple agents can reuse services inside a common runtime while maintaining separate identities and permissions.

This makes fine-grained isolation practical for small tools and connectors, and targets faster starts, less memory overhead and higher agent density than deploying a separate containerized application stack for each agent. It also reduces the number of environments operators must provision and maintain.

The advantage concerns execution and deployment overhead. It does not eliminate model inference costs or establish a universal speedup over every container configuration. Workload-specific measurements are needed for numerical comparisons. Existing native software can still benefit from containers or OS sandboxing. See [how AOS works](https://aos.unicity.ai/how-it-works/).

## Oracles: connect an existing AI agent

An AOS Oracle adapts an external agent harness to AOS. Integrations let developers use an existing agent while connecting it to AOS tools and services, rather than requiring a particular model or reasoning loop. The term Oracle here does not mean a blockchain price feed.

The integration boundary matters: AOS governs operations routed through its interfaces. An external harness's own native tools do not automatically acquire the same controls simply because the harness has an AOS connection. See the [Oracle integrations](https://github.com/unicity-aos/oracles) and [meta-harness documentation](https://github.com/unicity-aos/aos-ce/blob/main/docs/meta-harness.md).

## Forge: build an application from capsules

Forge helps developers turn an application specification into connected capsules. A useful first application has one clear task, a small set of tools and explicit permissions. Developers can run it, inspect its behavior, and refine individual components without replacing the whole runtime.

Generated application code and manifests still need review and testing. Begin with the [developer getting-started guide](https://aos.unicity.ai/developers/get-started/) and the current [Community Edition README](https://github.com/unicity-aos/aos-ce).

## Unicity Network integration and verifiable audit evidence

Astrid records activity in signed, hash-linked local audit chains. Unicity Audit adds an integration for anchoring eligible records to the Unicity Network and returning a verification proof. Once that commitment is anchored, a verifier can detect changes to the committed record without relying solely on the operator's current logs.

This is useful when customers, service providers or auditors need to check the same evidence across organizational boundaries. An integration can commit digests after privacy filtering, allowing evidence to be checked without publishing private prompts or business data.

Anchoring must be explicitly integrated and completed; a local log entry alone is not blockchain-backed evidence. The proof establishes integrity of the committed record. Runtime controls govern access, and application checks determine whether an action or external claim was appropriate. See [Unicity Audit and host integrations](https://aos.unicity.ai/developers/integrations/).

## Payments and settlement

Agent applications can integrate Unicity wallets and payment services to pay for tools, data or other services. Unicity provides verifiable settlement; AOS provides the execution environment and access controls around the agent performing the task.

Payment integration is an application responsibility. Installing AOS does not automatically create a funded wallet, enforce a business budget or guarantee the quality of a purchased service. A payment proof establishes settlement validity, not the truth of a model's reasoning.

## How AOS fits alongside other agent systems

AOS focuses on a reusable runtime for agent applications, with permissions and audit mechanisms shared across components. The public FAQ discusses three useful comparisons:

- Hermes Agent focuses on an agent's working experience and persistent behavior. AOS focuses on the execution environment and controls into which agent workflows can be integrated.
- OpenClaw provides an assistant and integrations for interacting with it. AOS emphasizes composing applications from capsules under common runtime controls.
- NVIDIA OpenShell focuses on sandboxing agent execution. AOS also provides a component and application model built around Astrid and WebAssembly capsules, alongside its security controls.

These are differences in scope, not blanket performance or security rankings. For a concrete deployment, compare the current integrations, workload requirements and permission boundaries. The [public FAQ's AOS section](https://docs.google.com/document/d/1cQ2Zom5zfk5HXj0fRlysYDarj245fIqO4sPfDYPCcTc/) provides the sourced product comparisons.
