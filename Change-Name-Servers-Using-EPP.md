## Introduction

The steps of this guide are the following.

1. Authenticate towards the DK Hostmaster EPP service
1. See the current information on current name servers for domain name
1. Add new name servers and remove existing name servers using AuthInfo token
1. See information on domain name if any newly added name servers are present
1. Check zone for name servers

The guide expects familiarity with DNS and EPP.

## Authenticate towards the DK Hostmaster EPP service

Authentication towards the DK Hostmaster EPP service is done using the `login` command.

It is important that the user used to login is a name server administrator for a domain name, serving the domain name.

For this example we use `DKHM1-DK` the administrator of a set of name servers.

- `auth02.ns.dk-hostmaster.dk`
- `auth02.ns.dk-hostmaster.dk`

Our EPP login request:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
    <command>
        <login>
            <clID>DKHM1-DK</clID>
            <pw>********</pw>
            <options>
                <version>1.0</version>
                <lang>en</lang>
            </options>
            <svcs>
                <objURI>urn:ietf:params:xml:ns:domain-1.0</objURI>
                <objURI>urn:ietf:params:xml:ns:host-1.0</objURI>
                <objURI>urn:ietf:params:xml:ns:contact-1.0</objURI>
                <svcExtension>
                    <extURI>urn:ietf:params:xml:ns:secDNS-1.1</extURI>
                    <extURI>urn:dkhm:params:xml:ns:dkhm-4.3</extURI>
                </svcExtension>
            </svcs>
        </login>
        <clTRID>63f8faf5a3bf50f58bd556fb3ffee4a9</clTRID>
    </command>
</epp>
```

Do note the use of of the extensions:

- `dkhm-4.3` (_this is the latest XSD version, not available in production at the time of writing_)

Our EPP login response:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>

<epp xmlns="urn:ietf:params:xml:ns:epp-1.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="urn:ietf:params:xml:ns:epp-1.0 epp-1.0.xsd">
    <response>
        <result code="1000">
            <msg>User DKHM1-DK logged in. </msg>
        </result>
        <trID>
            <clTRID>63f8faf5a3bf50f58bd556fb3ffee4a9</clTRID>
            <svTRID>A61CA34A-AF35-11EB-AACD-26B35F504B00</svTRID>
        </trID>
    </response>
</epp>
```

