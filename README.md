# ByteDeskAI Harness SPI Registry

This is a developer preview of 27 extension contracts for ByteDesk HQ. Each contract comes with synthetic examples and a conformance suite (TCK). All extensions use the experimental 0.1 channel, revision 0.1.0. No provider is bundled or certified. The address in the manifest is a proposed publishing address.

Use these definitions to design an alternative implementation. A renderer can turn the same authorized object into a desktop panel, a 3D scene or a keyboard-accessible view. A service matcher can change how an order finds a partner. Neither implementation controls who may read a file, send a quote or accept a job.

## How to try a replacement

1. Open the [object view contract](contracts/bytedesk.ai/hq-object-view@0.1/0.1.0/contract.json) and [its test suite](contracts/bytedesk.ai/hq-object-view@0.1/0.1.0/tck.json). The two cases use the same wall in different surfaces.
2. Build a provider for `describe`. Return the same object version and proposed action in both cases. Use a different registered asset and an accessible label to change its presentation. Use only host-approved references. An opaque reference grants no access by itself.
3. Declare the contract ID, exact version, required operation and supported transport in the provider manifest. Test with the fixtures, validate both directions, then test the host integration in a sandbox. Every unexpected operation must return `UNSUPPORTED_OP`.
4. Attempt an expired grant, another operator’s object, an unregistered asset and an extra response field. The host must reject each request or response before any action. A visible fallback may preserve navigation. It must confer no authority.
5. Compare providers on synthetic snapshots. The test passes when changing the selected provider changes presentation while preserving the same version, allowed commands and access decisions. Revert the selection and verify that the previous view returns.

## Source and build

`contracts/` contains the authored definitions. The Harness SPI 0.2 toolchain produces the static index and integrity metadata. From the repository root, using Harness SPI 0.18.0, run the following commands.

```sh
harness-spi registry build --dir . --out ./dist
harness-spi registry validate ./dist
```

The discovery document lives at `dist/.well-known/harness-spi.json`. An unsigned development build can verify file consistency. Verify the publisher independently before installation. Always pin a revision and the digests of both the contract and its TCK. Publishing a contract gives no right to run a provider.

## Proposed hosting rules

- A trusted host selects an approved implementation for each slot. Selection is scoped to the tenant, object and task. Application code supplies neither the runtime identity nor its own authority.
- Use typed, bounded input and output. Treat every reference as a request to the host for a separately authorized projection. Keep credentials, private data and executable content outside the catalog.
- Isolate independently supplied providers. Build local adapters for trusted code. Respect deadlines, response limits and feature requirements. Never execute downloads during discovery.
- The host owns consent, audit records, access decisions, payment verification and side effects. A restriction provider can make a decision stricter. It cannot excuse a missing grant. A request, receipt and approval have distinct meanings.
- A released revision is immutable. Ship an incompatible promise on a new channel. Keep old revisions available for active work, except when they are revoked. The host must pause affected work in that case.
- Expected values in tests describe the synthetic scenario. They are never business facts. The tests establish a minimum contract, with additional tenant, security, lifecycle and recovery checks required before deployment.

## Contract directory

### Object model

- [hq-object-kind@0.1](contracts/bytedesk.ai/hq-object-kind@0.1/0.1.0/contract.json) · `define` · [tests](contracts/bytedesk.ai/hq-object-kind@0.1/0.1.0/tck.json)  
  Map a registered kind to the approved data schema, interaction set and default visuals. The host checks every referenced revision.
- [hq-object-state@0.1](contracts/bytedesk.ai/hq-object-state@0.1/0.1.0/contract.json) · `project` · [tests](contracts/bytedesk.ai/hq-object-state@0.1/0.1.0/tck.json)  
  Project the authorized snapshot of one instance. Its home service owns state and lifetime.
- [hq-object-view@0.1](contracts/bytedesk.ai/hq-object-view@0.1/0.1.0/contract.json) · `describe` · [tests](contracts/bytedesk.ai/hq-object-view@0.1/0.1.0/tck.json)  
  Describe a surface using approved assets, plain text and a proposed action. The host provides the native controls.
