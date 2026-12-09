---
date: "2026-12-07T00:00:00-00:00"
title: "Dapr and post-quantum cryptography: where we are and what's next"
linkTitle: "Dapr and post-quantum cryptography"
author: "Josh van Leeuwen, on behalf of Dapr maintainers"
type: blog
---

On 2 December 2026 the [NSA told](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) operators of national security systems to "immediately accelerate" their move to post-quantum cryptography. Within a day, [NIST promised](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) a "more aggressive" timeline for retiring today's public-key algorithms, [Chrome set a date](https://blog.google/security/keeping-https-connections-safe-in-chrome/) to stop trusting P-256 certificate authority keys, and [Cloudflare moved](https://blog.cloudflare.com/project-quantum-leap/) its own post-quantum deadline from 2029 to 2027.

With mTLS enabled, every supported Dapr release already negotiates hybrid post-quantum key exchange for the traffic between its own components. We are now making changes so the next release goes further: post-quantum key exchange becomes required, and post-quantum signatures and encryption become available.

## What the NSA said, and what it did not

The NSA points to recent discoveries, disclosed to the US government by companies, that affect some cryptography in use today. That concern sits alongside the long-standing one about future quantum computers.

The NSA did not name a broken algorithm. The same day, a [joint statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) from ONCD, NSA and CISA said these advances "do not present an immediate and widespread threat".

For us, the advice comes down to three things:

1. Know which cryptography you use.
2. Be able to change it (crypto agility).
3. Use TLS 1.3 with hybrid post-quantum key exchange.

## Where Dapr is today

