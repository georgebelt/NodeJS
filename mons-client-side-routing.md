# Mons Client Side Page Routing

## 1. Purpose

Campaign Manager in Ads Console is implemented as several independent Mons applications, each responsible for distinct sets of routes. This structure aligns well with Mons' goals around independent ownership, clear routing boundaries, and decoupled deployments. Within each Mons application, client-side routing is used to provide fast transitions without reloading the page.

However, when navigating between routes owned by different Mons applications, Mons always performs a full page assembly: fetching trim fragments, fetching the target application's body fragment, injecting all CSS/JS assets, and returning a complete document. This behavior is correct under Mons' contract, but for products like Campaign Manager, where multiple Mons apps form a single perceived experience, it introduces significant navigation costs:

* The trim is reconstructed, causing visible re-rendering.
* All client application state is lost.
* Bundles reinitialize and caches reset.
* Navigation latency is noticeably higher.

These effects make the product feel segmented, even though users perceive it as one unified application. Application teams are therefore seeking mechanisms that allow SPA-style transitions across Mons app boundaries. However, we still want to check with the Mons team to see if this could be natively supported in Mons.

This document begins a conversation between Mons, UCM (owner of Campaign Manager in Ads Console), and Pantheon (Ads Console frontend architecture) to:

1. Establish a shared understanding of how Mons composes pages today.
2. Articulate what capabilities application teams need to enable SPA-like navigation across Mons applications.
3. Review the existing platform options, including the iframe-based Single Page Iframe Layout.
4. Explore potential paths within Mons to support partial document updates, persistent trim, or view-level composition.

This is an exploratory conversation. The goal is not to finalize a solution, but to determine what is feasible at the platform layer and what must be owned by site owner or application teams if no Mons support exists.

## 2. Current State

### 2.1 Mons Architecture and Responsibilities

Mons defines the server-side page assembly model for Ads Console properties:

* Mons applications return only a body HTML fragment and metadata describing CSS/JS assets.
* MonsControlPlane fetches the trim fragments (header/footer) for the route.
* MonsControlPlane injects all script and stylesheet tags derived from metadata headers.
* A complete HTML document is constructed for every navigation.

This deterministic assembly model provides consistency and branding guarantees but does not differentiate between in-app navigation and cross-app navigation. Every navigation is treated as a full-document request.

### Route-Level Configuration

Each route is statically defined as either:

* a route that returns trim (full page), or
* a route that returns no trim (API or MFE endpoints).

Mons does not have a notion of "persistent trim" or "partial document updates" within the routing model. Trim behavior is purely determined by the selected route's configuration at request time.

### 2.2 Mons Asset Delivery Protocol

Mons applications declare their assets via response headers rather than embedding script/link tags directly in the fragment. Mons uses this metadata to:

* Assemble asset bundles into the final document.
* Manage caching behavior.
* Control asset ordering and dependency resolution.

This protocol is the mechanism that would be extended if Mons were to support "remote view assets" that could be delivered without assembling a full page.

### 2.3 Mons Single Page Iframe Layout (Beta)

Mons provides a beta feature called Single Page Iframe Layout, intended to improve perceived performance in multi-page navigations when trim reloads are undesirable. The documentation states:

* The parent page renders once and contains the trim and a single iframe.
* The child page (iframe) loads the Mons application.
* Navigations update only the iframe's content, leaving the trim persistent.

This design creates two separate documents, isolating application code from the trim.

## 3. Requirements for SPA-Style Navigation Across Mons Apps

The following requirements are collected from UCM teams and reflect the technical needs to achieve SPA-level navigation across multiple Mons applications.

### 3.1 Functional Requirements

* **Persistent Trim / Shell**: SPA-style navigations must allow the trim (header/footer) to persist across Mons routes without full document reconstruction.
* **Partial View Updates**: Applications must be able to fetch and render only the body content for a route without requiring Mons to assemble an entire HTML document.
* **Application Body & Trim Coordination**: The application body must be able to send state or behavioral signals to trim.
* **SPA Navigation Intent**: Client navigation must be able to intercept transitions and indicate whether a route should use SPA-style behavior or fall back to a full page load.
* **Mixed Navigation Modes**: Mons must allow both SPA-style transitions and full-page loads to coexist.
* **Optional Prefetching**: Applications should be able to prefetch assets or view fragments for upcoming navigations without triggering a full page refresh.

### 3.2 Non-Functional Requirements

* **Framework Agnosticism**: Mons must remain independent of specific frontend frameworks while exposing neutral platform primitives.
* **Isolation and Safety**: Any SPA mechanism must preserve clear boundaries between trim and applications, avoiding reliance on implicit global side effects.
* **Independent Deployability**: All Mons applications must continue to deploy independently without centralizing routing or bundling responsibilities.

## 4. Potential Path Forward

This section explores four potential approaches to achieving SPA-style navigation across Mons applications. Each approach represents a different balance of platform support, implementation complexity, and application team control.

### 4.1 Approach 1 — Mons-Native SPA Support Using the iframe-Based Solution

**Description**

Mons renders the trim in the top-level document and mounts the application body inside an iframe whose `src` changes on navigation. This avoids reloading the trim and preserves isolation among Mons apps.

**Strengths**

* Extends an existing offer from Mons that other sites could benefit from.
* Framework-neutral and fully compliant with current Mons design principles.
* Allows independent deployments of Mons apps.
* Provides clear isolation boundaries between trim and application content.

**Limitations**

