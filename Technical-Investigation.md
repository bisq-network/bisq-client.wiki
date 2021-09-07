There are several technical aspects that need to be investigated.

## Native vs cross-platform framework
- Does it make sense to utilize a cross-platform framework in order to support multiple platforms from a single code base?
- What framework makes the most sense? (maturity, popularity, support, performance, language choice)
- Would we also be able to support desktop and web?

## Communication with the Bisq client/daemon
- Utilize the Bisq API - GRPC or HTTP API?
- Does it support everything that we need?
- I am not sure what authentication support the Bisq API currently supports
- What would the pairing process be like from a headless client. Can we generate a QR code? Or would we need to run in desktop mode initially?

## Bisq client/daemon independence
What is needed to support a truly independent app without the need of an external Bisq client/daemon? Might be possible to embed the current Bisq headless app into Android - since it is written in Java, but what are our options for iOS?