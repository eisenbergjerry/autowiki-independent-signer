# AutoWiki independent release signer

This public repository contains only a fail-closed signing workflow for AutoWiki.

The candidate application and all evidence remain in the private application repository. A dispatch creates a hash-bound grant payload and a GitHub artifact attestation on a GitHub-hosted runner. Consumers must verify the attestation against this repository and this exact workflow identity before considering the grant. This repository does not contain chat data, candidate binaries, or private credentials.

The workflow is an identity and provenance service. It does not decide whether a candidate should be released. The independent review decision remains a separate prerequisite.
