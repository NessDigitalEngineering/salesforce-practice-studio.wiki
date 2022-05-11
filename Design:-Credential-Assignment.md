# Overview
This page contains design aspects for the credential assignment feature.

# Assumptions
* Design assumes that the Assigner can perform Credential Assignment on one Assignee at a time. 
* Assigner can assign multiple credentials to an assignee.

# High-Level Design
![Credential Assignment](https://user-images.githubusercontent.com/102808229/166503003-5df9cc86-974c-41b8-bc85-592b30dfd341.png)

# Low-Level Design
## Class UserCredentialService
Service class containing business logic related to User Credential Object.

### Method getUserCredentials(String userId)): List<User_Credentials__c>
The method retrieves user credentials for the given list of users.

### Method createUserCredentials(List<User_Credentials__c>): List<Database.SaveResult>
The method creates User Credentials.

### Method updateUserCredentials(List<User_Credentials__c>): List<Database.SaveResult>
The method updates User Credentials.

***
## LWC userSearch
Component to search a user with a type-ahead mechanism.

### Apex Controller UserSearchController
Controller class for userSearch component

#### Method getUsers(String name):List(User)
This method gets users based on input search on UI component

## LWC credentialSearch
Component to search credentials with a type-ahead mechanism.

### Apex Controller CredentialSearchController
Controller class to for credentialSearch component.

#### Method getCredentials(String name):List(Credentials)
This method gets credentials based on UI input.

## LWC credentialAssignment
Component containing userSearch, credentialSearch, and custom markup to display List of Credentials for an Assignee. 

### Apex Controller CredentialAssignmentController
Controller class for credentialAssignment component

#### Method getUserCredentials(User):List<User_Credentials>
This method calls getUserCredentials from UserCredentialService to get credentials for selected user. This method needs to be invoked on selection of user.

#### Method assignNewCredentials(List<User_Credentials>)
This method calls createUserCredentials method from UserCredentialService  to assign new credentials to the user. This method should be called on confirmation of credential assignment.


