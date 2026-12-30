<img align="right" width="172" src="../images/sphere.svg" alt="Kosmos Global">

# Kosmos Global

**Open-source developer tools and open-core software.**

We build tools that help developers inspect binaries, analyze code, and clean up systems.

<br clear="right">

### Background
Started as standalone utilities for binary analysis and device cleanup, and grew into a single organization to keep open-source developer tools and open-core products separated. Maintained by [@d1koot](https://github.com).

### Structure
Every repository in this organization belongs to one of two tracks (filterable by GitHub topics):

* **`kospace` (Open Source):** On-demand developer utilities, static analysis pipelines, and system cleanup tools (Python, C/C++).
* **`flintry` (Open Core):** Purpose-built software designed to solve specific problems better rather than cloning existing tools (TypeScript, C#, Web). Open core with proprietary modules where required.

### Standards
* **Versioning & Commits:** Semantic Versioning (`vX.Y.Z`) and [Conventional Commits](https://conventionalcommits.org).
* **Security:** Strict CSP headers on web endpoints and isolated execution for untrusted binary inputs.
* **Licensing:** Legacy libraries and CLI tools use **MIT**; web infrastructure and newer standalone software use **GNU GPLv3** where copyleft is required.
* **Releases:** Nothing is tagged as stable until it runs end-to-end without manual workarounds.

### Links
* **Portal:** [kosmos.day](https://kosmos.day)
* **Repositories:** [github.com](https://github.com/globalkosmos)
* **Legal & Contact:** [Privacy](https://privacy.kosmos.day) · [Terms](https://terms.kosmos.day) · `support@kosmos.day`
