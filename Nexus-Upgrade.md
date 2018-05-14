# Introduction
This wiki page provides upgrade plan and steps to upgrade Nexus in ADOP/E.

**Current Version**: 2.11.3-01
**Upgraded Version**: 3.7.1

# High-Level Plan
* Upgrade from version 2.11.3-01 to 2.14.5
* Switch over to NFS from EFS for data storage
* Deploy Nexus v3.7.1 using pipelines
* Enable the upgrade capabilities in both version 2 and version 3
* Perform the upgrade using HTTP Download method

## Upgrade from version 2.11.2-06 to 2.14.5
Steps -
* Redeploy Nexus using version 2.14.5 (docker image: accenture/adop-nexus:0.1.4)
  1. Connect to VPN
  2. Mute sensu checks for Nexus and pause Pingdom uptime and transaction checks if there's any related to Nexus
  3. Run the Nexus compose pipeline to deploy Nexus 2.14.5
  4. Validate that Nexus is up and running
  5. Perform Nexus functionality testing
  6. Unmute sensu checks for Nexus and continue Pingdom uptime and transaction checks if there's any related to Nexus

## Switch over to NFS from EFS for data storage
Steps -
  1. Connect to VPN
  2. Update Nexus vault parameters for persistence layer and swarm node
  3. Run Nexus persistence layer infrastructure pipeline
  4. Copy Nexus EFS data to Nexus NFS using rsync command
  5. Mute sensu checks for Nexus and pause Pingdom uptime and transaction checks if there's any related to Nexus
  6. Run Nexus infrastructure pipeline and cycle the node
  7. Update Nexus vault parameters for compose pipeline
  8. Run Nexus compose pipeline
  9. Validate that Nexus is up and running
  10. Perform Nexus functionality testing
  11. Unmute sensu checks for Nexus and continue Pingdom uptime and transaction checks if there's any related to Nexus

## Deploy Nexus v3.7.1 using pipelines
Steps -
  1. Connect to VPN
  2. Update Nexus vault parameters for swarm node cumulus pipeline
  3. Create swarm node cumulus pipeline for Nexus3 by loading the cumulus cartridge
  4. Run Nexus swarm node cumulus pipeline (pipeline created in Step 3)
  5. Update Nexus vault parameters for persistence layer cumulus pipeline
  6. Create persistence layer cumulus pipeline for Nexus3
  7. Run Nexus persistence layer cumulus pipeline (pipeline created in Step 6)
  8. Update Nexus vault parameters for compose pipeline
  9. Create Nexus3 compose pipeline by loading the compose cartridge
  10. Run Nexus compose pipeline (pipeline created in step 9)
  11. Validate that Nexus is up and running
  12. Perform Nexus functionality testing

## Enable the upgrade capabilities in both version 2 and version 3
Steps -
* In version 2, enable the Upgrade: Agent capability to open the connection for the upgrade-agent.
  Follow these steps:

   1. Click to expand Administration in the left-hand panel.
   2. Click the Capabilities menu item to open the respective screen.
   3. Click the New button to access the Create new capability modal.
   4. Select Upgrade: Agent as your capability Type.
   5. Click Add to close the modal and add the capability.
   6. Copy and save the Access Token found on the Status tab for your new capability. You need it to configure the Upgrade tool in version 3.<br/>

  In the lower section of the Capabilities interface, the repository manager acknowledges the upgrade-agent as Active.
* In version 3, enable the Upgrade capability to open the connection for the upgrade-agent and access the Upgrade tool.

  Follow these steps:
    1. Click Capabilities in the System section of the Administration main menu to open the Capabilities feature view.
    2. Click Create capability.
    3. Select Upgrade, then click Create capability to enable the upgrade capability.

