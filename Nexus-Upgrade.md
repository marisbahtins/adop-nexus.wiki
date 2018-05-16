# Introduction
This wiki page provides upgrade plan and steps to upgrade Nexus in ADOP/E.

**Current Version**: 2.11.3-01<br/>
**Upgraded Version**: 3.7.1

# High-Level Plan
* Upgrade from version 2.11.3-01 to 2.14.5
* Deploy Nexus v3.7.1 container on ADOP/C
* Enable the upgrade capabilities in both version 2 and version 3
* Perform the upgrade using Data transfer

## Upgrade from version 2.11.2-06 to 2.14.5
Steps -
* Redeploy Nexus using version 2.14.5 (docker image: accenture/adop-nexus:0.1.4)
   1. ...

## Deploy Nexus v3.7.1 container on ADOP/C
Steps - 
   1. SSH on your ADOP/C
   2. _cd_ to your root _adop-docker-compose_ folder and create _docker-compose.nexus3.yml_ file paste content below:<br/>
```
nexus3:
    container_name: nexus3
    restart: always
    image: dockerhub.accenture.com/maris.bahtins/adop-nexus:13
    net: ${CUSTOM_NETWORK_NAME}
    volumes:
        - nexus_sonatype_work:/nexus-data
    ports:
        - "8082:8081"
    environment:
        NEXUS_BASE_URL: "http://${PRIVATE_IP}:8082/nexus3"
        NEXUS_CONTEXT: "nexus3"
        NEXUS_ADMIN_PASSWORD: "${INITIAL_ADMIN_PASSWORD_PLAIN}"
        LDAP_SEARCH_BASE: "${LDAP_FULL_DOMAIN}"
        LDAP_ENABLED: "true"
        LDAP_URL: "ldap"
        LDAP_BIND_DN: "${LDAP_ADMIN},${LDAP_FULL_DOMAIN}"
        LDAP_BIND_PASSWORD: "${LDAP_PWD}"
        LDAP_USER_PASSWORD_ATTRIBUTE: "userPassword"
        LDAP_USER_BASE_DN: "${LDAP_USER_BASE_DN}"
        LDAP_GROUP_BASE_DN: "${LDAP_GROUP_BASE_DN}"
```
   3. Run these commands in your shell
```
export PRIVATE_IP=$(curl http://instance-data/latest/meta-data/local-ipv4)
source ./conf/env.provider.sh
source credentials.generate.sh
source env.config.sh
docker-compose -f docker-compose.nexus.yml up -d
```
   4. To access Nexus3 you have to add 8082 port in your security group temporary. Nexus3 Url: http://##your-adop-c-private-ip##:8082/nexus3

## Enable the upgrade capabilities in both version 2 and version 3
Steps -
* In version 2, enable the _Upgrade: Agent_ capability to open the connection for the _upgrade-agent_.
  Follow these steps:

   1. Click to expand _Administration_ in the left-hand panel.
   2. Click the _Capabilities_ menu item to open the respective screen.
   3. Click the New button to access the Create new capability modal.
   4. Select _Upgrade: Agent_ as your capability _Type_.
   5. Click Add to close the modal and add the capability.
   6. Copy and save the _Access Token_ found on the Status tab for your new capability. You need it to configure the Upgrade tool in version 3.<br/>

  In the lower section of the _Capabilities_ interface, the repository manager acknowledges the upgrade-agent as _Active_.
* In version 3, enable the _Upgrade_ capability to open the connection for the upgrade-agent and access the Upgrade tool.

  Follow these steps:
    1. Click _Capabilities_ in the System section of the _Administration_ main menu to open the Capabilities feature view.
    2. Click Create capability.
    3. Select _Upgrade_, then click _Create capability_ to enable the upgrade capability.

## Perform upgrade using Data Transfer Methods 
Steps -
   1. In version 3, go to the _Administration_ menu.
   2. Select _Upgrade_ located in the _System section_ of the _Administration_ main menu to open the wizard.
   3. In the _Overview_ screen, click Next to begin.
In the Agent Connection screen, provide the IP URL of Nexus 2 (example: <ip address>:8081/nexus) and the Access Token copied from Nexus 2 Upgrade: Agent capability Status tab (same token you noted earlier). Click Next.
In the Content screen, select the following and click Next.
Repository configuration and content (this includes user accounts and associated security settings)
Server configuration

# Issues
## Outstanding issues
  1. View privileges are missing on the migrated repositories.
   * Known issue as per https://issues.sonatype.org/browse/NEXUS-12222
   * Artifacts can still be downloaded but not browsable from the UI

## Issues encountered during upgrade
  ?? 1. Error when updating the Upgrade: Agent capability in Nexus 3.
Cause: Nexus is not able to create the repository schema for migrated agent db because of disk quota exceeded error.
Resolution: Do not use EFS.
  ?? 2. When using ELB URL for the upgrade, error "Request failed during failure mode: HTTP 502 Bad Gateway" encountered for some of the repositories.
Resolution: Use IP url during the actual upgrade.

Useful links:<br/>
https://help.sonatype.com/display/NXRM3/Upgrading#Upgrading-Upgradingfrom2.xto3.y
https://help.sonatype.com/display/NXRM3/Upgrade+Procedures
https://help.sonatype.com/display/NXRM3/Data+Transfer+Methods
https://forums.aws.amazon.com/thread.jspa?threadID=261370 - Disk Quota Exceeded error