Name: Marshalls Maina Gathukumi
Email: mainamarshalls710@gmail.com

# FORGOT PASSWORD PAGE DOCUMENTATION

**DESCRIPTION**

This documentation gives an overview and explanation of the "forgot password" page. This page provides a user interface(UI) which allows users to reset their password when they forget, this is achieved by entering their email(user) to receive a reset code which is used to verify before updating password.

**FEATURES**

1.User opens "forgot password" page.

2.The page is loaded displaying an email input, a submit button an login

3.User Request for Password Reset: When a user forgets their password, they initiate the process by providing their email address.

4.Email Confirmation: After receiving the user's request, the system sends a confirmation email to the provided email address. This email may contain a reset link or a one-time password (OTP).

5.Reset Link or OTP Generation: Depending on the implementation, a reset link with a unique token or a one-time password (OTP) is generated and included in the email. This link or OTP is used to verify the user's identity.

6.User Verification: The user clicks the reset link or enters the OTP in the application to verify their identity. This step ensures that only the rightful owner of the account can reset the password.

7.Password Reset Form: Once the user's identity is verified, they are directed to a password reset form. Here, they can enter a new password.

8.Password Update: The user submits the new password, which is securely hashed and stored in the system, replacing the old password.

9.Confirmation Message: A confirmation message is displayed to the user, indicating that their password has been successfully reset.


**PROGRAM FLOW** 
  
1.User Request for Password Reset: The user initiates the process by requesting a password reset. This can be done by providing their email address or username.

2.Email Verification: The system verifies the user's email address to ensure it's associated with a valid account.

3.Generate Reset Token: A unique reset token is generated. This token is usually a time-limited and securely hashed token that will be used to identify the user and allow them to reset their password.

4.Send Reset Link: The system sends an email to the user's registered email address containing a link with the reset token. This link is used to securely verify the user's identity and allow them to set a new password.

5.User Clicks Reset Link: The user clicks on the reset link received in their email.

6.Verify Token: The system validates the reset token to ensure it's still valid and hasn't expired. 

7.User Sets New Password: If the token is valid, the user is prompted to enter a new password.

8.Password Update: The system securely updates the user's password with the new one provided by the user.

9.Password Reset Confirmation: A confirmation message is displayed to the user, informing them that their password has been successfully reset.

**SEQUENCE DIAGRAM**

User to UI: Initiate Password Reset
UI to Backend Server: Request Password Reset
Backend Server Email Service: Generate Token and Send Email
Email Service to User: Send Password Reset Email
User to Email: Clicks Reset Link
UI to Backend Server: Request Password Reset with Token
Backend Server to UI: Reset Password
![image](https://github.com/tuk-seed/seed-fe-client-mobile/assets/105270691/4fb0a94b-383b-4674-b6aa-c26ad1276c1b)
