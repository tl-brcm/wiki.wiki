#2023-12-18 #siteminder #oauth #oidc

---
## Pre-requisites
- Ensure you have SiteMinder Policy Server and Web Agent version 12.8.04 or higher.
- A 64-bit Operating System (Windows or Linux) is required.
- Java version 1.8 or higher is necessary.
- Session store is enabled from policy server

**Note:** If your SiteMinder version is below the required level, please upgrade by following these steps. If assistance is needed, feel free to contact our Support team.
- [Upgrade Policy Server Instructions](https://techdocs.broadcom.com/us/en/symantec-security-software/identity-security/siteminder/12-8/upgrading/in-place-upgrade/upgrade-policy-store.html)
- [Upgrade Access Gateway Instructions](https://techdocs.broadcom.com/us/en/symantec-security-software/identity-security/siteminder/12-8/upgrading/in-place-upgrade/upgrade-access-gateway.html)

## Implementation Steps
### Creating an Authorization Provider
1. Access the SiteMinder Policy Admin UI. Navigate to Federation → OpenID Connect → Authorization Provider → Create Authorization Provider.
2. Add the desired user directory for authentication and authorization. (Refer to the attached image for guidance)
   ![[attachments/Pasted image 20231218190451.png]]
3. Set your Access Gateway base URL as the Authorization Server Base URL. 
4. For the Authentication URL, append `/affwebservices/secure/secureredirect` to your Authorization Server Base URL. Example: `https://sps2.demo-broadcom.com/affwebservices/secure/secureredirect` (see image for reference).
   ![[attachments/Pasted image 20231218190554.png]]
5. Select your preferred signing certificate. Choose RS256 as the algorithm and ensure both JWT and ID token are signed.
6. Avoid token encryption for this Proof of Concept (POC).
7. Retain default settings and click the ‘save’ button. You should see an Authorization Provider created as illustrated below.
   ![[attachments/Pasted image 20231218190855.png]]

### Creating an OIDC Client
1. In the SiteMinder Policy Admin UI, go to Federation → OpenID Connect → Clients → Create Client.
2. Assign a unique name to the client. Avoid using spaces in the client name to prevent URL encoding issues later.
3. Disable user consent and do not enable PKCE for this POC.
4. The remaining settings can be adjusted as shown in the image below.
   ![[attachments/Pasted image 20231218191100.png]]
5. Add your OIDC Relying Party URL to the redirect URI. This is typically provided by your application team.
   ![[attachments/Pasted image 20231218191228.png]]
6. After saving, ensure the client status is ‘enabled’.
   ![[attachments/Pasted image 20231218191359.png]]

### Testing OIDC Functionality
To test OIDC, simply navigate to the following URL in your browser:
`https://sps2.demo-broadcom.com/affwebservices/CASSO/oidc/testoidc/jwks`

You should see an output similar to the following:
```json
{"keys":[{"kty":"RSA","e":"AQAB","use":"sig","kid":"000efa20-ba86-1565-8d8c-04210a242020","n":"key-gr_23MYvOD9_JHHrDn_zvmzQOQNCShZmhFdzlw"}]}
```

### Creating a Policy
Create a realm and rule to protect the URI `/affwebservices/secure/secureredirect`.
![[attachments/Pasted image 20231218191546.png]]
![[attachments/Pasted image 20231218191607.png]]
![[attachments/Pasted image 20231218191628.png]]

### Testing the Authorize and Token Service
Initially, test the OIDC server side configuration using a REST Client like Postman, rather than integrating directly with the Relying Party.

1. Obtain an SMSESSION by logging into any protected resource within your organization and extract the SMSESSION.
2. Get the Authorization code by calling the service as shown below:
```bash
curl --location 'https://sps2.demo-broadcom.com/affwebservices/CASSO/oidc/testoidc/authorize?client_id=0006f643-ad21-157f-8d8c-04210a242020&response_type=code&state=dfa3dfds&redirect_uri=https%3A%2F%2Fssp-215.demo-broadcom.com%2Fdefault%2Foauth2%2Fv1%2Frp%2Fcallback&scope=openid%2B' \
--header 'Cookie: SMSESSION=your_SMSESSION'
```

**Note:**
- Replace `SMSESSION` with your own SMSESSION.
- The `client_id` should match the ID obtained from SiteMinder when creating the client.
- The `state` can be any random string.
- The `redirect_uri` must match the one specified when creating the client.

Upon a successful API call, a 302 HTTP response with a Location response header should be received.

1. Extract the `code` and `state` parameter for the next call.

2. Initiate a call to the `token` service, as shown in the example below:
```sh
curl --location --request POST 'https://sps2.demo-broadcom.com/affwebservices/CASSO/oidc/testoidc/token?grant_type=authorization_code&code=ZTk5Y2Q0MDktNjAzNS00YzgwLWJhNjAtNmNhZWRiYTJlZDQzLUw5eGpOTC9LUkg4RGdpYWk4NVI3UENNMWZXcz0%3D&state=dfa3dfds&redirect_uri=https%3A%2F%2Fssp-215.demo-broadcom.com%2Fdefault%2Foauth2%2Fv1%2Frp%2Fcallback' \
--header 'Cookie: SMSESSION=your_SMSESSION'
```
**Note:**
- Replace `SMSESSION`, `code`, and `state` as per your earlier API call.
- Ensure the `redirect_uri` is consistent with what was specified when creating the client.

    A successful call should return both the access token and ID token in JSON format, as shown below:

```json
{
    "access_token": "eyJraWQiOiIwMDBlZmEyMC1iYTg2LTE1NjUtOGQ4Yy0wNDIxMGEyNDIwMjAiLCJ0eXAiOiJhdCtqd3QiLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJjbj1uYnJ1Y2Usb3U9RW1wbG95ZWVzLG89ZGVtb2NvcnAsYz11cyIsImF1ZCI6IjAwMDZmNjQzLWFkMjEtMTU3Zi04ZDhjLTA0MjEwYTI0MjAyMCIsInNjb3BlIjoib3BlbmlkIiwiaXNzIjoiaHR0cHM6XC9cL3NwczIuZGVtby1icm9hZGNvbS5jb20iLCJleHAiOjE3MDI4ODc5OTIsImlhdCI6MTcwMjg4NzY5MiwiY2xpZW50X2lkIjoiMDAwNmY2NDMtYWQyMS0xNTdmLThkOGMtMDQyMTBhMjQyMDIwIiwianRpIjoiTlRWak9XTTVZVEF0WVROaU9TMDBNekJrTFRsbE1EQXRaR0V3WkRJeFlqQmxOamszTFU0M2RIVXhNRUlyTlcxMUswczNlR2RPU1ZKMVZtdFJXbEUxUlQwPSJ9.DedYFTkrPgFTB4P5XKMsK2-0rO8NQlCrj1pQ5M2gL3pJp_1Kc3nYvgdgM1otClN73mOL1M1fgkyk_UF9dD-hPiQX0ej9p3hd7gnhEts5g9__1-FKxbosG98Dcw2lB8aPNwRFOXcPRopUVAuCkRjNSwuU0ug-DXlZ7hrixJYdGlr1MDiiNYrlu5ci4lLJKFahOsH2f6gk0nBc5UbAYGvVr5jacOMevVxMCwmg6y3lNjVenaWJrDW9WcRgoOMnDhsgEoZkFAxUA3uwCGzegkdMTXc256BXSrXjqD6MantyYWpNUe7EJVp41nj4nAKK9jGG5u_Y_e6FbSRUsLjRUvd_DA",
    "refresh_token": "YmZhNjliMTUtYmQwMi00MzU1LTlkZGItYTNmMDYxMzEwMzk3LXFsMno4R3RkVmxBaE9CdlowbGg0TlV5aXg0Yz0=",
    "id_token": "eyJraWQiOiIwMDBlZmEyMC1iYTg2LTE1NjUtOGQ4Yy0wNDIxMGEyNDIwMjAiLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJjbj1uYnJ1Y2Usb3U9RW1wbG95ZWVzLG89ZGVtb2NvcnAsYz11cyIsImF1ZCI6IjAwMDZmNjQzLWFkMjEtMTU3Zi04ZDhjLTA0MjEwYTI0MjAyMCIsIlNlc3Npb25Ub2tlbiI6InFzUXNLS1c2TGtoblFLY3lDZEpSUzQ0TEQrR25BTnlrSUJZSVpWNG52UTU1K0tpVU95SGhCTCtWclNYYXJmM3BVdEtWTmhPN2JtSW1rQWZ1ZndTNFhKbUlUUXNaa05KOENRaFlEQUtRaEYwbHdKb3BsM2JVOFg3SWh2UjFUQUl0ZG9wamtwam9SNll6anpxeTh4Y0tieStrUnNTQ1kyUkFoV2lcL2VLNXpIbDNLM1BvcjNjNnBnWXQrR2NVSm9BOEJWVFhuQnROTExBUmZrTVhUSVg3ZEdyMnprN2o5R0pwQjBIeTlMc2ZqM0VsWmlaN1lYRk5XeUZKWFBROU1TSGNJNlpTbGU1dUgxcm5oUkJUdUN6MU5hVmRxQmZJMlFnXC9BZDluZnZnd1JPcTBuTWRTV3N4bnh5ZkFVczN4eTArS1hKYlc1bHFob0Zzem5TYXlQMzRpSmlEbm11S21mYXhqeFZyTmwwTDlIQ3N1SEpETWpcL1lQNkhORjc0RkJnZmV0Z2lLVkdCNWpYbmtnTERXME9aekxvVUNQaUI0WU1FOVliUnFhKzBNbTJZV09tZjVlR3VJNSt6dm1cL1wvRmI0MGEwOGFtMVFIRHpvZjhVWVorSWQ2cHArcDJVXC9ib2xmVGYwdlwvZE9sNUpmeDRzU0JEazhrbHJKMWFiNHltc3RWTUlRaW1UVGp0T3RkZzdHemJpeDFnWUsxRlJjc3o4RktlY2M1anZtalgybFZ6cTVrMWlqckVsUWZoSlNWdVFLRlFwWTVlTFd1U2VQbjdpazNjSWJleFVLSXFDM1pmMndKQ1MwbFl5WVlIdHhQSDBoQ3p5YU5CenVLXC8wckFzRjdpN01NR3EySnV3R1JTblwvREFFWWVadVpVaURhOVFDVnRPemdMSGFzWUFOZ1AzVnhVZUxGK0NZTkNyeTQ5ZFR0ZzZ4VzNZczFGODRvc3BRYjdsbGNWaWJhcldtbUlTZ2hSQ093bk5lTEMxQjhIdVR1ZGFGUW5ybkE1Y2RsSFNTaWV6M1BOSlZXaDdaVXZhWVc5S2J5bytlTXhCbzd0WlFYV21RQTZDSmh4WnF1WXNldXFxZE1oWHVcL1IxYythS1dDWm02NmYrTkhFbXhRRVo0NHRPd3JDdDh0V3h5RHRCZmE0eE5CRG5kbDNqakF6a2hFRW1VaFNDQm9ITFhOYjA4Z04wZWN6Q2xjaUtqY1F5bTJQc21qc2NVVXdzbW5TMmFudWc4aUFrbTExZklKcmF6Q3JnYytNVWpxY0pnTmhzUnAwbXpENkJQTVFZMjB2dDNrd1RZdUlVTnFSY1k5N25WMlJuWFJPOFVmcm13T0t2MnFHTjE3VVM4OFJHQTR0ZUxNZEdlOEZwdUdoQU12eHhQbGdDdTByZU42ZGttdjdIOFlCYnpCVU1TNWVVRWRoQVF3VFBmdDl3SkVFc1VcL0tNYmgyZVR2ckciLCJhdXRoX3RpbWUiOjE3MDI4ODQ4NDYsImlzcyI6Imh0dHBzOlwvXC9zcHMyLmRlbW8tYnJvYWRjb20uY29tIiwiZXhwIjoxNzAyODg3OTkyLCJpYXQiOjE3MDI4ODc2OTJ9.cyVsy6VskSEfBeBj5ET43eREA4U1qhVhHZb0LoM4vvymIXjaFMRJQ2KD2iGx_NUIaRt3WfjbpcPU1MdtGydigYoH7rD6FQSiflh65nycdAu5L9G4EjYJqjeq5bmfZYtvz_RkaBPxxSnVUAsGSTA2ECYSMPCLpvVeCgWyD78cpNHMyman_pG_Ta0m0EHUqdH5Kp0IUtfUKXPniHpiLHNlY99S2zo9kH27sE_LwZ9SmWkHM3ueNz7Nq4FK2XhF5ZUgOIVA8qx1iDDxjhZxsNiUFkjB34n73s8ITJV5DikExyVvbT-5K9m2Xc94PaM8JemMgR4-bnJen75Xa4bSXzDsVw",
    "expires_in": 300,
    "token_type": "Bearer"
}
```

If you use any token decoder website, such as [jwt.io](https://jwt.io/), you can easily view the user's subject claim and scope. Regarding the Relying Party (RP), they should be able to validate the token using the public key obtained from the JWKS URL, or alternatively, the key provided by the OpenID Connect (OIDC) Provider.

### Next Steps
After successful testing, please collaborate with the application development team to facilitate integration.

### About Authentication Hub
Authentication Hub serves as an OIDC provider and offers a streamlined solution for setting up OIDC and its integration. For a Proof of Concept (POC), please contact our support team to deploy Authentication Hub.
