# go-httpbin on TOS privacy policy

The NAS administrator operates go-httpbin and controls its clients, network access and Docker logs.

## Processing and storage

The service processes test requests and can reflect client addresses, request headers, bodies and query parameters in its responses. The package uses no application data volume. Operational logs may include clients' addresses and request details. Use synthetic requests and keep credentials and personal data out of test traffic.

## Sharing and external services

The test API is bound to NAS loopback by default. Test clients receive their own HTTP responses. Installation and updates can contact the TOS platform, GitHub Releases and the GitHub Container Registry to retrieve the package and image.

## Retention and data requests

The NAS administrator manages logs, retention and access. Test clients manage their stored results. For packaging support, use this repository's issue tracker and omit credentials, private headers and unredacted logs.