The `login` command is described in details in [the EPP Service Specification](https://github.com/DK-Hostmaster/epp-service-specification#login).

## See information on domain name for name server settings

To see if change we are about to make is viable we query the information on the domain name using the `domain info` command.

EPP Domain Info request:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
  <command>
    <info>
      <domain:info xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
        <domain:name>eksempel.dk</domain:name>
      </domain:info>
    </info>
    <clTRID>2ea5fef9a44a8d4c0a9da5b5a4914443</clTRID>
  </command>
</epp>
```

EPP Domain Info response:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>

<epp xmlns="urn:ietf:params:xml:ns:epp-1.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="urn:ietf:params:xml:ns:epp-1.0 epp-1.0.xsd">
    <response>
        <result code="1000">
            <msg>Info result</msg>
        </result>
        <resData>
            <domain:infData xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
                <domain:name>eksempel.dk</domain:name>
                <domain:roid>EKSEMPEL_DK-DK</domain:roid>
                <domain:status s="serverUpdateProhibited"/>
                <domain:status s="serverTransferProhibited"/>
                <domain:status s="serverDeleteProhibited"/>
                <domain:registrant>DKHM1-DK</domain:registrant>
                <domain:contact type="billing">DHA666-DK</domain:contact>
                <domain:contact type="admin">DKHM1-DK</domain:contact>
                <domain:ns>
                    <domain:hostObj>ns1.example.com</domain:hostObj>
                    <domain:hostObj>ns2.example.com</domain:hostObj>
                </domain:ns>
                <domain:clID>DKHM1-DK</domain:clID>
                <domain:crID>DKHM1-DK</domain:crID>
                <domain:crDate>1999-05-17T00:00:00.0Z</domain:crDate>
                <domain:exDate>2022-06-30T00:00:00.0Z</domain:exDate>
            </domain:infData>
        </resData>
        <extension>
            <dkhm:registrant_validated xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-4.3">1</dkhm:registrant_validated>
            <dkhm:autoRenew xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-4.3">true</dkhm:autoRenew>
        </extension>
        <trID>
            <clTRID>c997afbf398d954fe32161cc6b6df359</clTRID>
            <svTRID>A348FF6C-AF38-11EB-A212-20B35F504B00</svTRID>
        </trID>
    </response>
</epp>
```

The current name servers are specified in the section: `domain:ns`.

```xml
<domain:ns>
    <domain:hostObj>ns1.example.com</domain:hostObj>
    <domain:hostObj>ns2.example.com</domain:hostObj>
</domain:ns>
```

The `domain info` command is described in details in [the EPP Service Specification](https://github.com/DK-Hostmaster/epp-service-specification#domain-info).

## Add new name servers and remove existing name servers

Then we are ready to change the name servers.

This is accomplished using the `domain update` command.

Our EPP Domain Update request:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
  <command>
    <update>
      <domain:update xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
        <domain:name>eksempel.dk</domain:name>
        <domain:add>
            <domain:ns>
                <domain:hostObj>auth01.ns.dk-hostmaster.dk</domain:hostObj>
                <domain:hostObj>auth02.ns.dk-hostmaster.dk</domain:hostObj>
            </domain:ns>
        </domain:add>
        <domain:rem>
            <domain:ns>
                <domain:hostObj>ns1.example.com</domain:hostObj>
                <domain:hostObj>ns2.example.com</domain:hostObj>
            </domain:ns>
        </domain:rem>
        <domain:chg>
            <domain:authInfo>
                <domain:pw>DKHM1-DK-098f6bcd4621d373cade4e832627b4f6</domain:pw>
            </domain:authInfo>
        </domain:chg>
      </domain:update>
    </update>
    <clTRID>83f11a33a58b63735eb5974a6681c852</clTRID>
  </command>
</epp>
```

Here we specify:

- `domain:add` a section for specifying name servers for addition
- `domain:remove` a section for specifying name servers for removal
- `domain:authInfo` a key used to identify and authorize the operation

There are some important rules, to which the provided data has to adhere:

1. The sum of name servers have to be at a minimum of 2 and a maximum of 7
1. The added name servers have to respond for the domain name

If the above rules are not met the operation will result in an error.

The AuthInfo token, is provided to the requester by either:

- The registrant of the domain name, whom can generate it via the DK Hostmaster self-service portal
- An existing name server administrator, whom can generate it via the DK Hostmaster self-service portal, registrar portal or EPP service

Our EPP Domain Update response, upon success:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>

<epp xmlns="urn:ietf:params:xml:ns:epp-1.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="urn:ietf:params:xml:ns:epp-1.0 epp-1.0.xsd">
    <response>
        <result code="1000">
            <msg>Command completed successfully</msg>
        </result>
        <trID>
            <clTRID>83f11a33a58b63735eb5974a6681c852</clTRID>
            <svTRID>87DE715C-AF39-11EB-9569-29B35F504B00</svTRID>
        </trID>
    </response>
</epp>
```

Name servers can be added and remove as long as it is authorized and the requirements for name service are met.

The `domain update` command is described in details in [the EPP Service Specification](https://github.com/DK-Hostmaster/epp-service-specification#add-dsrecords).

## See information on domain name the name server changes are present

To see if the change we submitted looks as expected, we can retrieve the information on the domain name using the `domain info` command.

EPP Info domain request:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
  <command>
    <info>
      <domain:info xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
        <domain:name>eksempel.dk</domain:name>
      </domain:info>
    </info>
    <clTRID>6f6908f6c5b54f647a9db9ee10dfd749</clTRID>
  </command>
</epp>
```

EPP Info domain response:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>

<epp xmlns="urn:ietf:params:xml:ns:epp-1.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="urn:ietf:params:xml:ns:epp-1.0 epp-1.0.xsd">
    <response>
        <result code="1000">
            <msg>Info result</msg>
        </result>
        <resData>
            <domain:infData xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
                <domain:name>eksempel.dk</domain:name>
                <domain:roid>EKSEMPEL_DK-DK</domain:roid>
                <domain:status s="serverDeleteProhibited"/>
                <domain:status s="serverTransferProhibited"/>
                <domain:status s="serverUpdateProhibited"/>
                <domain:registrant>DKHM1-DK</domain:registrant>
                <domain:contact type="billing">DHA666-DK</domain:contact>
                <domain:contact type="admin">DKHM1-DK</domain:contact>
                <domain:ns>
                    <domain:hostObj>auth01.ns.dk-hostmaster.dk</domain:hostObj>
                    <domain:hostObj>auth02.ns.dk-hostmaster.dk</domain:hostObj>
                </domain:ns>
                <domain:clID>DKHM1-DK</domain:clID>
                <domain:crID>DKHM1-DK</domain:crID>
                <domain:crDate>1999-05-17T00:00:00.0Z</domain:crDate>
                <domain:exDate>2022-06-30T00:00:00.0Z</domain:exDate>
            </domain:infData>
        </resData>
        <trID>
            <clTRID>6f6908f6c5b54f647a9db9ee10dfd749</clTRID>
            <svTRID>F5CF0900-AF35-11EB-8CDE-29B35F504B00</svTRID>
        </trID>
    </response>
</epp>
```

As you can see we now have two new name servers associated with the domain name for the registry for use.

The `domain info` command is described in details in [the EPP Service Specification](https://github.com/DK-Hostmaster/epp-service-specification#domain-info).

## Check zone for DNS

We will have to wait until the zone is updated with our newly added name servers, this is done every _few_ minutes.

We can check using the web-tool zonemaster, available at: [zonemaster.dk-hostmaster.dk](https://zonemaster.dk-hostmaster.dk/)

Or we can use the command line:

```bash
$ dig +nocmd +noall +answer ns eksempel.dk
eksempel.dk.            0       IN      NS      auth02.ns.dk-hostmaster.dk.
eksempel.dk.            0       IN      NS      auth01.ns.dk-hostmaster.dk.
auth02.ns.dk-hostmaster.dk. 0   IN      A       193.163.102.24
auth01.ns.dk-hostmaster.dk. 0   IN      A       193.163.102.11
```

## Appendix

- Required amount of name servers as outlined in [the Name Service Specification](https://github.com/DK-Hostmaster/dkhm-name-service-specification#required-amount-of-name-servers)
- Required responsiveness for name servers as outlined in [the Name Service Specification](https://github.com/DK-Hostmaster/dkhm-name-service-specification#required-responsiveness)
