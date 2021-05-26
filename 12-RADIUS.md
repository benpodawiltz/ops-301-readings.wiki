# RADIUS Concepts

## How things work in RADIUS
1. Client sends server a RADIUS request
2. The client is 100% responsible for what is in the request.

## Picking an Auth-Type - authorize{}
1. Radius server determines if it can handle the request
2. Based on auth types enabled in the server, what the server can look up in database, and what is in the request
3. Server querys the modules iun authorize section until it sees something it recognizes
4. Module looks for key attributes in request
    * MS-CHAP-Challange (mschap)
    * Chap Challenge (chap)
    * EAp-Message (eap)
5. "set auth type to me" when recognized
6. If module doesn't recognize or doesn't need to look up anything it does nothing

## Authenticating a user - authenticate{}
1. At the end of authorize the server checks to see if anything set the Auth-type
2. If nothing, then rejected
3. If an auth type is set and equal to a value set then it needs to compare it to something
4. The something can be another module holding a set of values for say, "known good" passwords
5. It compares the value of the first module against the value of the second value and authenticates if a match
6. Values can be in the form of 'users' file, SQL, LDAP, /etc/password, external program,etc
7. If another module can be used for authentication and is indentified it will be added to authenticate so another module can be used for known good password

## Insufficient information
1. MSCHAP request - mschap module looks at request and finds MS-CHAP attributes
2. It sets AuthType to itself
3. A database module gets the "known good passwords" and adds it to the request
4. Then run for authentication
5. clear text password or nt-hash. If one of those has not been added to the datastore :
6. "Cannot authenticate user"
7. Server out of options, Server has no choice but to reject request. 


Source: https://wiki.freeradius.org/guide/Concepts



# Computer Network | AAA {Authentication, Authorization and Accounting}
> A framework called AAA is used to provide extra level of security

1. Authentication-
    * Process by which users can be identified who want access to network resources by asking for some credentials
    * Methods include - local database of the device (router) or sending authentication requests to an external server like ACS

2. Authorization- 
    * A method to enforce policies on network resources after the user has gain access through authentication.
    * Can be used to determine what level of access to specified resources

3. Accounting-
    * A means of montioring and capturing events by user when accessing network resources. Includes length of time spent.


## AAA implementation
1. local database - create users first for authentication and provide priviledge levels to user for Authorizations
2. ACS server - common method used. External ACS server for AAA on whichc configuration on both router and ACS is required. Includes creating users, seperate customized method list for authentication, Authorisation, and Accounting. 
Client or NAS (Network Access Server) > to ACS server and then server takes the decision to allow the user access the netowrk resource or not according to credentials provided. 

Source: https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/

