## Introduction
This guide demonstrates how to set up Single Sign-On (SSO) for Jasper Server using SiteMinder.

## Background
Jasper Server Pro 9.0 is a Spring Boot application deployed in Tomcat and supported by Spring Security. There are two ways to set up SSO for Jasper Server with SiteMinder:
1. Via a Filter, which requires custom coding.
2. Via out-of-the-box (OOTB) OAuth support.

We are choosing the second approach because it requires no custom coding and is better supported by both sides.

## Prerequisites
- SiteMinder 12.8.06 or above
- Jasper Server Pro 9.0 or above

## Setting Up SiteMinder as an OIDC Provider
Follow the guide [here](https://techdocs.broadcom.com/us/en/symantec-security-software/identity-security/siteminder/12-8/configuring/use-siteminder-as-openid-connect-provider/configure-siteminder-as-openid-connect-provider.html) to set up SiteMinder as an OIDC provider.

If you do not have session store enabled, follow the guide [here](https://techdocs.broadcom.com/us/en/symantec-security-software/identity-security/siteminder/12-8/installing/install-a-policy-server/configure-ldap-directory-servers-as-policy-session-and-key-stores.html).

Create an authorization provider, ensuring the "Use Secure Authentication URL" checkbox is checked and use the following as your authentication URL:
```
https://<access_gateway>/affwebservices/secure/secureredirect
```
![[attachments/Pasted image 20240621135729.png]]

Create a signing certificate.
![[attachments/Pasted image 20240621135737.png]]

Configure your claim mapping, ensuring you have the attributes that map to the following fields for later use:
- User ID
- Display Name
- Email
- Organization ID
- Roles

Add these mapped claims to your profile scope.
![[attachments/Pasted image 20240621135754.png]]


Next, create an OIDC client. You can check the "Disable User Consent" checkbox if it's not required. Choose "Confidential" as the client app type and "POST" as the auth type.

Select the authorization server you just created from the dropdown and ensure you check the "profile" scope.

For grant type, check "Implicit" as well.

![[attachments/Pasted image 20240621135707.png]]

For the redirect URL, use:
```
https://<jasper_server_host>/jasperserver-pro/oauth
```

Save the changes.

Next, create an authentication policy to protect the "/affwebservices/secure/secureredirect" URL and a rule to allow users to access this URL from your user store.


## Configuring Jasper Server as an OIDC Client
Follow the guide [here](https://community.jaspersoft.com/documentation/jasperreports-server/tibco-jasperreports-server-authentication-cookbook/v900/jasperreportsserver-auth-cookbook-_-oauth-_-oauth-introduction/) for the configuration. However, there are a few important points to note:
- Ensure "spring.security.oauth2.client.registration.oidc.scope" includes `profile` as the scope.
- The "spring.security.oauth2.user.attributes.mapping.roles" must point to a claim that has value in your LDAP, preferably a multi-valued attribute. This attribute will authorize you to the app as a user or admin.
- - The token URI, issuer URI, JWKS URI, and authorize URI must point to the ones from your OIDC client creation screen in the SiteMinder Admin UI.
	- ![[attachments/Pasted image 20240621135543.png]]
- Ensure your Jasper Server listens on TLS ports and has a valid certificate for OAuth redirects. You can configure your Tomcat server or have an Nginx in front of Tomcat to achieve this.
- Add the SiteMinder access gateway's certificate to your JVM trust store. You can add the following in your `tomcat_home/bin/setenv.sh`:
    ```sh
    export CATALINA_OPTS="$CATALINA_OPTS -Djavax.net.ssl.trustStore=$JAVA_HOME/lib/security/cacerts -Djavax.net.ssl.trustStorePassword=changeit"
    ```

Restart the tomcat server after the change and access the URL. 

Sample oauth-clientconfig.properties file

```properties
#

# Copyright (C) 2005-2023. Cloud Software Group, Inc. All Rights Reserved. Confidential & Proprietary.

# Licensed pursuant to commercial Cloud Software Group, Inc End User License Agreement.

#

  

# The ID that uniquely identifies the ClientRegistration.

spring.security.oauth2.client.registration.oidc.registration-id=oidc

  

# The client identifier.

spring.security.oauth2.client.registration.oidc.client-id=000ee5da-5902-1674-ae4c-000c0a242020

  

#The client secret.

spring.security.oauth2.client.registration.oidc.client-secret=xxx

  

#The authentication method used when authenticating the client with the authorization server.

spring.security.oauth2.client.registration.oidc.client_authenticationMethod=client_secret_post

  

# The client’s registered redirect URI that the Authorization Server redirects the end-user’s user-agent

# to after the end-user has authenticated and authorized access to the client.

# for example: http://localhost:8080/jasperserver-pro/oauth

# check filterProcessesUrl below

spring.security.oauth2.client.registration.oidc.redirect-uri=https://brcm.asuscomm.com/jasperserver-pro/oauth

  

# The scope(s) requested by the client during the Authorization Request flow, such as openid, email, or profile.

spring.security.oauth2.client.registration.oidc.scope=openid,profile,phone,email

  

# The Authorization Endpoint URI for the Authorization Server.

spring.security.oauth2.client.registration.oidc.authorization-uri=https://sps2.demo-broadcom.com/affwebservices/CASSO/oidc/jasper-server/authorize

  

# the URI where this Filter will process the authentication requests

spring.security.oauth2.client.registration.oidc.filterProcessesUrl=/oauth

  

# The Token Endpoint URI for the Authorization Server.

spring.security.oauth2.client.provider.oidc.token-uri=https://sps2.demo-broadcom.com/affwebservices/CASSO/oidc/jasper-server/token

  

# The URI used to retrieve the JSON Web Key (JWK) Set from the Authorization Server,

# which contains the cryptographic key(s) used to verify the JSON Web Signature (JWS) of the ID Token

# and optionally the UserInfo Response.

spring.security.oauth2.client.provider.oidc.jwk-uri=https://sps2.demo-broadcom.com/affwebservices/CASSO/oidc/jasper-server/jwks

  

# The issuer-uri property points to the base Authorization Server URI, which can also be used to verify the iss claim as an added security measure.

spring.security.oauth2.client.provider.oidc.issuer-uri=https://sps2.demo-broadcom.com/affwebservices/CASSO/oidc/jasper-server

  

# URL where the login page can be found

spring.security.oauth2.jrs.entrypoint=https://brcm.asuscomm.com/jasperserver-pro/oauth2/authorization/oidc

  

# logoutUrl URL to which the user is redirected on logout

# use OAUTH_IDTOKEN_CONSTANT as a placeholder to be replaced with id token in logout url

spring.security.oauth2.jrs.logouturl=https://sps2.demo-broadcom.com/affwebservices/CASSO/oidc/jasper-server/revoke

  

# define mapping of attributes in OAuth2AuthenticationToken

spring.security.oauth2.user.attributes.mapping.name=sub

spring.security.oauth2.user.attributes.mapping.display-name=family_name

spring.security.oauth2.user.attributes.mapping.email=email

spring.security.oauth2.user.attributes.mapping.organization-id=departmentNumber

  

# delimiter to identify org hierarchy, for example: mainorg1 | childorg2 | suborg3

spring.security.oauth2.user.attributes.mapping.org-delimiter=\\|

spring.security.oauth2.user.attributes.mapping.roles=carLicense

  

# define prefix of attribute name to identify profile attributes

spring.security.oauth2.profile.attributes.prefix={profileAttributeKeyPrefixInToken}

  

# default tenantId and tenantName to consider if organization is missing in OAuth token

spring.security.oauth2.external.tenant.defaultOrganization=dept_2

  

# map external role to internal role

# To map to an internal role at the organization level, append |* to the name of the internal role,

# To map to an internal role at the system (null) level, do not modify the internal role name

spring.security.oauth2.external.user.organizationRoleMap={\

\"EXTERNAL_USER_ROLE_1\": \"INTERNAL_USER_ROLE\",\

\"EXTERNAL_USER_ROLE_2\": \"ORG_LEVEL_ROLE|*\"\

}

  

# If the username is in adminUsernames list, assign the user internal roles from defaultAdminRoles

# A list of usernames granted internal administrator privileges in JasperReports

# Server. The username values must exactly match the usernames authenticated and returned by the external

# authority.

spring.security.oauth2.external.user.adminUserNames=username1@domain.com,username2@domain.com

  

# A list of JasperReports Server internal roles. These are assigned to every

# user in the list of adminUserNames.

spring.security.oauth2.external.user.defaultAdminRoles=ROLE_USER,ROLE_ADMINISTRATOR

  

# A list of JasperReports Server roles assigned to every user not in the

# list of adminUserNames.

spring.security.oauth2.external.user.defaultInternalRoles=ROLE_USER
```
