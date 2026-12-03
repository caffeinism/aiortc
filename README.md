# aiortc_radical

`aiortc_radical` is a fork of [aiortc](https://github.com/aiortc/aiortc), a
library for Web Real-Time Communication (WebRTC) and Object Real-Time
Communication (ORTC) in Python. It carries changes which were proposed to
aiortc but not merged.

This is not an official aiortc release. Please do not report problems with
this fork to the aiortc project.

- Upstream: https://github.com/aiortc/aiortc
- Upstream documentation: https://aiortc.readthedocs.io/
- Based on: aiortc 1.17.2

Versions are the aiortc version followed by a fork revision, for example
`1.17.2.1` is the first release based on aiortc 1.17.2.

## Changes on top of aiortc

| Upstream pull request | Change |
| --- | --- |
| [#1522](https://github.com/aiortc/aiortc/pull/1522) | Limit video RTP packets to 1200 bytes including headers, like libwebrtc |

## Installing

```bash
pip install aiortc_radical
```

The package is still imported as `aiortc`, so it replaces the upstream
package rather than installing alongside it. Uninstall `aiortc` first.

## License

Like aiortc, `aiortc_radical` is released under the [BSD license](https://github.com/caffeinism/aiortc_radical/blob/main/LICENSE).
