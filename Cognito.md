# What is Cognito?

The Cognito web service lets us add user registration and sign-in to the BAM Force web application. In prior iterations, there was a user microservice with its own database, but now we are fully utilizing Cognito to abstract us from the process of handling the user in regards to authentication and registration. 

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

