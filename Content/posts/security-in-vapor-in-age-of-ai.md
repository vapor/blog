---
date: 2026-12-15 18:00
description: "What the latest cryptography announcements mean for Vapor, how to enable post-quantum TLS, and where Swift's safety guarantees help."
tags: vapor, security, swift
author: 0xTim
---
# Security in Vapor in the age of AI

There's been a lot of noise about AI and cryptography in the last week or so. Eight tech companies put out a [joint statement](https://openai.com/index/joint-statement-post-quantum-cryptography/) asking organisations to speed up their move to post-quantum cryptography, the NSA issued [an advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) for US National Security Systems, and Cloudflare [brought forward its post-quantum plans](https://blog.cloudflare.com/project-quantum-leap/) to 2027. There are even some unverified rumours of RSA being broken. So what does this mean if you're running a Vapor app? The good news is that both Vapor 4 and Vapor 5 can already negotiate post-quantum key exchange over TLS.

## What's Actually Changed?

Anthropic used AI to help develop a theoretical quantum attack on some of the maths behind lattice-based cryptography. [The independent review](https://cirg.org/statements/1/) found that applying it to the standardised algorithms would take vastly more computation than the best attacks we already knew about. The [UK NCSC's advice](https://www.ncsc.gov.uk/sites/default/files/2026-12/NCSC-statement-on-recent-post-quantum-cryptography-research.pdf) is to carry on with the migration to post-quantum cryptography. AI is speeding up cryptography research, which is a good reason to make it easier to update the cryptography we deploy.

The focus on TLS is due to what's known as "harvest now, decrypt later". Someone can record encrypted traffic today and keep it until they have the means to decrypt it. With TLS 1.3, a client and server can use a hybrid key exchange called `X25519MLKEM768`. It combines the X25519 that browsers have used for years with [NIST's ML-KEM-768](https://csrc.nist.gov/pubs/fips/203/final) (see more info in the [IETF draft](https://datatracker.ietf.org/doc/draft-ietf-tls-ecdhe-mlkem/)). The session keys depend on both, so one component can still protect the exchange if the other is broken. There is further work to do. The certificate is a separate part of the handshake. You can use your existing RSA or ECDSA certificate to authenticate the server whilst negotiating hybrid key exchange. Moving server authentication to post-quantum signatures is another step, and companies like Cloudflare and Google are working on something called [Merkle Tree Certificates](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/). These use proofs of inclusion in a log to make post-quantum certificate chains more practical for the public web.

## What Changed on Vapor's Sites

We've rolled out CloudFront's `TLSv1.2_2025` security policy and enabled HTTP/3 on the website, blog, docs, API docs and design site. This keeps TLS 1.2 available for older clients and drops TLS 1.0 and 1.1. CloudFront supports hybrid key exchange on TLS 1.3, and all five sites negotiate `X25519MLKEM768` with a client that offers it. We kept our RSA-2048 certificates for now, but will likely migrate to stronger certificates in the near future.

## What Do You Need to Do?

For those building and running Vapor applications, it's a good idea to ensure your TLS configurations support post-quantum key exchange. For most apps running behind a CDN, reverse proxy, or load balancer, you don't need to do anything in Vapor. However, you should check your TLS settings for the termination point to ensure that it supports hybrid key exchange to protect your users' traffic. If you're terminating TLS directly in Vapor, you can configure the TLS settings to support hybrid key exchange. Both Vapor 4 and Vapor 5 support negotiating `X25519MLKEM768` with clients that offer it, thanks to SwiftNIO SSL. 

### Configuring Vapor 4

Vapor 4 allows you to set the NIOSSL configuration directly:

```swift
import NIOSSL
import Vapor

func configure(_ app: Application) async throws {
    let certificates = try NIOSSLCertificate.fromPEMFile("/etc/tls/fullchain.pem")
    let privateKey = try NIOSSLPrivateKey(file: "/etc/tls/privkey.pem", format: .pem)
    var tls = TLSConfiguration.makeServerConfiguration(
        certificateChain: certificates.map { .certificate($0) },
        privateKey: .privateKey(privateKey)
    )
    tls.minimumTLSVersion = .tlsv12
    tls.curves = [.x25519_MLKEM768, .x25519, .secp256r1, .secp384r1]

    app.http.server.configuration.port = 8443
    app.http.server.configuration.tlsConfiguration = tls
}
```

If you depend on NIOSSL 2.37.1 or later, you can leave `curves` unset and get the same defaults as Vapor 5. If you already supply your own list, include the hybrid group there. The TLS 1.2 minimum in the example allows older clients to connect, and clients need TLS 1.3 to negotiate the hybrid group.

### Configuring Vapor 5

For those already on the bleeding edge, in Vapor 5 beta 6, you can add the following to your app configuration, using your certificate chain and private key:

```swift
import Vapor

func configure(_ app: Application) async throws {
    app.serverConfiguration.port = 8443
    app.serverConfiguration.tlsConfiguration = .pemFile(
        certificateChainPath: "/etc/tls/fullchain.pem",
        privateKeyPath: "/etc/tls/privkey.pem"
    )
}
```

For HTTP/1.1 and HTTP/2, Vapor 5 hands the TLS credentials to Swift HTTP Server, which uses SwiftNIO SSL. The NIOSSL version used by this beta already puts `X25519MLKEM768` in its default group list alongside the classical options, so older clients can still connect. If you've opted into Vapor 5's experimental `UnstableHTTP3` trait, QUIC has a separate setting. Set your HTTP/3 configuration's `quicConfiguration.keyExchangeGroup` to `.x25519MLKEM768` to use the hybrid group there.

## Verifying Your Endpoint

You can check the endpoint with OpenSSL 3.5 or later. Change the hostname and port, then look for `X25519MLKEM768` in the negotiated group:

```sh
openssl s_client -connect app.example.com:8443 -servername app.example.com \
  -verify_hostname app.example.com -verify_return_error \
  -tls1_3 -groups X25519MLKEM768 -brief </dev/null
```

## JWTs

A [previous blog post](/posts/post-quantum-jwtkit/) explains how to use JWTKit's ML-DSA support to sign and verify JWTs with post-quantum signatures. Since then, ML-DSA for JOSE has become an RFC and JWTKit 5.7.0 made the APIs public. A regular `import JWTKit` is enough on current releases without needing any `@_spi` imports. JWT signing is independent of the TLS settings above.

## Why Swift Helps

Other than post-quantum cryptography, there are other security aspects to think about. Swift has two big strengths going for it:

* memory safety - use after free and buffer overflows don't really exist in Swift, and the adoption of strict memory safety ensures that anytime we are reaching for low-level APIS, we can be deliberate about how we use them, and make sure they're safe
* no runtime evaluation - you don't ship a compiler with your app so running arbitrary code from vulnerabilities is significantly harder

Additionally, Swift's strong type system and sendable checking eliminate entire classes of bugs that are common in other languages. Yes, there will always be bugs and security issues in Swift and Vapor, and Vapor has seen a significant rise in security advisories being reported in the last year, mostly due to AI tooling. But generally, Vapor and Swift have a better foundation for security than many other languages. This is reflected in the types of advisories we see. When Swift hits an out-of-bounds access or integer overflow, for example, it traps the process rather than corrupting memory, so issues are mainly denial of service and resource exhaustion, as opposed to remote code execution.

Whatever framework or language you use, you should always ensure your dependencies are kept up to date. Keep an eye out for security advisories (we always post them on here) and regularly run:

```sh
swift package update
```