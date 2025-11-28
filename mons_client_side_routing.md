# Mons Client-Side Page Routing

## 1. Purpose

Campaign Manager in Ads Console is implemented as several independent Mons applications, each responsible for distinct sets of routes. This structure aligns well with Mons' goals around independent ownership, clear routing boundaries, and decoupled deployments. Within each Mons application, client-side routing is used to provide fast transitions without reloading the page.

However, when navigating between routes owned by different Mons applications, Mons always performs a full page assembly: fetching trim fragments, fetching the target application's body fragment, injecting all CSS/JS assets, and returning a complete document. This behavior is correct under Mons' contract, but for products like Campaign Manager—where multiple Mons apps form a single perceived experience—it introduces significant navigation costs:

- The trim is reconstructed, causing visible re-rendering.
- All client application state is lost.
- Bundles reinitialize and caches reset.
- Navigation latency is noticeably higher.

These effects make the product feel segmented, even though users perceive it as one unified application. Application teams are therefore seeking mechanisms that allow SPA-style transitions across Mons app boundaries. We want to collaborate with the Mons team to determine whether this capability could be natively supported.

**This document initiates a conversation between Mons, UCM (owner of Campaign Manager in Ads Console), and Pantheon (Ads Console frontend architecture) to:**

1. Establish a shared understanding of how Mons composes pages today.
2. Articulate what capabilities application teams need to enable SPA-like navigation across Mons applications.
3. Review existing platform options, including the iframe-based Single Page Iframe Layout.
4. Explore potential paths within Mons to support partial document updates, persistent trim, or view-level composition.

> **Note:** This is an exploratory conversation. The goal is not to finalize a solution, but to determine what is feasible at the platform layer and what must be owned by site owners or application teams if no Mons support exists.

---

## 2. Current State

### 2.1 Mons Architecture and Responsibilities

Mons defines the server-side page assembly model for Ads Console properties:

- Mons applications return only a body HTML fragment and metadata describing CSS/JS assets.
- MonsControlPlane fetches the trim fragments (header/footer) for the route.
- MonsControlPlane injects all script and stylesheet tags derived from metadata headers.
- A complete HTML document is constructed for every navigation.

This deterministic assembly model provides consistency and branding guarantees but does not differentiate between in-app navigation and cross-app navigation. Every navigation is treated as a full-document request.

#### Route-Level Configuration

Each route is statically defined as either:

- A route that returns trim (full page), or
- A route that returns no trim (API or MFE endpoints).

Mons does not have a notion of "persistent trim" or "partial document updates" within the routing model. Trim behavior is purely determined by the selected route's configuration at request time.

### 2.2 Mons Asset Delivery Protocol

Mons applications declare their assets via response headers rather than embedding script/link tags directly in the fragment. Mons uses this metadata to:

- Assemble asset bundles into the final document.
- Manage caching behavior.
- Control asset ordering and dependency resolution.

This protocol is the mechanism that would be extended if Mons were to support "remote view assets" that could be delivered without assembling a full page.

### 2.3 Mons Single Page Iframe Layout (Beta)

Mons provides a beta feature called **Single Page Iframe Layout**, intended to improve perceived performance in multi-page navigations when trim reloads are undesirable. The documentation states:

- The parent page renders once and contains the trim and a single iframe.
- The child page (iframe) loads the Mons application.
- Navigations update only the iframe's content, leaving the trim persistent.

This design creates two separate documents, isolating application code from the trim.

---

## 3. Requirements for SPA-Style Navigation Across Mons Apps

The following requirements are collected from UCM teams and reflect the technical needs to achieve SPA-level navigation across multiple Mons applications.

### 3.1 Functional Requirements

| Requirement | Description |
|-------------|-------------|
| **Persistent Trim / Shell** | SPA-style navigations must allow the trim (header/footer) to persist across Mons routes without full document reconstruction. |
| **Partial View Updates** | Applications must be able to fetch and render only the body content for a route without requiring Mons to assemble an entire HTML document. |
| **Application Body & Trim Coordination** | The application body must be able to send state or behavioral signals to trim (e.g., loading indicators, navigation state). |
| **SPA Navigation Intent** | Client navigation must be able to intercept transitions and indicate whether a route should use SPA-style behavior or fall back to a full page load. |
| **Mixed Navigation Modes** | Mons must allow both SPA-style transitions and full-page loads to coexist within the same site. |
| **Optional Prefetching** | Applications should be able to prefetch assets or view fragments for upcoming navigations without triggering a full page refresh. |

### 3.2 Non-Functional Requirements

| Requirement | Description |
|-------------|-------------|
| **Framework Agnosticism** | Mons must remain independent of specific frontend frameworks while exposing neutral platform primitives. |
| **Isolation and Safety** | Any SPA mechanism must preserve clear boundaries between trim and applications, avoiding reliance on implicit global side effects. |
| **Independent Deployability** | All Mons applications must continue to deploy independently without centralizing routing or bundling responsibilities. |

