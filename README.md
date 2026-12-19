# AutoWiki independent release signer

This repository contains only the fail-closed signing workflow for AutoWiki.

The candidate application and all evidence remain in the private application repository. A signing run must be triggered from that repository, reviewed in this repository protected autowiki-release environment, and must never accept a self-review from the workflow actor.
