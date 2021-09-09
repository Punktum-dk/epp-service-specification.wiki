These are the release notes for the DK Hostmaster EPP Service, they are added here to support the service specification to which they are related.

Historic releases will not be added at this time.
# Release 4.0.0 of the EPP service

This major release primarily introduces support for registrar/registrant management model. The article "New basis for collaboration between registrars and DK Hostmaster", ref: https://www.dk-hostmaster.dk/en/new-basis-collaboration-between-registrars-and-dk-hostmaster outlines the overall concept.

Secondarily the release introduces a new process for changing name servers for a domain name registered with the DK Hostmaster registry.

More specific details are listed below.

- The procedures for renewal and application/creation are not being changed, in regard to use and protocol, however the business policies in relation to these operations, do however change, since the billing operation changes with the introduction with the use of registrar accounting, based on a prepaid model. Please see the article: "Registrar account for all registrars", ref: https://www.dk-hostmaster.dk/en/registrar-account-all-registrars

- With the new accounting model, we introduction of support for balance command based on the VeriSign extension, please see: https://www.verisign.com/assets/epp-sdk/verisign_epp-extension_balance_v01.html

- The support for more models, introduces the optional extension dkhm:management, which can be used to overwrite the specified default settings for the registrar account. Please see the release announcement for the registrar portal for details on the handling and setting of defaults. The extension can be used for domain applications using the domain create command and the creation of users using the create contact command

. In conjunction with the initial setting for management model, the EPP service is opened for transfer between registrar portfolios using the transfer domain command, which will be based on AuthInfo tokens. In addition to the transfer command, we introduce the use of the withdraw command based on the extension implemented by Norid, see: https://teknisk.norid.no/uploads/2019/11/EPP_Interface_Specification.1e1.pdf (PDF)

- With the introduction of registrar management, the delete domain command is implemented to support cancellation of domain name subscriptions

- With the introduction of the delete command (above) the ability to restore domain name subscription that have been cancelled, all via update domain command based on RFC:3915, ref: https://datatracker.ietf.org/doc/html/rfc3915

- With registrar model, the EPP service also opens for a more wide administration of contact/user data, via the update contact command

- The update domain command has been extended to support:

  - Setting and unsetting autorizations (AuthInfo) for both transfer of domain names and change of name servers
  
  - Support for change of name servers directly via authorization based on AuthInfo

- The domain info command has been extended to support presentation of the expiration of an anthorization (AuthInfo) via the extension: dkhm::authInfoExDate

- The status codes for domain names presented via the domain info command has been revisitied and now support and reflect the registrant management model

- The process for changing registrants via the domain update command has been extended to support change of registrants under registrar management

- This version of the EPP service uses version 4.3 of the DK Hostmaster EPP XSD, please see: https://github.com/DK-Hostmaster/epp-xsd-files

- The rules for validation of the dkhm:orderConfirmationToken have been sharpened, limiting the EPOCH  token to be specified as seconds as the supported resolution

- All EPP implementation details described in this announcement are documented in version 4.0 of the EPP Service Specification, please see: https://github.com/DK-Hostmaster/epp-service-specification