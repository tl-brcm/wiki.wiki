## Intro
This document guides you how to configure VIP Auth hub for connectID integration. Auth hub is the the RP, ConnectID is the Identity Broker. We are using ConnectID as an external IDP and for  2nd factor authenticaiton. 

The VIP Auth Hub currently is not able to generate Push Authorization Request (PAR) and hence a proxy in between is required. In this POC the VIPAH does not directly interact with ConnectID but via a proxy, which will be explain one of the sections here. 

## Create Identity Provider
In VIP AH, creata a new IDP, Example payload as below
```json
{
    "idpName": "Connect ID Proxy",
    "idpType": "openid",
    "domainName": "connect-id.com.au",
    "jitEnabled": false,
    "verifyCertAlias": null,
    "samlMDidpPostBindingURL": null,
    "samlMDidpRedirectBindingURL": null,
    "samlAuthnRequestBinding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST",
    "idpTokenSubjectClaim": "sub",
    "idpSubjectClaimSource": "token",
    "spMappingAttribute": "",
    "subjectAllowedInRequest": false,
    "forwardACR": false,
    "oidDiscoveryUrl": "https://connect-id.com.au/auth/realms/iamdemo/.well-known/openid-configuration/.well-known/openid-configuration",
    "oidAuthorizeEndpoint": "https://brcm.asuscomm.com:7443/rp/authorize?authorisationServerId=abd2a7e0-ebdf-4302-b059-d8878d1ef41a",
    "oidTokenEndpoint": "https://brcm.asuscomm.com:7443/rp/token",
    "oidUserInfoEndpoint": "https://connect-id.com.au/auth/realms/iamdemo/protocol/openid-connect/userinfo",
    "oidJwksEndpoint": "https://connect-id.com.au/auth/realms/iamdemo/protocol/openid-connect/certs",
    "oidRequestedScope": "openid",
    "oidClientId": "vip-auth-hub-215",
    "oidClientSecret": "secret",
    "oidIgnoreSSL": false,
    "oidSignatureValidationStrategy": "jwks",
    "verifySignature": false,
    "validateIdpMappingRequired": false,
    "useCustomAmrClaim": false,
    "customAmrClaim": null,
    "customAmrMappings": {},
    "idpAmrAuthoritativeForPolicyObligations": false,
    "defaultAmr": "",
    "acrAllowedInRequest": false,
    "defaultAcrMappingInRequest": null,
    "acrRequestMapping": {},
    "idpClaimsMapping": [],
    "autoInlineEnrollment": false,
    "issuer": "https://connect-id.com.au/auth/realms/iamdemo",
    "status": "active",
    "description": "Mock Bank C for testing - Sandbox",
    "zeroFootPrint": "none",
    "ignoreSSLValidation": true,
    "sslVerifyCertAlias": null,
    "readTimeoutMillis": "10000",
    "connectTimeoutMillis": "10000",
    "itDecryptionSource": "none",
    "itDecryptionKeyAlias": null,
}
```


Please take note that `brcm.asuscomm.com:7443` is the connect-id proxy's domain and port. Change this to your own. 

## Start the connectID proxy
Get the `connectid-proxy.tar.gz` file, uncompress it. and run below command to install the packages. 
```sh
npm install
```

If you encounter error during the npm install, verify the version of your nodejs
```sh
❯ npm -v
10.2.0
```

Or follow the README.md instruction in the folder to set your own github access token to read the repo. 

Verify `src/config.js` and `src/connectid-proxy` and make sure the below hosts are replaces to your own environment. 
1. brcm.asuscomm.com --> This should be your own server that runs the connectid-proxy
2. ssp-215.demo-broadcom.com --> This should be your own SSP instance's hostname. 


Start the server by running 
```sh
npm start
```

### Configure VIP AH Policy 
For the convenience of POC, you can directly configure the Admin UI policy, by adding a rule that match only users from development group. For example
```json
{
            "id": "b7aa158d-e553-4f18-b70c-b895d1b2f54f",
            "conditions": {
                "principal": {
                    "group": {
                        "operator": "in",
                        "value": [
                            "30d2b40f-cc0e-463d-aca5-a00c3927d405/Development"
                        ]
                    }
                },
                "action": {
                    "operator": "in",
                    "value": [
                        "authenticate"
                    ]
                }
            },
            "result": {
                "effect": "allow",
                "reAuthenticate": "false",
                "obligations": [
                    "PASSWORD:1",
                    "IDP/0f338211-89f6-4c51-813c-a5381105aa06:2"
                ],
                "msg": "Test user for ConnectID",
                "mfaFrequency": "OnceForTrustedDevice"
            }
        },
```


Test the access by accessing the admin UI and you should be prompt for 2nd factor auth from IDP. 


### Flow

1. Initiate PAR Request
![[attachments/Pasted image 20240403181646.png]]
2. Auth success and gets access token
   ![[attachments/Pasted image 20240403182653.png]]
3. Verify and Consume token. 