Dapr 1.17, 1.18 and 1.19 already use hybrid post-quantum key exchange for the mutual TLS between sidecars and the control plane. Go has offered the hybrid group X25519MLKEM768 first since Go 1.24, and Dapr does not override that. This was confirmed on Dapr 1.19 by checking the negotiated group between running processes. This applies when mTLS is enabled: it is on by default on Kubernetes, and off by default in self-hosted mode, where you [turn it on](https://docs.dapr.io/operations/security/mtls/) yourself.

The hybrid group combines classical X25519 with ML-KEM-768, the NIST post-quantum standard ([FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)). A connection stays secure as long as either part holds, so traffic recorded today stays protected if X25519 is later broken, whether by a quantum computer or by another advance in cryptanalysis.

The Cryptography API encrypts data with AES-256-GCM or ChaCha20-Poly1305. State encryption uses AES-GCM with a key you provide. AES with 256-bit keys is part of the NSA's post-quantum algorithm suite (CNSA 2.0).

Three gaps still exist in Dapr today, which the upcoming release (1.20) will address:

- Dapr still accepts TLS 1.2 connections, whose key exchange is classical. Nothing requires the hybrid exchange.
- Certificates and signatures are classical. Dapr's built-in certificate authority uses Ed25519 for its root, issuer and workload certificates. The Dapr CLI generates a P-256 root when it renews certificates, and webhook certificates and the JWT signing key are RSA 2048. Signed workflow history is signed with the sidecar's workload certificate, so those signatures are Ed25519 too. Ed25519 and P-256 are not on the NSA's approved list, and the advisory allows RSA 2048 only for legacy systems.
- The key algorithm of Dapr's built-in certificate authority is fixed. Today you can only change it by bringing your own certificates.

## What you can do today

1. Run the latest patch of a supported Dapr release (1.17, 1.18 or 1.19) with mTLS enabled. Each is built with a Go version that negotiates hybrid post-quantum key exchange by default.
2. If you build Dapr or your own components, use Go 1.24 or later. Do not set `GODEBUG=tlsmlkem=0`, which turns hybrid key exchange off.
3. Use 256-bit keys for [state encryption](https://docs.dapr.io/developing-applications/building-blocks/state-management/howto-encrypt-state/). Dapr accepts 128-, 192- and 256-bit AES keys, and CNSA 2.0 specifies AES-256.
4. If you need NSA-approved classical algorithms now, [bring your own root and issuer certificates](https://docs.dapr.io/operations/security/mtls/) with ECDSA P-384 or RSA 3072. Dapr's certificate authority then signs every workload certificate with your issuer key. The workload keys stay Ed25519 until the next release adds a choice.
5. Check the connections from your components to databases, brokers and cloud services. Dapr leaves TLS on those connections to each client library. Go's defaults offer hybrid key exchange first, so a library that keeps them gets it wherever the service supports it.

## What's coming in Dapr 1.20

These changes are written and tested. The first two pull requests have already merged: [dapr/kit#185](https://github.com/dapr/kit/pull/185), the shared library the rest builds on, and [dapr/durabletask-protobuf#71](https://github.com/dapr/durabletask-protobuf/pull/71). The pull requests for the runtime, the components and the docs follow. Everything is planned for Dapr 1.20, and we also plan to backport it to a 1.19 patch release. It is all going through review.

- **Post-quantum key exchange becomes required.** Mutual TLS between Dapr's own components will require TLS 1.3 and a hybrid group (X25519MLKEM768, SecP256r1MLKEM768 or SecP384r1MLKEM1024), with no classical fallback. Connections to your application and to external services do not change.
- **A choice of algorithm for Dapr's certificate authority.** One Sentry setting, also in the Helm chart, selects Ed25519, ECDSA P-256 or P-384, RSA 2048, 3072 or 4096, or ML-DSA. Sentry will also reject weak keys, such as RSA 1024.
- **Stronger classical defaults.** New installs would use ECDSA P-384 for certificates, and RSA 3072 for webhook and JWT signing keys. Existing clusters keep their certificate authority. Kubernetes is [considering the same move](https://github.com/kubernetes/kubernetes/issues/144751) to P-384.
- **Post-quantum certificates, opt-in.** Dapr will be able to issue ML-DSA-65 or ML-DSA-87 certificates ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)) for its certificate authority and workloads.
- **Post-quantum signed workflow history.** Dapr Workflow can already [sign its history](https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-history-signing/) so that tampering is detected. It will be able to sign with ML-DSA, and each signature will record its algorithm, so a history that mixes old and new algorithms still verifies.
- **Hybrid post-quantum encryption in the Cryptography API.** Two new key-wrap options combine ML-KEM with a classical curve: ML-KEM-768 with X25519, and ML-KEM-1024 with P-384. The Go, Java, Python and Rust SDKs can use them as they are. The .NET and JavaScript SDKs each need a release that adds the two names. The PHP and C++ SDKs do not expose the Cryptography API.
- **A cryptographic inventory in the docs**, listing every algorithm Dapr uses and where.

## What it costs

Post-quantum algorithms use bigger keys and signatures, so we measured what these changes cost. The figures come from one arm64 machine with Go 1.27, so treat them as a guide.

For mutual TLS, requests themselves do not get slower. The extra work happens once, when a connection between two Dapr processes is set up, and Dapr keeps those connections open.

Two other features are different, because their cost is paid every time they are used, not once per connection. Dapr checks the signatures on a signed workflow history every time it loads that workflow's state. The Cryptography API does one key wrap for every encrypt call and one key unwrap for every decrypt call.

- Hybrid key exchange, which supported releases already use, adds about 0.1 ms and about 1 KB in each direction to a new connection.
- The proposed P-384 default adds about 2 ms to each new connection, compared with Ed25519 today.
- ML-DSA-65 certificates use less CPU than P-384, but the handshake grows from about 2.5 KB to about 16 KB in each direction. On a real network that can add one round trip to a new connection.
- Post-quantum signed workflow history is quick to check, about 0.1 ms per signature, but bigger to store: about 3.4 KB per signature, against about 140 bytes today.
- The new key-wrap options in the Cryptography API unwrap a key in under 0.3 ms, faster than RSA 2048.

## Follow along

The pull requests linked above are where the work happens, and review comments are welcome there. For questions, find us on the [Dapr Discord](http://bit.ly/dapr-discord).
