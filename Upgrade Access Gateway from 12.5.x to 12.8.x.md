#siteminder #upgrade #2023-12-19 

---

## Pre-requisites
- **Note**: Direct upgrade is not possible if you are running Access Gateway at version 12.5. The recommended approach is to perform a new installation of the Access Gateway and then migrate settings and configurations from the old version.
- Ensure a 64-bit Operating System, such as RHEL8 or CentOS8, is in use.

## Steps for Upgrade

### 1. JDK Installation and Patching
- Install JDK8.
- Patch JCE if your JDK version is older than 1.8.161.

### 2. Backup
- Backup your existing Access Gateway folder.

### 3. New Installation
- Install the new Access Gateway following the documentation [here](https://techdocs.broadcom.com/us/en/symantec-security-software/identity-security/siteminder/12-8/installing/install-access-gateway.html).
  - **Important**: Ensure the installation path matches your existing Access Gateway path (e.g., `/opt/CA/secure-proxy`).

### 4. Configuration Migration
- **Before Starting Web Agent**: 
  - Migrate SSL certificates and keys from the original Access Gateway folder to the newly installed folder.
  - For the HTTPD server, copy and replace the following files:
    - `httpd.conf`
    - `http-ssl.conf`
    - `WebAgent.conf`
    - `SmHost.conf`
  - For the Proxy Engine, copy and replace the `server.conf` file.
    - **Note**: Update the `server.conf` to use TLS 1.1 and 1.2 instead of TLS 1.0.
  - Replace all log configuration files and traces for both HTTPD and Proxy Engine.
  - Update the `apachectl` script to point the HTTP executable to the existing HTTPD.
  - Update the `env.sh` file to set `FIPS_MODE=COMPAT`.

### 5. Tomcat/WebApps/Affwebservices Configuration
- In the `tomcat/webapps/affwebservices` folder:
  - Copy the logging configuration from the old folder to `/WEB-INF/classes/LoggerConfig.properties`.
  - Replace `affwebservices.properties` with the file from the old folder in `/WEB-INF/classes/affwebservices.properties`.

## Testing SAML Service
- Start the Access Gateway.
- Test the SAML IDP initiated SSO endpoint using a curl command.