## Perform Upgrade using HTTP Download method
Steps -
  1. In version 3, go to the Administration menu.
  2. Select Upgrade located in the System section of the Administration main menu to open the wizard.
  3. In the Overview screen, click Next to begin.
  4. In the Agent Connection screen, provide the IP URL of Nexus 2 (example: <ip address>:8081/nexus) and the Access Token copied from Nexus 2 Upgrade: Agent capability Status tab (same token you noted earlier). Click Next.
  5. In the Content screen, select the following and click Next.
   * Repository configuration and content (this includes user accounts and associated security settings)
   * Server configuration

  6. In the Repository Defaults screen, select "Download (slowest)" as the transfer method and click Next.
  Note: When selecting a different transfer method, the method might not be updated. Validate that the transfer method is correct by checking the Method column on the next step. If the Method column is different with the method selected, you will need to start again the upgrade process from Step 1.

  7. In the Repositories screen, select all the repositories to be upgraded and click Next.
  8. In the Preview screen, validate that everything is INITITIALIZED and click Begin to proceed.
  9. Click Yes on the Begin Upgrade window.
  10. As the upgrade process starts, you will be logged out from Nexus and will be prompted with login dialog box.
  11. Login to Nexus 3 using your EID and password (make sure you have Administrator access in Nexus 2 before the upgrade so you will be able to login to Nexus 3 with the same access level)
  12. Go to Administrator menu
  13. Select Upgrade located in the System section of the Administration main menu.
  14. In the Preparing screen, the status of the contents and repositories to be upgraded are shown.
  15. Once all the statuses are COMPLETED, click Continue.
  16. In the Synchronizing screen, the sync process status is shown. This is when the copy process is happening. During the sync process, user can still update the existing repositories in Nexus 2 and any updates on the repository will be synced to Nexus 3.
  17. When you see "<number of minutes> since last change, press "Continue" when ready" on the last row, you will notice that the Continue button is still disabled. Refresh the page to enable the Continue button.
  18. When you are done with the syncing process, click Continue.
  19. Click Yes on the Stop waiting for changes dialog box to confirm. When sync process is done, any changes made on the repositories in Nexus 2 will no longer be copied to Nexus 3.
  20. In the finishing screen, the upgrade status of the repositories is shown.
  21. Once all the statuses are COMPLETED, click Done. You will then see a small dialog box on the upper right of the screen that "Upgrade is Done"
  22. Validate that everything is still working as expected.

## Post Upgrade
  1. Flick over proxy endpoints
  2. Repoint any sensu/pingdom monitoring

# Data Transfer Methods 
## a. HTTP Downloading
This has been tested in Dev and UAT environment.

Description: _HTTP download is a transfer method in which version 3 makes HTTP requests to version 2 to transfer configuration and data. This is the slowest option. If version 2 and version 3 are running on different machines and do not share access to the same file system storage, you must use the HTTP download method._

If using this method, we can run Nexus 3 on a different instance with it's own EFS.

## b. File System Copying
This has been tested in Dev environment.

Description: _In this transfer method, version 2 tells version 3 the path of the file content to transfer and a simple file system copying is performed. This upgrade method works if versions 2 and version 3 are configured to access the same storage system on identically named mount points. It is a faster process than the HTTP Download method, and has less impact on the performance of version 2._

If using this method, we need to make sure that Nexus 2 and Nexus 3 are configured to access the same storage system (same EFS).

The way it works is Nexus 3 tries to check the Nexus 2 repository that you want to upgrade under the <path>/storage/<repository-id> path. If Nexus 3 did not find the Nexus 2 repository in the mentioned path, it will throw an error like below and the only available data transfer method would be HTTP Downloading.

> 2018-01-05 05:17:23,373+0000 DEBUG [qtp22552768-47] admin com.sonatype.nexus.migration.repository.RepositoryPrepareStep - Fetched repository details for apache-snapshots: RepositoryClient$RepositoryDetailXO(id:apache-snapshots, type:proxy, format:maven2, supported:true, storageDir:/sonatype-work/storage/apache-snapshots)
> 2018-01-05 05:17:23,474+0000 DEBUG [qtp22552768-47] admin com.sonatype.nexus.migration.repository.IngestionValidationImpl - Cannot access test file /sonatype-work/storage/apache-snapshots/.nexus/migration-ingestion-testfile.tmp from this process
> 2018-01-05 05:17:23,489+0000 ERROR [qtp22552768-47] admin com.sonatype.nexus.migration.repository.RepositoryPrepareStep - Failed transition: CONFIGURED -> INITIALIZED
> java.lang.IllegalStateException: Ingestion method FS_COPY unavailable from repository apache-snapshots to blob store default. Allowed: [[DOWNLOAD]]

## c. File System Hard Linking
 
Description: _In this transfer method, version 2 tells version 3 the path of the file content to transfer and a file system hard link to the same content is created. This upgrade method works if versions 2 and version 3 are configured to access the same storage system on identically named mount points and hard linking is supported by the file system used. It is the fastest transfer method._

# Issues
## Outstanding issues
  1. View privileges are missing on the migrated repositories.
   * Known issue as per https://issues.sonatype.org/browse/NEXUS-12222
   * Artifacts can still be downloaded but not browsable from the UI

## Issues encountered during upgrade
  1. Error when updating the Upgrade: Agent capability in Nexus 3.
Cause: Nexus is not able to create the repository schema for migrateagent db because of disk quota exceeded error.
Resolution: Do not use EFS.
  2. When using ELB URL for the upgrade, error "Request failed during failure mode: HTTP 502 Bad Gateway" encountered for some of the repositories.
Resolution: Use IP url during the actual upgrade.

Useful links:
https://help.sonatype.com/display/NXRM3/Upgrading#Upgrading-Upgradingfrom2.xto3.y
https://help.sonatype.com/display/NXRM3/Upgrade+Procedures
https://help.sonatype.com/display/NXRM3/Data+Transfer+Methods
https://forums.aws.amazon.com/thread.jspa?threadID=261370 - Disk Quota Exceeded error