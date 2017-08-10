# Prologue
Date of creation: 2017-08-08

Status: Pending

# General
In InterMine's JSP interface, a user can start creating lists anonymously, and on creating a user or logging into their account will retain those lists in their MyMine facility.  This isn't possible yet via webservices, and BlueGenes needs to do it.

This relates to https://github.com/intermine/intermine/issues/1650

See also https://github.com/intermine/intermine/pull/1638

# Scenarios
## Scenario A - A user creates lists and then a new account
1. BlueGenes will have an anonymous session token via the GET session/ endpoint.  
2. We will add an optional existing-anon-session-token parameter to POST users/.  
3. On presentation of a valid token, the lists etc. created will be merged into the new account

## Scenario B - A user who has an account but is not logged in creates lists, then logs in
1. BlueGenes will have an anonymous session token via the GET session/ endpoint.  
2. We will add an optional existing-anon-session-token parameter to POST user/tokens/ endpoint.  
3. On presentation of a valid token and when the type of permanent token requested is 'api', the lists etc. created whilst not logged in will be merged into the authenticated account.