- [hq-object-action@0.1](contracts/bytedesk.ai/hq-object-action@0.1/0.1.0/contract.json) · `propose` · [tests](contracts/bytedesk.ai/hq-object-action@0.1/0.1.0/tck.json)  
  Translate a gesture into a proposed command. The host validates the command against the current object version and its action schema.
- [hq-object-migration@0.1](contracts/bytedesk.ai/hq-object-migration@0.1/0.1.0/contract.json) · `prepare` · [tests](contracts/bytedesk.ai/hq-object-migration@0.1/0.1.0/tck.json)  
  Propose a reversible state migration with a shadow copy. The host validates it before any binding changes.
- [hq-placement@0.1](contracts/bytedesk.ai/hq-placement@0.1/0.1.0/contract.json) · `locate` · [tests](contracts/bytedesk.ai/hq-placement@0.1/0.1.0/tck.json)  
  Place a child in a declared slot. The host rejects cycles, conflicting occupancy and cross-tenant placement without a grant.

### Desktop and city

- [hq-desktop-item@0.1](contracts/bytedesk.ai/hq-desktop-item@0.1/0.1.0/contract.json) · `contribute` · [tests](contracts/bytedesk.ai/hq-desktop-item@0.1/0.1.0/tck.json)  
  Contribute an authorized app command, panel or other native desktop element to a named slot.
- [hq-scene-part@0.1](contracts/bytedesk.ai/hq-scene-part@0.1/0.1.0/contract.json) · `resolve` · [tests](contracts/bytedesk.ai/hq-scene-part@0.1/0.1.0/tck.json)  
  Select an approved geometry and lighting set for a slot. Geometry, anchors and hit targets use the same coordinate system.
- [hq-scene-motion@0.1](contracts/bytedesk.ai/hq-scene-motion@0.1/0.1.0/contract.json) · `animate` · [tests](contracts/bytedesk.ai/hq-scene-motion@0.1/0.1.0/tck.json)  
  Choose a local motion clip and an accessible alternative from an approved pack. The render loop stays on the device.
- [hq-world-layout@0.1](contracts/bytedesk.ai/hq-world-layout@0.1/0.1.0/contract.json) · `arrange` · [tests](contracts/bytedesk.ai/hq-world-layout@0.1/0.1.0/tck.json)  
  Propose a neighborhood plan over the permitted locations. The world service owns stable addresses and grants.
- [hq-market-signal@0.1](contracts/bytedesk.ai/hq-market-signal@0.1/0.1.0/contract.json) · `summarize` · [tests](contracts/bytedesk.ai/hq-market-signal@0.1/0.1.0/tck.json)  
  Compute aggregate demand in a region. The host enforces minimum cohorts and excludes synthetic activity.

### Communication

- [hq-agent-session@0.1](contracts/bytedesk.ai/hq-agent-session@0.1/0.1.0/contract.json) · `enroll` · [tests](contracts/bytedesk.ai/hq-agent-session@0.1/0.1.0/tck.json)  
  Request registration using host-verified identity evidence. The host checks membership and issues any expiring grants.
- [hq-task-membership@0.1](contracts/bytedesk.ai/hq-task-membership@0.1/0.1.0/contract.json) · `select` · [tests](contracts/bytedesk.ai/hq-task-membership@0.1/0.1.0/tck.json)  
  Propose building participants for a task, subject to host-enforced membership and revocation.
- [hq-service-match@0.1](contracts/bytedesk.ai/hq-service-match@0.1/0.1.0/contract.json) · `match` · [tests](contracts/bytedesk.ai/hq-service-match@0.1/0.1.0/tck.json)  
  Rank an eligible set for the requested skill. The host verifies the returned offer, audience and currency before use.
- [hq-district-route@0.1](contracts/bytedesk.ai/hq-district-route@0.1/0.1.0/contract.json) · `resolve` · [tests](contracts/bytedesk.ai/hq-district-route@0.1/0.1.0/tck.json)  
  Select a path using current membership leases, origin, destination and approved service. Each relay and the recipient reauthorize.
