# HDCP transmitter backend evaluation

Tracks [#149](https://github.com/forkline/swaybeam/issues/149). Status: research, no production backend selected. Swaybeam is a WFD source and needs an authorized HDCP IIA transmitter, not a receiver or a physical HDMI/DP connector driver. The existing experimental handshake is not a supported protection implementation.

## Candidates (2026-12-15)

| Candidate | Published capability | Assessment |
| --- | --- | --- |
| [Ubiquitous HDCP](https://wwwtest.ubiquitous-ai.com/en/products/hdcp/) | IIA over IP, source and sink, OS-independent/Linux SDK | Promising; confirm available IIA revisions, x86_64/aarch64 builds, API, security boundary, licensing and redistribution. |
| [Ittiam HDCP solutions](https://www.ittiam.com/product/automotive-connectivity/) | Standalone transmitter and receiver components | Promising; confirm transmitter IIA/Miracast support on generic Linux, integration contract and licensing. |
| [NXP Miracast for Linux](https://www.nxp.com/design/design-center/software/embedded-software/miracast-for-linux%3AMIRACAST-FOR-LINUX) | i.MX6 wireless display stack with optional HDCP | Platform-specific; not a general desktop dependency. |
| [Intel unified HDCP](https://github.com/intel/hdcp), [Linux MEI](https://www.kernel.org/doc/html/next/driver-api/mei/hdcp.html) | HDMI/DP and Intel graphics firmware | Physical connector stack; no documented generic WFD IIA backend. |

No candidate has been downloaded, licensed, tested or confirmed redistributable. Do not select or bundle one based on marketing descriptions alone.

## Integration requirements

- Keep WFD wire capability negotiation in `swaybeam-rtsp`, separate from provider implementation and the actual authenticated session.
- The daemon owns the selected provider/session lifecycle. Before advertising protection, confirm that both control and media paths are supported. An offer is not an authenticated session. Both RTSP roles must enforce this invariant.
- A provider must authenticate the receiver, enforce revocation and locality rules, protect audio/video according to the applicable WFD and HDCP IIA requirements, surface loss of protection, and tear down session state. Credentials and private key material stay inside the authorized provider; no raw keys in logs, source control, configuration or CI.
- Both `swaybeam-stream` pipeline builders must support the provider's media interface. Generic RTP or whole-TS encryption is not a substitute for WFD-compliant framing. Establish API ownership and buffer lifetime before choosing a GStreamer integration point.
- Existing clear sessions must continue to work. A requested or selected protected session must fail closed on unavailable provider, authentication failure, timeout, reauthentication failure or media protection failure, with no silent downgrade.
- Scope is ordinary authorized screen casting; HDCP support does not unlock DRM-restricted capture surfaces.

## Acceptance gates

1. Obtain vendor API documentation and written confirmation of license and deployment conditions for an MIT application, including end-user distribution and key provisioning.
2. Agree on a minimal provider API based on the actual SDK; avoid speculative public APIs or mock implementations that advertise production readiness.
3. Run automated tests for missing provider, authentication failure, cancellation, provider loss and unprotected-session regression. Use only authorized test fixtures.
4. Verify interoperability with the LG OLED55B9PLA and another sink using authorized equipment and generated test media. Measure CPU, latency, throughput and reconnect behavior. Independently validate HEVC/4K capabilities; HDCP is not proof of HEVC support.
5. Review [DCP specifications](https://www.digital-cp.com/hdcp-specifications), [licensing](https://www.digital-cp.com/licensing) and [compliance](https://www.digital-cp.com/compliance) before publishing any protected implementation.

## Current PR scope

The capability parser distinguishes explicit `none` from malformed advertisements. The source must not reflect peer HDCP offers as its own capability. Until the provider is integrated and validated, advertise `none`; this is not a working HDCP transmitter.
