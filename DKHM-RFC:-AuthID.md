# Introduction

This is a draft and proposal for an extension to handle **AuthID** for nameserver changes for the DK Hostmaster EPP service.

The extension is made to `domain:update`, but since `domain:update` supports several different operations/sub-commands such as:

- change registrant for domain
- add nameserver to domain
- remove nameserver from domain
- add admin contact
- remove admin contact
- add billing contact
- remove billing contact

And the fact that **AuthID** is only supported for the `change` sub-command, which is solely focused on the operation of changing the registrant (see: [RFC:5731][RFC5731]), we need to differentiate the target operation to be authorised.

The extension is aimed at transporting the `**AuthID**`(authorisation token) and an indication of the operation, which can be further extended to support more of the operations/sub-commands from the above list.

A consideration could be to identify the sub-commands more directly, so the operation indicated could read: `add host` and `remove host`.

The rationale for naming the attribute `operation` would be to convey the operation part instead of the actual sub-commands, since an operation might comprise of several subcommands, as the case when doing a nameserver change for a domain name, whereas an autorisation based on the sub-commands, could potentially require more **AuthID**s depending on the implementation.

It is currently being evaluated to have the nameserver administrator (registrar) setting the **AuthID** as it is supported for some registries so in addition to the change nameserver authorisation also the setting and unsetting is supported via update domain.

- `set` will let the requester define an **AuthID** for the given domain
- and `unset` will let the requester invalidate a previously set **AuthID** for the given domain

Currently a number of use-cases has been identified

1. request nameserver change based on a _pull_ operation, where the initiator is the new and _receiving_ nameserver and hence it _pulls_ from the existing nameserver
1. request nameserver change based on a _push_ operation, where the initiator is the existing and _sending_ nameserver is _pushing_ to the new and _receiving_ nameserver

All requests of course has to go via the registry and the existing infrastructure in place to support these operations and the communication and facilitation between parties.

Some of the other requirements, which are being taken into consideration are:

- a need to block for receiving nameserver change requests, whether this is already supported in the proces, since the registry does requires for active nameservice on both use-cases, o the existing and new nameservers will both be in a situation, where they will be responding correctly to DNS queries. So in order to apply this _blocking_ facility the suggestion is to not responding positively to these requests, since this should should short-circuit the proces on the reqistry side. (if this is not the case in all scenarios, this is considered an issue to be addressed)

- lifetime for the **AuthID** token, is currently suggested to be 30 days, after which the **AuthID** token is deleted on the registry side and can not be validated

Two proces diagrams, drafting the main processes involved have been added to this document.

- The first proces describes the scenario where the existing nameserver provider (NSP), Sets the **AuthID**, the registrant initiates the nameserver change request to the new nameserver provider (_push_).

- The second proces describes the scenario where the new nameserver provider (NSP), requests on behalf of the registrant, initiating the nameserver change request (_pull_)

:warning: Do note that the command structure and rules involving these are not defined at this time and at this stage of the drafting proces.

### Proces diagrams

![proces diagram change nameserver using auth-id proces v1.1](https://github.com/DK-Hostmaster/epp-service-specification/blob/master/images/change_nameserver_using_auth-id_proces-v1.1.png)
![proces diagram change nameserver using NSP auth-id proces v1.1](https://github.com/DK-Hostmaster/epp-service-specification/blob/master/images/change_nameserver_using_nsp_auth-id_proces-v1.1.png)

:point_right: In most browsers it is possible to open the image in another tab to see an enlarged version.

## XSD Definition

```xml
  <!-- custom: updateDomainOperation enumeration -->
  <simpleType name="updateDomainOperation">
    <restriction base="token">
      <enumeration value="change_nameserver" />
      <enumeration value="set_change_nameserver_authid" />
      <enumeration value="unset_change_nameserver_authid" />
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

## XML Example: change_nameserver via update domain with **AuthID** extension

Ref: `update_domain_change_nameserver_with_authid_extension.xml`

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
      <dkhm:authId xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-2.6" operation="change_nameserver">95fb63c00061cb202bdef5f209f5c3ff</dkhm:authId>
    </extension>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

## XML Example: set **AuthID** using update domain using extension

Ref: `update_domain_set_authid_using_extension.xml`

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
      <dkhm:authId xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-2.6" operation="set_change_nameserver_authid">95fb63c00061cb202bdef5f209f5c3ff</dkhm:authId>
    </extension>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

## XML Example: unset **AuthID** via update domain using extension

Ref: `update_domain_unset_authid_using_extension.xml`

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
      <dkhm:authId xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-2.6" operation="unset_change_nameserver_authid">95fb63c00061cb202bdef5f209f5c3ff</dkhm:authId>
    </extension>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

:exclamation: _Do note that the revision number of the XSD is not official, but is a revision candidate and it might change, depending on the actual implementation._

RFC5731: https://tools.ietf.org/html/rfc5731
