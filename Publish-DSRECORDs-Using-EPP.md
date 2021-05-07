# Publish DSRECORDs Using EPP

## Introduction

The steps of this guide are the following.

1. Authenticate towards the DKH Hostmaster EPP service
1. See information on domain name if any DSRECORDS are present
1. Add DSRECORDs
1. See information on domain name if any newly added DSRECORDS are present
1. Check zone for DSRECORDs

The guide expects familarity with DNS, EPP and DNSSEC.

## Authenticate towards the DKH Hostmaster EPP service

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

- `secDNS-1.1`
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

## See information on domain name if any DSRECORDS are present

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
                    <domain:hostObj>auth01.ns.dk-hostmaster.dk</domain:hostObj>
                    <domain:hostObj>auth02.ns.dk-hostmaster.dk</domain:hostObj>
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

No DSRECORDs are defined, thet would be included in the `<extension>` part if they where defined.

The `domain info` command is described in details in [the EPP Service Specification](https://github.com/DK-Hostmaster/epp-service-specification#domain-info).

## Add DSRECORDs

Then we are ready to add the DSRECORDs.

This is done using the `domain update` command.

Our EPP Domain Update request:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<epp xmlns="urn:ietf:params:xml:ns:epp-1.0">
  <command>
    <update>
      <domain:update xmlns:domain="urn:ietf:params:xml:ns:domain-1.0">
        <domain:name>eksempel.dk</domain:name>
        <domain:add/>
        <domain:rem/>
        <domain:chg/>
      </domain:update>
    </update>
    <extension>
      <secDNS:update xmlns:secDNS="urn:ietf:params:xml:ns:secDNS-1.1">
        <secDNS:add>
          <secDNS:dsData>
            <secDNS:keyTag>43336</secDNS:keyTag>
            <secDNS:alg>8</secDNS:alg>
            <secDNS:digestType>4</secDNS:digestType>
            <secDNS:digest>a03f4833d7df11ebd803f174795db23cb91369bfe355e58f56f18698fc426b45c7182bfbcc07f5be776896a281c4b2a1</secDNS:digest>
          </secDNS:dsData>
        </secDNS:add>
      </secDNS:update>
    </extension>
    <clTRID>83f11a33a58b63735eb5974a6681c852</clTRID>
  </command>
</epp>
```

Here we specify:

- `keyTag` a key to describe our DSRECORD
- `alg` the algorihm used
- `digestType` the algorithm used for the digest
- `digest` the digest

Our EPP Domain Update response:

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

This step can be repeated with new DSRECORDs until the maximum number of DSRECORDs are reached.

The `domain update` command is described in details in [the EPP Service Specification](https://github.com/DK-Hostmaster/epp-service-specification#add-dsrecords).

## See information on domain name if any newly added DSRECORDS are present

To see if change we are about to make is viable we query the information on the domain name using the `domain info` command.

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
        <extension>
            <dkhm:registrant_validated xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-4.3">1</dkhm:registrant_validated>
            <secDNS:infData xmlns:secDNS="urn:ietf:params:xml:ns:secDNS-1.1">
                <secDNS:dsData>
                    <secDNS:keyTag>43336</secDNS:keyTag>
                    <secDNS:alg>8</secDNS:alg>
                    <secDNS:digestType>2</secDNS:digestType>
                    <secDNS:digest>4c34d752d17e1e5c32284077cb800a61b2094c8b1c4f8d666efe844a124b738f</secDNS:digest>
                </secDNS:dsData>
                <secDNS:dsData>
                    <secDNS:keyTag>43336</secDNS:keyTag>
                    <secDNS:alg>8</secDNS:alg>
                    <secDNS:digestType>4</secDNS:digestType>
                    <secDNS:digest>a03f4833d7df11ebd803f174795db23cb91369bfe355e58f56f18698fc426b45c7182bfbcc07f5be776896a281c4b2a1</secDNS:digest>
                </secDNS:dsData>
            </secDNS:infData>
            <dkhm:autoRenew xmlns:dkhm="urn:dkhm:params:xml:ns:dkhm-4.3">true</dkhm:autoRenew>
        </extension>
        <trID>
            <clTRID>6f6908f6c5b54f647a9db9ee10dfd749</clTRID>
            <svTRID>F5CF0900-AF35-11EB-8CDE-29B35F504B00</svTRID>
        </trID>
    </response>
</epp>
```

As you can see we now have two DSRECORDs provisioned (added) to the registry for use.

The `domain info` command is described in details in [the EPP Service Specification](https://github.com/DK-Hostmaster/epp-service-specification#domain-info).

## Check zone for DSRECORDs

We will have to wait until the zone is updated with our newly uploaded DSRECORDs, this is done every _few_ minutes.

We can check using the web-tool zonemaster, available at: [zonemaster.dk-hostmaster.dk](https://zonemaster.dk-hostmaster.dk/)

Or we can use the command line:

```bash
$ dig DS eksempel.dk +short
43336 8 2 4C34D752D17E1E5C32284077CB800A61B2094C8B1C4F8D666EFE844A 124B738F
43336 8 4 A03F4833D7DF11EBD803F174795DB23CB91369BFE355E58F56F18698 FC426B45C7182BFBCC07F5BE776896A281C4B2A1
```

## Appendix

- DK Hostmaster only supports DS, not DNSKEY as outlined in [the EPP Service Specification](https://github.com/DK-Hostmaster/epp-service-specification#dnssec)
- Supported DNSSEC algorithms are listed in [the Name Service Specification](https://github.com/DK-Hostmaster/dkhm-name-service-specification#supported-dnssec-implementations)