* Trim cannot be influenced directly by iframe content without ad hoc message passing.
* Difficult to adopt frontend framework-provided SPA support (e.g., React Router's asset prefetching on hovers, loading states, offscreen rendering, etc.).
* Adoption is currently low, and maturity is unclear.
* Limited ability to share state or coordinate UI between trim and iframe content.

**Open Questions**

* Can Mons formalize an application–trim communication protocol for navigation, loading states, and global UI?
* Can prefetching or predictive loading be supported within iframe boundaries?
* What is the long-term roadmap for this feature from the Mons team?
* How will error handling and fallback behavior work when iframe navigation fails?

### 4.2 Approach 2 — Mons-Native SPA Protocol without iframe

**Description**

Mons evolves beyond the iframe model and introduces a first-class remote view contract that allows the client to fetch partial page bodies and associated assets without reloading the trim. Mons remains framework-neutral and provides:

* A route registry for "remote view" endpoints
* A way for apps to indicate which routes return full pages vs view fragments
* Headers for declaring remote assets
* A navigation intent signal to trigger SPA vs full reload

**Strengths**

* SPA behavior without iframe limitations.
* Maintains Mons' framework neutrality.
* Enables modern navigation patterns (prefetching, lazy loads, progressive rendering).
* Direct communication between trim and application body without message passing overhead.
* Better integration with modern frontend frameworks and their built-in SPA capabilities.

**Limitations**

* Requires significant design and engineering investment from Mons.
* Complex to ensure isolation, caching, asset versioning, and fallback behavior.
* Must define a new protocol that works across all sites and frameworks.
* Needs careful integration with current Mons routing semantics.
* May require breaking changes or migration paths for existing Mons applications.

**Open Questions**

* What is the exact format of remote views (HTML fragment? JSON? JS module)?
* How will Mons expose asset metadata for prefetching?
* How to define navigation intent APIs without dictating framework behavior?
* What is the migration path for existing Mons applications?
* How will error boundaries and fallback mechanisms work?
* What is the timeline and resource commitment from Mons for this approach?

### 4.3 Approach 3 — Mons Provides the Protocol; Ads Console (as Site Owner) Provides the SPA Runtime

**Description**

Mons provides only the remote view protocol (as outlined in Approach 2), while Ads Console takes responsibility for:

* Implementing the client-side router (React Router, Vue Router, etc.)
* Handling history, transitions, prefetch, and progressive rendering
* Orchestrating remote view injection into the DOM
* Providing a shared shell runtime across Ads Console apps

This allows UCM and other Ads Console apps to use React Router features (`<Link>`, `<Suspense>`, `<Offscreen>`, module federation) while Mons remains framework-agnostic.

**Strengths**

* Clean separation of concerns:
    * Mons = routing metadata + remote view endpoint
    * Ads Console = client runtime + SPA behavior
* All benefits of modern React Router and Module Federation.
* Supports UCM's 2026 strategy without waiting for Mons to redesign its runtime.
* Faster time-to-market since Ads Console can implement independently.
* Full control over SPA behavior and user experience.

**Limitations**

* Requires Ads Console to maintain a shared SPA runtime across all pages.
* Increased complexity on the Ads Console side (router manifest, mapping Mons routes to SPA routes).
* Must avoid drift between Mons routing configuration and client runtime routing.
* Browser history ownership must be clearly defined.
* Ads Console becomes responsible for edge cases, error handling, and fallback behavior.
* Potential duplication of routing logic between Mons and Ads Console.

**Open Questions**

* How will Ads Console obtain a route manifest from Mons for SPA navigation?
* How will the shell decide when to load remote views vs full reload?
* How will Module Federation integrate with Mons remote view asset headers?
* How are prefetching rules communicated between Mons and the shell?
* How do non-React or legacy apps fit into the future-state?
* What is the maintenance burden and long-term sustainability of this approach?

### 4.4 Approach 4 — Mons Completely Out-of-Path; Ads Console Provides a Shared SPA Runtime via Injected Asset Bundle

**Description**

Mons remains unchanged. Ads Console injects a shared React-based router runtime bundle into every page via the header/footer trim. This bundle intercepts navigation events across the site and performs:

* SPA routing
* Dynamic asset fetching & remote module loading
* State sharing across surfaces

Mons continues to render full pages, but the client runtime overrides navigation and loads new content inline.

**Strengths**

* Fastest path to SPA-like behavior across Mons apps without dependency on Mons roadmap.
* Provides full SPA experience for all Ads Console apps.
* No changes required to Mons platform or existing applications.
* Complete control over navigation behavior and user experience.
* Can leverage existing React Router ecosystem and tooling.

**Limitations**

* Additional layer to manage routing outside of Mons.
* Potential for conflicts between Mons routing and client-side routing.
* Must handle edge cases where client routing fails and fallback to full page load is needed.
* Increased bundle size and complexity in the trim.
* Risk of divergence between Mons routing configuration and client-side routing logic.
* May require careful coordination to ensure SEO, accessibility, and browser history work correctly.

**Open Questions**

* How will the client runtime discover available routes and their configurations?
* What happens when client-side navigation fails or encounters an error?
* How will this interact with browser back/forward buttons and deep linking?
* What is the performance impact of injecting and initializing the router runtime on every page?
* How will this approach scale as more routes and applications are added?
* What is the long-term maintenance strategy for keeping routing logic synchronized?

## 5. Next Steps

To move forward, we recommend:

1. **Technical Deep Dive**: Schedule a technical discussion with the Mons team to understand their current roadmap and constraints.
2. **Prototype Evaluation**: Build small prototypes of Approaches 3 and 4 to validate feasibility and measure performance improvements.
3. **Stakeholder Alignment**: Present these options to UCM and Pantheon leadership to align on priorities and resource allocation.
4. **Decision Framework**: Establish criteria for evaluating approaches (e.g., time-to-market, long-term maintainability, platform alignment, user experience impact).

The goal is to reach a decision within the next quarter that balances immediate needs with long-term platform health and maintainability.
