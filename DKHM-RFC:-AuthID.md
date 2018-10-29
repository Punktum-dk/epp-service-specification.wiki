# Introduction

This is a draft and proposal for an extension to handle **AuthID** (authorization token) for name server changes via the DK Hostmaster EPP service.

## About this document

We have adopted the term RFC (_Request For Comments_), due to the recognition in the term and concept, so this document is a working document, aiming to serve the purpose of obtaining a common understanding of the proposed implementation and to foster discussion on the details of the implementation. The final specification will be lifted into the [DK Hostmaster EPP Service Specification](https://github.com/DK-Hostmaster/epp-service-specification) implementation and this document will be closed for comments and the document no longer be updated.

### XML and XSD examples

All example XML files are available in the [DK Hostmaster EPP XSD repository](https://github.com/DK-Hostmaster/epp-xsd-files) in the [auth_id branch](https://github.com/DK-Hostmaster/epp-xsd-files/tree/auth_id).

## Description

The extension is made to `domain:update`. The`domain:update` command supports several different operations (interpreted as sub-commands):

- change registrant for domain
- add name server to domain
- remove name server from domain
- add admin contact
- remove admin contact
- add billing contact
- remove billing contact

And as proposed in this RFC

- setting of AuthID
- unsetting of AuthID

**AuthID** (via `AuthInfo` field) is only present in the `change` sub-command (see: [RFC:5731 Section 3.2.5](https://tools.ietf.org/html/rfc5731#page-25)). It is however not possible to indicate what sub-command the **AuthID** is designated and due to the privilege and functionality mapping between operations and sub-commands.

Currently the **AuthID** is aimed only supporting the changes of name servers operation (`add host` and `remove host`) for a given domain, but since a general interface for e generic command as `update domain` it is important to make the protocol usage pattern extensible so possible future adoption in the use of **AuthID** can be implemented without breaking backwards compatibility to the extent possible.

### Setting and Unsetting the AuthID

Setting the **AuthID** is as described above also expected to be handled by the `update domain` command, since this is the sole command working on the domain object in general.

Setting the **AuthID** via EPP is expected to be accomplished using the following example:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
  <command>
    <update>
      <domain:update xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
        <domain:name>example.com</domain:name>
        <domain:chg>
          <domain:authInfo>
            <domain:pw>95fb63c00061cb202bdef5f209f5c3ff</domain:pw>
          </domain:authInfo>
        </domain:chg>
      </domain:update>
    </update>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

Ref: `update_domain_set_authid.xml`

1 This implementation can be contained to the standard EPP specification
1 The operation is not particularly explicit about what it does

![diagram set auth-id process v1.0](https://github.com/DK-Hostmaster/epp-service-specification/blob/master/images/set_auth-id_proces-1.0.png)

The **AuthID** is proposed to have a lifespan of 30 days.

:warning: Do note that the lifespan is not settled at this time and at this stage of the drafting process and might change

The requestor (_setter_) of a an **AuthID** might however have an interest in ending the life of a **AuthID** prematurely.

Two proposals are in place for how this could be implemented.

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

Ref: `update_domain_set_authid.xml`

The command simply unsets (_removes_) an **AuthID** if it exists and sets it if not already set.

1 This implementation can be contained to the standard EPP specification
1 The operation is not particularly explicit about what it does

![diagram unset auth-id process v1.0](https://github.com/DK-Hostmaster/epp-service-specification/blob/master/images/unset_auth-id_proces-1.0.png)

An alternative could be to use the extension.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
  <command>
    <update>
      <domain:update xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
        <domain:name>example.com</domain:name>
      </domain:update>
    </update>
    <extension>
      <dkhm:authId xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-2.6" operation="unset">95fb63c00061cb202bdef5f209f5c3ff</dkhm:authId>
    </extension>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

Ref: `update_domain_unset_authid_using_extension.xml`

:exclamation: _Do note that the revision number of the XSD is not official, but is a revision candidate and it might change, depending on the actual implementation._

1 This implementation requires an extension and is not within the standard EPP specification
1 The operation is very explicit about what it does

This leads to that the setting of the **AuthID** if aiming for expressiveness and explicitness could read as follows offering a alternative to the example mentioned first in this document.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
  <command>
    <update>
      <domain:update xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
        <domain:name>example.com</domain:name>
      </domain:update>
    </update>
    <extension>
      <dkhm:authId xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-2.6" operation="set">95fb63c00061cb202bdef5f209f5c3ff</dkhm:authId>
    </extension>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

Ref: `update_domain_set_authid_using_extension.xml`

:exclamation: _Do note that the revision number of the XSD is not official, but is a revision candidate and it might change, depending on the actual implementation._

Generally the two operations will support the following use-cases:

- `set` will let the requester define an **AuthID** for the given domain
- and `unset` will let the requester invalidate a previously set **AuthID** for the given domain

### Fetching the AuthID via EPP

When the **AuthID** has been set it can be retrieved via the EPP command: `info domain`.

The **AuthID**, if set will be reflected in the response to the request:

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

And the response if a **AuthID** is present.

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
          <domain:pw>95fb63c00061cb202bdef5f209f5c3ff</domain:pw>
        </domain:authInfo>
      </domain:infData>
    </resData>
    <trID>
      <clTRID>ABC-12345</clTRID>
      <svTRID>54322-XYZ</svTRID>
    </trID>
  </response>
</epp>
```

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
        <domain:chg>
          <domain:authInfo>
            <domain:pw>95fb63c00061cb202bdef5f209f5c3ff</domain:pw>
          </domain:authInfo>
        </domain:chg>
      </domain:update>
    </update>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

Ref: `update_domain_change_name_server_with_authid.xml`

1 This implementation can be contained to the standard EPP specification
1 This implementation set a requirement for a constraint for a single operation per request, in order to handle the **AuthID** correctly in the AAA layer of the EPP Service application (See: References).

The alternative for the above implementation based on the above example would look as follows:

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
      <dkhm:authId xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-2.6">95fb63c00061cb202bdef5f209f5c3ff</dkhm:authId>
    </extension>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

Ref: `update_domain_change_name_server_with_authid_extension.xml`

:exclamation: _Do note that the revision number of the XSD is not official, but is a revision candidate and it might change, depending on the actual implementation._

1 This implementation requires an extension and is not within the standard EPP specification
1 This implementation set a requirement for a constraint for a single operation per request, in order to handle the **AuthID** correctly in the AAA layer of the EPP Service application (See: References).

## XSD Definition

This XSD definition is for the proposed extension `dkhm:authId`, only utilized for the proposed implementation based on a local extension.

```xml
  <!-- custom: updateDomainOperation enumeration -->
  <simpleType name="updateDomainOperation">
    <restriction base="token">
      <enumeration value="set" />
      <enumeration value="unset" />
    </restriction>
  </simpleType>

  <!-- custom: authId  -->
  <complexType name="authId">
    <simpleContent>
      <extension base="token">
        <attribute name="operation" type="dkhm:updateDomainOperation" />
      </extension>
    </simpleContent>
  </complexType>
```

## Scenario Matrix

These matrixes aims to describe the outcome of different scenarios based on the relevant parameters.

Do no note the matrix does not take the following scenarios into account.

- DNS server does not respond to relevant DNS query
- Domain and name server state

Since this are evaluated at run time.

External name server change is between two different name server administrators, which cannot be resolved to have any relation of belonging to the same registrar group in the registry.

Internal name server change is between two name server administrators, which can be resolved to have a relation of belonging to the same registrar group in the registry.

### Change of Name Server, push (external)

| Scenario                                     | AuthID requested by recipient | AuthID provided | Outcome                                          |
| :------------------------------------------- | :---------------------------: | :-------------: | ------------------------------------------------ |
| Existing NSP initiates change of name server | X                             | X               | Change successful                                |
| Existing NSP initiates change of name server | X                             |                 | Error                                            |
| Existing NSP initiates change of name server |                               | X               | Request to proxy/admin for change of name server |
| Existing NSP initiates change of name server |                               |                 | Request to proxy/admin for change of name server |

| Scenario                                     | AuthID requested by recipient | AuthID provided | Outcome                                          |
| :------------------------------------------- | :---------------------------: | :-------------: | ------------------------------------------------ |
| Admin/proxy initiates change of name server  | X                             | X               | Change successful                                |
| Admin/proxy initiates change of name server  | X                             |                 | Error                                            |
| Admin/proxy initiates change of name server  |                               | X               | Change successful                                |
| Admin/proxy initiates change of name server  |                               |                 | Change successful                                |

### Change of Name Server, pull (external)

| Scenario                                     | AuthID requested by recipient | AuthID provided | Outcome                                          |
| :------------------------------------------- | :---------------------------: | :-------------: | ------------------------------------------------ |
| New NSP initiates change of name server      | X                             | X               | Request to proxy/admin for change of name server |
| New NSP initiates change of name server      | X                             |                 | Error                                            |
| New NSP initiates change of name server      |                               | X               | Request to proxy/admin for change of name server |
| New NSP initiates change of name server      |                               |                 | Request to proxy/admin for change of name server |

### Change of Name Server, push (internal)

| Scenario                                     | AuthID requested by recipient | AuthID provided | Outcome                                          |
| :------------------------------------------- | :---------------------------: | :-------------: | ------------------------------------------------ |
| Existing NSP initiates change of name server | X                             | X               | Change successful                                |
| Existing NSP initiates change of name server | X                             |                 | Error                                            |
| Existing NSP initiates change of name server |                               | X               | Change successful                                |
| Existing NSP initiates change of name server |                               |                 | Change successful                                |

## References

- [DK Hostmaster EPP Service Specification](https://github.com/DK-Hostmaster/epp-service-specification)
- [DK Hostmaster EPP Service XSD Repository](https://github.com/DK-Hostmaster/epp-xsd-files)
- [RFC:5731: Extensible Provisioning Protocol (EPP) Domain Name Mapping](https://tools.ietf.org/html/rfc5731)
- [Wikipedia: AAA](https://en.wikipedia.org/wiki/AAA_(computer_security))