---

## 4. Potential Paths Forward

This section outlines four approaches, ranging from leveraging existing Mons capabilities to building a fully independent solution. Each approach represents a different trade-off between platform investment, adoption complexity, and feature richness.

### 4.1 Approach 1: Mons-Native SPA via Iframe (Existing Beta)

#### Description

Leverage the existing **Single Page Iframe Layout** feature. Mons renders the trim in the top-level document and mounts the application body inside an iframe whose `src` changes on navigation. This avoids reloading the trim and preserves isolation among Mons apps.

#### Strengths

- **Builds on existing infrastructure:** Extends an existing Mons feature that other sites could also benefit from.
- **Framework-neutral:** Fully compliant with current Mons design principles; no framework lock-in.
- **Preserves independent deployments:** Mons apps remain decoupled and independently deployable.
- **Strong isolation:** iframe boundary provides natural security and state isolation.

#### Limitations

- **Limited trim–app communication:** Trim cannot be influenced directly by iframe content without explicit message passing (e.g., `postMessage`).
- **Constrained framework features:** Difficult to leverage modern React capabilities such as asset prefetching on hover, `<Suspense>`, offscreen rendering, and streaming.
- **Uncertain maturity:** Adoption is currently low, and the feature's production readiness is unclear.
- **Performance overhead:** iframe context switching and message serialization add latency for coordination tasks.

#### Open Questions

1. Can Mons formalize an application–trim communication protocol for navigation events, loading states, and global UI updates?
2. Can prefetching or predictive loading be supported within or across iframe boundaries?
3. What is the long-term roadmap and investment level for this feature from the Mons team?
4. What are the known limitations or bugs in the current beta implementation?

---

### 4.2 Approach 2: Mons-Native SPA Protocol (New Platform Capability)

#### Description

Mons evolves beyond the iframe model and introduces a **first-class remote view contract** that allows the client to fetch partial page bodies and associated assets without reloading the trim. Mons remains framework-neutral and provides:

- A route registry for "remote view" endpoints that return fragments rather than full pages.
- A mechanism for apps to declare which routes support partial rendering.
- Response headers for declaring remote assets (JS/CSS) associated with a view.
- A navigation intent signal for clients to request SPA-style vs. full-page behavior.

#### Strengths

- **True SPA behavior:** No iframe limitations; full DOM access and framework integration.
- **Maintains framework neutrality:** Mons provides primitives, not implementation.
- **Enables modern patterns:** Unlocks prefetching, lazy loading, streaming, and progressive enhancement.
- **Ecosystem benefit:** All Mons-based sites could leverage this capability.

#### Limitations

- **Significant platform investment:** Requires substantial design and engineering effort from the Mons team.
- **Complex contract design:** Must ensure isolation, caching correctness, asset versioning, and graceful fallback.
- **New protocol risk:** Defining a protocol that works across all sites and frameworks is non-trivial.
- **Migration complexity:** Existing apps would need to opt in and potentially refactor route configurations.

#### Open Questions

1. What is the format of remote views: HTML fragment, JSON payload, or JS module?
2. How will Mons expose asset metadata for prefetching without triggering execution?
3. How should navigation intent APIs be designed to remain framework-agnostic?
4. How will remote views interact with existing Mons caching and CDN strategies?
5. What is the expected timeline and prioritization from the Mons team?

---

### 4.3 Approach 3: Mons Provides Protocol; Ads Console Provides SPA Runtime

#### Description

A **hybrid model** where Mons provides only the remote view protocol (as described in Approach 2), while **Ads Console takes responsibility** for the client-side runtime:

- **Mons provides:** Remote view endpoints, asset metadata headers, route registry.
- **Ads Console provides:** Client-side router implementation (e.g., React Router), history management, transitions, prefetch orchestration, progressive rendering, and a shared shell runtime across Ads Console apps.

This allows UCM and other Ads Console apps to use modern React Router features (`<Link>`, `<Suspense>`, lazy loading, Module Federation) while Mons remains framework-agnostic.

#### Strengths

- **Clean separation of concerns:**
  - Mons = routing metadata + remote view endpoints (platform primitive)
  - Ads Console = client runtime + SPA behavior (site-specific implementation)
- **Full framework capabilities:** Access to React Router, Module Federation, and future React features.
- **Faster time-to-value:** UCM can pursue its 2026 strategy without waiting for Mons to build a complete runtime.
- **Site-specific optimization:** Ads Console can tailor behavior to its specific needs.

#### Limitations

