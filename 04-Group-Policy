# Group Policy - What it is and what role it plays in data security
> Group Policy is a feature of windows that facilitates a wide variey of advanced settings administrators can use to control the working enviornment of users and computer accounts in Active Directory

1. A centralized system to manage and configure OS, applications, and user's settings
2. Can enable you to increase security of user's computers and help defend against inside threats and external attacks


## What is a Group Policy Object? (GPO)
1. A group of settings created using Microsoft management console (MMC) Group Policy Editor
2. Associatecd with single or numerous Active Directory conatianers, including sites, domains, or organizational units (OUs)
3. MMC allows users to create GPOs that define registry-based policies, security options, software installation and more.
4. AD applies GPSs in the same, logical order; local policies, site policies, domain policies and OU policies.
5. GPos nested in OUs work from the OU closest to the root first and outwards from there

## Should you use Group Policy?
1. Yes if you want to ensure that data and core IT infrastructure is set up in a secure way.
2. Windows out of the box is not secure.
3. Most gaps in security can be addressed using GPOs.
4. GPOs can help implement a policy of least priviledge where your users only have the permissions they require to do the job.
5. Disabling local administrators rights globally in your network and grant admin priviledges based on roles.
6. Group Policies can diable outdated protocols, prevent users from making certain changes.

## Benefits of Group Policy
1. Password Policy - can be used to configure length, complexity, and other requirements
2. Systems Management - symplify mundane tasks, applying a GPO versus configuring an environment for a user manually
3. Health Checking - deploy software updates and system patches

## The Limitations of Group Policy
1. Not the most friendly editor  to use; Powershell commands can make it easier to do GPO updates
2. Updates every 90 to 120 minutes between a 0 minute to 45 day window. __If you specify 0 minutes, by default the GPOs will attempt to update every 7 seconds, choking network traffic__
3. GPOs not immune to cyber attacks. GP audting and monitoring solution needed to detect lateral traffic across the network.



[Source:https://www.lepide.com/blog/what-is-group-policy-gpo-and-what-role-does-it-play-in-data-security/ ]