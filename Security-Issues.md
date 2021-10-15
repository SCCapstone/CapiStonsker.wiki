## Identify any security issues raised by your software. For example:


### Identify sensitive information kept by your software.
The sensitive information that our software will store is the username, password, and email of each user. Firebase Authentication handles the secure storing of this data, but we are using each username as the ID for each collection of a user's wishlist and visited list. We will need to make sure to not store the user's information locally when passing this username in the Online Firestore queries. 

### Identify possible attack vectors, that is, ways malicious users could try to use your software to escalate their privileges.
Online Firestore is a non-SQL database which will help to prevent insertion attacks on the database. We can use Firebase Authentication's security rules to prevent a user from accessing other user's associated collections, and to only allow reading from the main Markers collection. 

