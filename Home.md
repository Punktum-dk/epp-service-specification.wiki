# DK Hostmaster EPP Service Wiki

This Wiki is aimed at supporting the EPP Service specification, especially in regard to client development.

Please see the EPP service specification for details on limits etc. in regard to sandbox environment.

## Service Deployment

| EPP             | Production    | Sandbox       |
| --------------- | ------------- | ------------- |
| Service version | [4.0.5](https://github.com/DK-Hostmaster/epp-service-specification/wiki/Release-Notes#release-405-of-the-epp-service) | [4.0.4](https://github.com/DK-Hostmaster/epp-service-specification/wiki/Release-Notes#release-404-of-the-epp-service) :arrow_heading_down: |
| Load balancer version | 1.2.0 | 1.2.0 |
| XSD revision    | [4.3](https://github.com/DK-Hostmaster/epp-xsd-files/tree/4.3) | [4.3](https://github.com/DK-Hostmaster/epp-xsd-files/tree/4.3) |
| Specification revision | [4.1](https://github.com/DK-Hostmaster/epp-service-specification/tree/4.1) | [4.1](https://github.com/DK-Hostmaster/epp-service-specification/tree/4.1) |

:arrow_heading_down: indicates a service/component version is falling behind

## Implementation Guides

These implementation guides are experimental and very rudimentary. They might be integrated into service specifications, but for now that act as stand-alone guides to solving a business issues or using a business process

- [Publish DSRECORDs Using EPP](Publish-DSRECORDs-Using-EPP)
- [Change Name Servers Using EPP](Change-Name-Servers-Using-EPP)

## Implementation Notes By Language

- Go
- [Perl](Perl)
- PHP
- Ruby
- [.NET](.NET)
