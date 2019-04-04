# How to:
1. Export portal data with Configuration Migration tool based on full portal schema. 
     Two schemes included in the solution under [DataUtilitySchemes](https://github.com/mkalinov/Portals365_PortalDuplicator/tree/master/PortalDuplicator/DataUtilitySchemas) folder for demo purposes. One is for Customer portal and another for partner portal. Both implies primary key as a criteria for each entity, plugins off mode,  and lack the follow entities: Web Session, External Identity, Invitation, Url History, and Invite Redemption. 
Please mind that schemes might need to be changed to fit crm/portal version. 

**! Important: exported package contains all portals residing in source crm !**

**! Keep plugins off for successful portal deployment !**

2. Use the Plugin Duplicator to transform package from point 1 into new package with different guids.
3. Import the package to target crm.
4. Use [Portal365 WebFiles Attachments Copier](https://github.com/mkalinov/Portal365_WebFilesAttachmentsCopier) to finalize deployment.  Mind to check “Settings” entity in source and target portals.
4. Adjust portal Web Bindings.
5. Use Application tab in Dynamics 365 Admin Portal to select desirable portal

![](https://github.com/mkalinov/Portals365_PortalDuplicator/blob/master/PortalDuplicator/Blob/Portals.JPG)

**! Be aware !**

Mind, since you deploy a portal with same website bindings the original portal will be down. Keeping a single Web Bindings entity per set of portals those represent different versions of same portal is a way prevent this situation. To switch between versions just switch website lookup value to portal of desirable version.

![Multiple Website Bindings](https://github.com/mkalinov/Portals365_PortalDuplicator/blob/master/PortalDuplicator/Blob/ErrorImage.JPG)