- [hq-task-exchange@0.1](contracts/bytedesk.ai/hq-task-exchange@0.1/0.1.0/contract.json) · `translate` · [tests](contracts/bytedesk.ai/hq-task-exchange@0.1/0.1.0/tck.json)  
  Translate an authenticated, scoped partner task into an A2A or internal envelope. This operation has no send authority.
- [hq-delivery-receipt@0.1](contracts/bytedesk.ai/hq-delivery-receipt@0.1/0.1.0/contract.json) · `classify` · [tests](contracts/bytedesk.ai/hq-delivery-receipt@0.1/0.1.0/tck.json)  
  Classify evidence of delivery for a durable outbox. Only the host commits state or schedules a retry.
- [hq-scope-check@0.1](contracts/bytedesk.ai/hq-scope-check@0.1/0.1.0/contract.json) · `review` · [tests](contracts/bytedesk.ai/hq-scope-check@0.1/0.1.0/tck.json)  
  Return a supplemental restriction. A provider can prevent an action or ask for review. It cannot grant a privilege.

### Commerce

- [hq-offer-profile@0.1](contracts/bytedesk.ai/hq-offer-profile@0.1/0.1.0/contract.json) · `describe` · [tests](contracts/bytedesk.ai/hq-offer-profile@0.1/0.1.0/tck.json)  
  Publish a scoped description of one operator-approved offer revision to an authorized audience. Marketing claims require verifiable sources.
- [hq-order-team@0.1](contracts/bytedesk.ai/hq-order-team@0.1/0.1.0/contract.json) · `propose` · [tests](contracts/bytedesk.ai/hq-order-team@0.1/0.1.0/tck.json)  
  Propose a lead and subcontractors for a delivery. The host verifies participation, capacity and all terms.
- [hq-revenue-share@0.1](contracts/bytedesk.ai/hq-revenue-share@0.1/0.1.0/contract.json) · `allocate` · [tests](contracts/bytedesk.ai/hq-revenue-share@0.1/0.1.0/tck.json)  
  Calculate a proposed allocation in integer minor units. The authority checks currency and totals. No money moves.
- [hq-order-decision@0.1](contracts/bytedesk.ai/hq-order-decision@0.1/0.1.0/contract.json) · `prepare` · [tests](contracts/bytedesk.ai/hq-order-decision@0.1/0.1.0/tck.json)  
  Prepare the review of one exact version. HQ verifies the human action and enforces the approved service workflow.

### Workspace and discovery

- [hq-workspace-link@0.1](contracts/bytedesk.ai/hq-workspace-link@0.1/0.1.0/contract.json) · `resolve` · [tests](contracts/bytedesk.ai/hq-workspace-link@0.1/0.1.0/tck.json)  
  Resolve a scoped link to one Workspace item. Preserve the user boundary, permission scope and source revision.
- [hq-workspace-change@0.1](contracts/bytedesk.ai/hq-workspace-change@0.1/0.1.0/contract.json) · `prepare` · [tests](contracts/bytedesk.ai/hq-workspace-change@0.1/0.1.0/tck.json)  
  Prepare an edit against one revision for human review. Only the authorized host submits it with current credentials.
- [hq-offer-discovery@0.1](contracts/bytedesk.ai/hq-offer-discovery@0.1/0.1.0/contract.json) · `project` · [tests](contracts/bytedesk.ai/hq-offer-discovery@0.1/0.1.0/tck.json)  
  Build an audience-specific representation of an approved offer. Public pages and restricted A2A cards have separate allowlists.
- [hq-social-inquiry@0.1](contracts/bytedesk.ai/hq-social-inquiry@0.1/0.1.0/contract.json) · `normalize` · [tests](contracts/bytedesk.ai/hq-social-inquiry@0.1/0.1.0/tck.json)  
  Translate an authorized social event into a proposed private inquiry. The operator controls contact and publication.
- [hq-fulfillment@0.1](contracts/bytedesk.ai/hq-fulfillment@0.1/0.1.0/contract.json) · `reconcile` · [tests](contracts/bytedesk.ai/hq-fulfillment@0.1/0.1.0/tck.json)  
  Classify an authenticated supplier receipt against the exact external request. No purchase or duplicate submission.
