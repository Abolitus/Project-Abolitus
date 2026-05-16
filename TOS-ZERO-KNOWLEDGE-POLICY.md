# Terms of Service & Zero-Knowledge Policy

This document describes the intended service model for Abolitus.

It is written to make the trust boundary explicit:

- the browser is the readable workspace,
- the backend stores encrypted blobs and minimal operational metadata,
- and the service is not designed to inspect your plaintext chat content.

## 1. Zero-Knowledge Service Model

Abolitus is designed as a zero-knowledge encrypted continuity system.

For the Abolitus backend, the intended behavior is:

- no plaintext chat storage,
- no provider key custody,
- no readable creative workspace in remote storage,
- and no ordinary server-side inspection of user-generated text.

Cloud Sync exists to move encrypted state, not to turn the backend into a readable transcript archive.

## 2. What the Server May Store

The backend may store or process only the minimum information needed to operate the service, such as:

- encrypted blobs,
- sync-slot or object identifiers,
- ownership proofs,
- entitlement state,
- payment metadata,
- and limited operational diagnostics.

The backend is not intended to store readable conversation content as part of normal sync behavior.

## 3. What the Server Must Not Rely On

The service model does not rely on the backend seeing:

- plaintext chats,
- prompt assembly internals,
- user provider keys,
- local retrieval memory,
- or vault keys.

If the backend cannot read your content, it also cannot act as a content moderator for that content.

## 4. Third-Party Provider Boundary

If you choose a cloud model provider, that provider receives the prompt content directly from your browser.

That is a separate trust boundary from the Abolitus backend.

In practice:

- Abolitus does not sit in the middle of ordinary provider traffic,
- provider selection is a user choice,
- and provider terms, retention policies, and moderation behavior belong to the provider you selected.

Users are responsible for understanding the route they choose.

## 5. User Responsibility for Content

You are solely responsible for the content you create, store, sync, transmit, or submit through the Service and through any third-party provider you choose to use with the Service.

That means you are responsible for:

- the legality of the content you generate,
- the rights you have to the content you upload or store,
- the consequences of what you share with others,
- and compliance with the laws and rules that apply to you.

Abolitus does not claim authorship over your generated content.

## 6. Acceptable Use

You agree not to use Abolitus for unlawful, abusive, or infrastructure-harming activity.

Examples include:

- violating applicable law,
- attempting unauthorized access,
- abusing provider routes or payment systems,
- distributing malware or credential theft material,
- or deliberately using the Service to harm other people or their systems.

This list is not exhaustive.

## 7. Data Retention and Backups

Abolitus is not a recovery service for content you fail to back up.

If you choose local-only workflows, you are responsible for your own exports and device safety.

If you choose Cloud Sync, the service is intended to preserve encrypted continuity, not to give the operator a readable backup copy of your workspace.

## 8. No Warranty

The Service is provided on an as-is and as-available basis.

No guarantee is made that:

- every provider route will always work,
- every device will always stay in sync,
- every local model will remain available,
- or every user workflow will behave identically after migration.

Privacy architecture reduces trust in the backend, but it does not eliminate device risk, provider risk, or user error.

## 9. Limitation of Liability

To the maximum extent permitted by law, Abolitus and its operators are not responsible for losses caused by:

- user-generated content,
- third-party provider behavior,
- device compromise,
- lost recovery material,
- failed backups,
- or misuse of the Service.

The user is responsible for how the Service is used and for the consequences of that use.

## 10. Changes to the Service and Policy

The Service may change over time.

That includes changes to:

- features,
- supported routes,
- sync behavior,
- security requirements,
- billing flows,
- and policy text.

If you continue using the Service after a change, you are accepting the updated behavior and policy.

## 11. Practical Security Summary

The operating rule is simple:

- keep plaintext in the browser,
- encrypt before upload,
- store only encrypted blobs on the backend,
- and keep provider credentials local to the device.

That is the zero-knowledge promise of the product.

## 12. Acceptance

By using Abolitus, you acknowledge that:

- the Service is designed as a zero-knowledge encrypted workspace,
- the backend is not intended to inspect your plaintext creative content,
- third-party providers are separate services with their own policies,
- and you are responsible for the content you generate and the way you use the Service.

## Related Reading

- [Security Model](SECURITY-MODEL.md)
- [Feature Overview](FEATURES-OVERVIEW.md)
- [Setup Guide](SETUP-GUIDE.md)
