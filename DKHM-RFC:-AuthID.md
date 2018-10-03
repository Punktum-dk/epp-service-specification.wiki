# Introduction

This is a draft for an extension to handle AuthID for nameserver changes for the DK Hostmaster EPP service.

The extension is made to `domain:update`, but since `domain:update` supports several different operations/sub-commands such as:

* change registrant for domain
* add nameserver to domain
* remove nameserver from domain
* add admin contact
* remove admin contact
* add billing contact
* remove billing contact

And the fact that AuthID is only supported for the `change` sub-command, we need to differentiate the target operation to be authorised.

The extension is aimed at transporting the `authId`(authorisation token) and an indication of the operation, which can be further extended to support more of the operations/sub-commands from the above list.

A consideration could be to identify the sub-commands more directly, so the operation, named could read: `add host` and `remove host`.

The rationale for naming the attribute `operation` would be to convey the operation part instead of the actual sub-commands, since an operation might comprise of several subcommands, as the case when doing a nameserver change for a domain name, whereas an autorisation based on the sub-commands, could potentially require more AuthIDs depending on the implementation. 

It is currently being evaluated to have the nameserver administrator (registrar) setting the AuthID as it is supported for some registries so in addition to the change nameserver authorisation also the setting and unsetting is supported via update domain.

- set will let the requester define an AuthID for the given domain
- and unset will let the requester invalidate a previously set AuthID for the given domain

:warning: Do note that the command structure and rules involving these are not defined at this time and at this stage of the drafting proces.

### Proces diagrams

![proces diagram change nameserver using auth-id proces v1.0](https://github.com/DK-Hostmaster/epp-service-specification/blob/master/images/change_nameserver_using_auth-id_proces-v1.0.png)
![proces diagram change nameserver using nsa auth-id proces v1.0](https://github.com/DK-Hostmaster/epp-service-specification/blob/master/images/change_nameserver_using_nsa_auth-id_proces-v1.0.png)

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

## XML Example: change_nameserver via update domain with authid extension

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

## XML Example: set authid using update domain using extension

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

## XML Example: unset authid via update domain using extension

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
      <dkhm:authId xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-2.6" operation="set_change_nameserver_authid">95fb63c00061cb202bdef5f209f5c3ff</dkhm:authId>
    </extension>
    <clTRID>ABC-12345</clTRID>
  </command>
</epp>
```

:exclamation: _Do note that the revision number of the XSD is not official, but is a revision candidate and it might change, depending on the actual implementation._