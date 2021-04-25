# Active Directory
> Microsoft directory and identity management service for windows domain networks

**Introduced in Windows 2000 and used on Windows Server, Exchange Server, and SharePoint Server as well as 3rd party applications and services**

> Active Directory
1. Active Directory Domain Serives (AD DS)- core AD to manage users and resources
2. AD Lightweight Directory Services (AD LDS) - low overhead version of ADDS
3. AD Certificate Services (AD CS) - for issuimng and managin digital security certificates
4. AD Federation Services (AD FS) - for sharing identity and access management info across orgs and enterprise
5. AD Rights Management Services (AD RMS) - for info rights management

> Features and capabilities include:
1. a schema that defines classes of objects and attributes - supports various types like User, Group, Contact, Computer, Shared Folder, Printer, and Organizational Unit
2. a global catalog - info on every object in directory
3. a query and index mechanism - to search for info
4. a replication service - disseminates directory data across the network
5. makes use of LDAP Lightweight Directory Access Protocol and DNS and Kerberos authentication protocol

## AD DS Overview
1. Used to authenticate users and control acces to network resources. Server running AD DS=Domain_Controller
2. DC have granted access to particular resources on administratively defined policies.

## AD Data Structures
1. AD stores info about network users and resources in a hierarchical structure - domains, trees, forests
2. Domain is a collection of objects (users,devices) that share the same AD database. Defined by DNS name
3. Tree is a collection of one or more domains with a contiguous namespace (common DNS rootname corp.yourcompany.com)
4. Forest is a collection of one or more trees that share a common schema, global catalog and dir configuration but not part of namespace. Can serve as a security boundary for an enterprise network
5. Objects can be grouped into OUs or Organizational Units for policy management - can mirror functional, geographical or business structures

## AD Benefits
1. Security - controls access to network resources
2. Extensibility - can align with organizational structure and business needs
3. Simplicity - manage user identities and access privileges across the enterprise
4. Resiliency - AD supports redundant components adn data replication

## Relationship to Azure
1. Azure AD is MS next-gen cloud based identity management solution used to control access to  SaaS like 365

[Source:https://www.cyberark.com/what-is/active-directory/ ]