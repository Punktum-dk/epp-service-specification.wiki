# DK Hostmaster EPP Service Wiki

This Wiki is aimed at supporting the EPP Service specification, especially in regard to client development.

## Service Deployment

| EPP           | Production    | Sandbox       |
| ------------- | ------------- | ------------- |
| Service version      | 2.2.4         | 2.3.1         |
| XSD revision           | [2.0](https://github.com/DK-Hostmaster/epp-xsd-files/releases/tag/2.0)            | [2.3](https://github.com/DK-Hostmaster/epp-xsd-files/releases/tag/2.3)           |
| Specification revision | [2.5](https://github.com/DK-Hostmaster/epp-service-specification/releases/tag/2.5)         | [2.5](https://github.com/DK-Hostmaster/epp-service-specification/releases/tag/2.5) (_please see footnotes_)        |

1.  The newly introduced `dkhm:url` is not currently supported in release 2.3.X. The parameter can be handled and is specified, but is currently not conveyed from the back end system
1.  The old token format supporting the pre-activation service is still supported in production environment, but not in the sandbox environment and the production environment adheres to the specification with revision [2.3](https://github.com/DK-Hostmaster/epp-service-specification/releases/tag/2.3) for this part, whereas the sandbox adheres to revision [2.5](https://github.com/DK-Hostmaster/epp-service-specification/releases/tag/2.5)

## Implementation Notes By Language

- Go
- [Perl](Perl)
- PHP
- Ruby
- [.NET](.NET)