# Overview
This page contains design aspects for the credential assignment feature.

# Assumptions
* Design assumes that the Assigner can perform Credential Assignment on one Assignee at a time. 
* Assigner can assign multiple credentials to an assignee.

# High-Level Design
TBD

# Low-Level Design
## Class UserCredentialService
Service class containing business logic related to User Credential Object.

### Method getActiveUserCredentials(List(User)): List<User_Credentials__c>
The method retrieves user credentials for the given list of users.

### Method createUserCredentials(List<User_Credentials__c>): List<Database.SaveResult>
The method creates User Credentials.

### Method updateUserCredentials(List<User_Credentials__c>): List<Database.SaveResult>
The method updates User Credentials.


## Class UserService
Service class containing logic related to business user

### Method getActive
***