- **Ads Console operational burden:** Requires maintaining a shared SPA runtime across all Ads Console pages.
- **Increased site complexity:** Router manifest management, Mons-to-SPA route mapping, and edge case handling.
- **Drift risk:** Mons routing configuration and client runtime routing must stay synchronized.
- **History ownership ambiguity:** Browser history management must be clearly owned by one layer.

#### Open Questions

1. How will Ads Console obtain a route manifest from Mons for SPA navigation decisions?
2. How will the shell determine when to load remote views vs. trigger full reloads?
3. How will Module Federation integrate with Mons remote view asset headers?
4. How are prefetching rules and priorities communicated between Mons and the shell?
5. How do non-React or legacy apps participate in this model?

---

### 4.4 Approach 4: Mons Out-of-Path; Ads Console Provides Full SPA Runtime

#### Description

**Mons remains unchanged.** Ads Console injects a shared React-based router runtime bundle into every page via the header/footer trim. This bundle intercepts navigation events across the site and performs:

- SPA routing via history interception.
- Dynamic asset fetching and remote module loading.
- State sharing across surfaces.
- Coordinated transitions and loading states.

Mons continues to render full pages on initial load and hard navigations, but the client runtime overrides subsequent navigations and loads new content inline.

#### Strengths

- **Fastest path to SPA behavior:** No dependency on Mons roadmap or timeline.
- **Full control:** Ads Console owns the entire navigation experience.
- **Immediate adoption:** Can be implemented incrementally without platform changes.
- **Full framework features:** Complete access to React ecosystem capabilities.

#### Limitations

- **Parallel routing layer:** Creates a secondary routing system that must shadow Mons routes.
- **Fallback complexity:** Must gracefully handle cases where SPA navigation fails or is unavailable.
- **Increased surface area:** More code to maintain, test, and debug outside of Mons.
- **Potential inconsistency:** Risk of divergence between Mons-rendered and SPA-rendered content.
- **SSR/SEO considerations:** Initial page loads still require Mons; SPA navigations may affect crawlability.

#### Open Questions

1. How will the runtime discover available routes and their asset requirements?
2. How will error boundaries and fallback-to-full-reload be handled?
3. How will this interact with Mons' asset caching and versioning strategies?
4. What is the long-term maintenance burden for this parallel routing layer?
5. How will analytics and observability distinguish between Mons and SPA navigations?

---

## 5. Comparison Summary

| Dimension | Approach 1 (Iframe) | Approach 2 (Mons SPA) | Approach 3 (Hybrid) | Approach 4 (Ads Console Only) |
|-----------|---------------------|----------------------|---------------------|------------------------------|
| **Mons Investment** | Low (extend existing) | High (new protocol) | Medium (protocol only) | None |
| **Ads Console Investment** | Low | Low | High | Very High |
| **Time to Value** | Short | Long | Medium | Short |
| **Framework Features** | Limited | Full | Full | Full |
| **Isolation Guarantees** | Strong (iframe) | Medium (protocol) | Medium (protocol) | Weak (runtime) |
| **Ecosystem Benefit** | All Mons sites | All Mons sites | Mons sites + Ads Console | Ads Console only |
| **Maintenance Burden** | Mons team | Mons team | Shared | Ads Console team |
| **Risk Level** | Low | High | Medium | Medium |

---

## 6. Recommended Next Steps

1. **Clarify Mons team's appetite and capacity** for investing in SPA-related capabilities (Approaches 1–3).

2. **Evaluate the iframe beta** (Approach 1) for UCM's use cases:
   - Conduct a proof-of-concept to assess real-world limitations.
   - Document gaps in trim–app communication and framework feature support.

3. **Define the minimum viable remote view protocol** (Approach 2/3):
   - Collaborate with Mons to determine the smallest useful primitive.
   - Identify which parts Mons must own vs. what Ads Console can build.

4. **Prototype Approach 4** as a contingency:
   - Validate feasibility of a pure client-side solution.
   - Understand the operational and maintenance implications.

5. **Establish success criteria** for SPA navigation:
   - Define measurable targets for navigation latency, state preservation, and user experience.
   - Agree on how to evaluate each approach against these criteria.

---

## 7. Appendix: Glossary

| Term | Definition |
|------|------------|
| **Mons** | Server-side page assembly platform for Ads Console properties. |
| **Trim** | Header and footer fragments that provide consistent branding and navigation across pages. |
| **MonsControlPlane** | The orchestration layer that assembles trim and body fragments into complete HTML documents. |
| **Remote View** | A hypothetical Mons capability to return partial page content without full document assembly. |
| **UCM** | Unified Campaign Manager team, owner of Campaign Manager in Ads Console. |
| **Pantheon** | Ads Console frontend architecture team. |
| **Module Federation** | Webpack feature enabling runtime sharing of code between independently deployed applications. |
