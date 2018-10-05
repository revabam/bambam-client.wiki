# Trainer Dashboard Component

## Upon logging in, this is the landing page.

It allows for the current user to, at a glance, view the current tasks that make up their current day and the current week.
Additionally, they are able to view their current batch information and the status of their class. 

# Methods in Cognito Service

1. `registerUser(email: string, password: string, firstName: string, lastName: string): BehaviorSubject<object>`
     - This method will register the user to the cognito user pool with attributes firstname, lastname, email, and password.

2.  `getLoggedInUser()`
     - This method will get the current user from the user pool. It returns their JWT Token, which is being used throughout    
       the application as a unique identifier for the user.

3. `resetPassword(email: string)`
      - This method takes in the user's email and find them in the cognito user pool. It then invokes the 
         cognitoUser.forgotPassword method, which will send the user an email with a verification, so they can change their 
         password.

4. `signIn(email: string, password: string): BehaviorSubject<object>`
      - This method will take in the email and password to find the user in the userpool. OnSucces -> it will navigate to 
         the Dashboard component, OnFail -> it will show a message saying "invalid credentials"

# Resources
**Documentation**: https://aws.amazon.com/cognito/getting-started/



### Information Provided:

* Batch Information (via Batch Service)
* Curricula Information (via Curriculum Service)
* Calendar Events (via Calendar Service)

### Key Notes:
.HTML file
* [dataSource] is what provides the table component with its information
* ng-containers within the table component are the columns associated in the .ts file

.ts file
* The headerColumns array provides the structure of the table.

General Angular Notices:
* Scope of the various *ngIf/For structural directives are critical:
alteration will potentially defeat the functionality of the directives.