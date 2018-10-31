# Introduction

This is a draft and proposal for an extension to handle **AuthID** (authorization token) for name server changes via the DK Hostmaster EPP service.

- The goal is to make the **AuthID** mandatory for use in change name server operations, currently we have exemptions to this, where token is not provided, please see the scenarios below
- The supported lifetime for an **AuthID** is currently defined to be 14 days
- An active **AuthID** terminates if the registrant is changed or when a name server change is executed successfully.
- No email notifications will be sent out when these change of name server operations are executed
- **AuthID** can be retrieved via the following portals: EPP, Registrar-portal and Self-service, by the registrant, admin/proxy or current name service provider
- Change of name server operations can be initiated from the following portals: EPP, Registrar-portal and Self-service
- Anonymous change of name servers and internal change of name servers via email will both be decommissioned

## About this document

We have adopted the term RFC (_Request For Comments_), due to the recognition in the term and concept, so this document is a process supporting document, aiming to serve the purpose of obtaining a common understanding of the proposed implementation and to foster discussion on the details of the implementation. The final specification will be lifted into the [DK Hostmaster EPP Service Specification](https://github.com/DK-Hostmaster/epp-service-specification) implementation and this document will be closed for comments and the document no longer be updated.

### XML and XSD examples

All example XML files are available in the [DK Hostmaster EPP XSD repository](https://github.com/DK-Hostmaster/epp-xsd-files) in the [auth_id branch](https://github.com/DK-Hostmaster/epp-xsd-files/tree/auth_id).

## Description

The extension is made to `domain:update`. The `domain:update` command supports several different operations (interpreted as sub-commands):

- change registrant for domain
- add name server to domain
- remove name server from domain
- add admin contact
- remove admin contact
- add billing contact
- remove billing contact

And as proposed in this RFC

- setting of **AuthID**
- unsetting of **AuthID**

**AuthID** (via `AuthInfo` field) is only present in the `change` sub-command (see: [RFC:5731 Section 3.2.5](https://tools.ietf.org/html/rfc5731#page-25)). It is however not possible to indicate what sub-command the **AuthID** is designated and due to the privilege and functionality mapping between operations and sub-commands.

Currently the **AuthID** is aimed only supporting the change of name servers operation (`add host` and `remove host`) for a given domain name, but since a general interface for e generic command as `update domain` it is important to make the protocol usage pattern extensible so possible future adoption in the use of **AuthID** can be implemented without breaking backwards compatibility to the extent possible.

Only one active **AuthID** is allowed at a given time, if an **AuthID** is unset or expires, no **AuthID** is defined and hence will change of name servers not be supported for the given domain name.

### Setting and Unsetting the AuthID

Setting the **AuthID** is as described above also expected to be handled by the `update domain` command, since this is the sole command working on the domain object in general.

Setting the **AuthID** via EPP is expected to be accomplished using the following example, where the keyword `AUTO` indicates a generation of a new **AuthID**.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
  <command>
    <update>
      <domain:update xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
        <domain:name>example.com</domain:name>
        <domain:chg>
          <domain:authInfo>
            <domain:pw>AUTO</domain:pw>
          </domain:authInfo>
        </domain:chg>
      </domain:update>
    </update>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

Ref: [`update_domain_set_authid.xml`](https://github.com/DK-Hostmaster/epp-xsd-files/blob/auth_id/xml/update_domain_set_authid.xml)

1 This implementation can be contained to the standard EPP specification
1 The operation is not particularly explicit about what it does

![diagram set auth-id process v1.0](https://github.com/DK-Hostmaster/epp-service-specification/blob/master/images/set_auth-id_proces-1.0.png)

The **AuthID** is proposed to have a lifespan of 14 days. The requestor (_setter_) of a an **AuthID** might however have an interest in ending the life of a **AuthID** prematurely.

Here an an example outlining the suggestion for implementation of usage pattern, where the `update domain` command can be used for that:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
  <command>
    <update>
      <domain:update xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
        <domain:name>example.com</domain:name>
        <domain:chg>
          <domain:authInfo>
            <domain:pw></domain:pw>
          </domain:authInfo>
        </domain:chg>
      </domain:update>
    </update>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

Ref: [`update_domain_unset_authid.xml`](https://github.com/DK-Hostmaster/epp-xsd-files/blob/auth_id/xml/update_domain_unset_authid.xml)

The command simply unsets (_removes/clears_) an **AuthID** if it exists.

1 This implementation can be contained to the standard EPP specification
1 The operation is not particularly explicit about what it does

![diagram unset auth-id process v1.0](https://github.com/DK-Hostmaster/epp-service-specification/blob/master/images/unset_auth-id_proces-1.0.png)

Generally the two operations will support the following use-cases:

- `set` will let the requester define an **AuthID** for the given domain
- and `unset` will let the requester invalidate a previously set **AuthID** for the given domain

### Fetching the AuthID via EPP

When the **AuthID** has been set it can be retrieved via the EPP command: `info domain`.

The **AuthID**, if set will be reflected in the response to the request, together with an extension so communicate the expiration date of the **AuthID**. Please see the XSD definition below.

`domain info` request example:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
  <command>
    <info>
      <domain:info xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
        <domain:name hosts="all">example.com</domain:name>
      </domain:info>
    </info>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

Ref: [`info_domain.xml`](https://github.com/DK-Hostmaster/epp-xsd-files/blob/auth_id/xml/info_domain.xml)

And the `info domain` response if a **AuthID** is present.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
  <response>
    <result code="1000">
      <msg>Command completed successfully</msg>
    </result>
    <resData>
      <domain:infData xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
        <domain:name>example.com</domain:name>
        <domain:roid>EXAMPLE1-REP</domain:roid>
        <domain:status s="ok"/>
        <domain:registrant>jd1234</domain:registrant>
        <domain:contact type="admin">sh8013</domain:contact>
        <domain:contact type="tech">sh8013</domain:contact>
        <domain:ns>
          <domain:hostObj>ns1.example.com</domain:hostObj>
          <domain:hostObj>ns1.example.net</domain:hostObj>
        </domain:ns>
        <domain:host>ns1.example.com</domain:host>
        <domain:host>ns2.example.com</domain:host>
        <domain:clID>ClientX</domain:clID>
        <domain:crID>ClientY</domain:crID>
        <domain:crDate>1999-04-03T22:00:00.0Z</domain:crDate>
        <domain:upID>ClientX</domain:upID>
        <domain:upDate>1999-12-03T09:00:00.0Z</domain:upDate>
        <domain:exDate>2005-04-03T22:00:00.0Z</domain:exDate>
        <domain:trDate>2000-04-08T09:00:00.0Z</domain:trDate>
        <domain:authInfo>
          <domain:pw>DKHM1-DK-098f6bcd4621d373cade4e832627b4f6</domain:pw>
        </domain:authInfo>
      </domain:infData>
    </resData>
    <extension>
      <dkhm:authIdExDate xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-2.6">2018-11-14T09:00:00.0Z</dkhm:authId>
    </extension>
    <trID>
      <clTRID>ABC-12345</clTRID>
      <svTRID>54322-XYZ</svTRID>
    </trID>
  </response>
</epp>
```

Ref: [`info_domain_response_with_authid_extension.xml`](https://github.com/DK-Hostmaster/epp-xsd-files/blob/auth_id/xml/info_domain_response_with_authid_extension.xml)

The response is extended with the `dkhm:authId` extensions, communicating the expiration data of the current **AuthID** for the domain. Please see the XSD definition below.

### Requesting a Name Server Change using AuthID

For the actual use of the **AuthID**, the following use-cases have been identified:

Request name server change based on an operation, where the initiator is the registrant, The registrant obtains the **AuthID** from the registry (can be obtained from the existing NSP) and requests the operation from the new and _receiving_ name server and hence it _pulls_ from the existing name server,

![process diagram change name server using auth-id process v1.3](https://github.com/DK-Hostmaster/epp-service-specification/blob/master/images/change_name_server_using_auth-id_process-v1.4.png)

:point_right: In most browsers it is possible to open the image in another tab to see an enlarged version.

Request name server change based on a _push_ operation, where the initiator is the existing and _sending_ name server. The NSP obtains the **AuthID** from the registry (can be obtained from the new NSP) and is _pushing_ to the new and _receiving_ name server.

![process diagram change name server using NSP auth-id process v1.3](https://github.com/DK-Hostmaster/epp-service-specification/blob/master/images/change_name_server_using_nsp_auth-id_process-v1.4.png)

:point_right: In most browsers it is possible to open the image in another tab to see an enlarged version.

All actual change of name servers has to go via the registry and the existing infrastructure in place to support these operations and the communication and facilitation between relevant parties.

The request for completing the change of name server via EPP (GUI availability via self-service platforms would of course have to support transporting the same parameters).

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
  <command>
    <update>
      <domain:update xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
        <domain:name>example.com</domain:name>
        <domain:add>
          <domain:ns>
            <domain:hostObj>ns2.example.com</domain:hostObj>
          </domain:ns>
        </domain:add>
        <domain:rem>
          <domain:ns>
            <domain:hostObj>ns1.example.com</domain:hostObj>
          </domain:ns>
        </domain:rem>
      </domain:update>
    </update>
    <extension>
      <dkhm:authId xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-2.6">DKHM1-DK-098f6bcd4621d373cade4e832627b4f6</dkhm:authId>
    </extension>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

Ref: [`update_domain_change_name_server_with_authid_extension.xml`](https://github.com/DK-Hostmaster/epp-xsd-files/blob/auth_id/xml/update_domain_change_name_server_with_authid_extension.xml)

1 This implementation can be contained to the standard EPP specification
1 This implementation set a requirement for a constraint for a single operation per request, in order to handle the **AuthID** correctly in the AAA layer of the EPP Service application (See: References).

## XSD Definition

This XSD definition is for the proposed extension `dkhm:authIdExDate`.

```xml
  <!-- custom: authId  -->
  <simpleType name="authId">
    <restriction base="token" />
  </simpleType>

  <!-- custom: authId expiration date -->
  <simpleType name="authIdExDate">
    <restriction base="dateTime" />
  </simpleType>
```

Ref: [`dkhm-2.6.xsd`](https://github.com/DK-Hostmaster/epp-xsd-files/blob/master/dkhm-2.6.xsd)

## Scenario Matrix

These matrixes aims to describe the outcome of different scenarios based on the relevant parameters.

Do no note the matrix does not take the following scenarios into account.

- DNS server does not respond to relevant DNS query
- Domain and name server state

Since these are evaluated at run time.

External name server change is between two different name server administrators, which cannot be resolved to have any relation of belonging to the same registrar group in the registry.

Internal name server change is between two name server administrators, which can be resolved to have a relation of belonging to the same registrar group in the registry.

### AuthID Access

| Operation            | Existing NSP | Registrant and Admin/Proxy | New NSP |
| :------------------- | :----------: | :------------------------: | :-----: |
| Can set **AuthID**   | X            | X                          |         |
| Can unset **AuthID** | X            |                            |         |
| Can view **AuthID**  | X            | X                          | X (1)   |

1) Can see if Registrant or Admin/Proxy has accepted request for change of name server or initiated request for change of name server

### Change of Name Server, push (external)

| Scenario                                     | AuthID provided | Outcome                                          |
| :------------------------------------------- | :-------------: | ------------------------------------------------ |
| Existing NSP initiates change of name server | X               | Request to proxy/admin for change of name server |
| Existing NSP initiates change of name server |                 | Request to proxy/admin for change of name server |

| Scenario                                     | AuthID provided | Outcome                                      |
| :------------------------------------------- | :-------------: | -------------------------------------------- |
| Admin/proxy initiates change of name server  | X               | Request to new NSP for change of name server |
| Admin/proxy initiates change of name server  |                 | Request to new NSP for change of name server |

### Change of Name Server, push (internal)

| Scenario                                     | AuthID provided | Outcome           |
| :------------------------------------------- | :-------------: | ----------------- |
| Existing NSP initiates change of name server | X               | Change successful |
| Existing NSP initiates change of name server |                 | Error             |

### Change of Name Server, pull (internal)

| Scenario                                     | AuthID provided | Outcome           |
| :------------------------------------------- | :-------------: | ----------------- |
| Existing NSP initiates change of name server | X               | Change successful |
| Existing NSP initiates change of name server |                 | Error             |

### AuthID format

The **AuthID** token will have to adhere to the following proposed format:

`<handle>-<unique key>`

E.g.

An **AuthID** set request by DK Hostmaster A/S (DKHM-1), will resemble the following:

`DKHM1-DK-098f6bcd4621d373cade4e832627b4f6`

## References

- [DK Hostmaster EPP Service Specification](https://github.com/DK-Hostmaster/epp-service-specification)
- [DK Hostmaster EPP Service XSD Repository](https://github.com/DK-Hostmaster/epp-xsd-files)
- [RFC:5731: Extensible Provisioning Protocol (EPP) Domain Name Mapping](https://tools.ietf.org/html/rfc5731)
- [Wikipedia: AAA](https://en.wikipedia.org/wiki/AAA_(computer_security))
