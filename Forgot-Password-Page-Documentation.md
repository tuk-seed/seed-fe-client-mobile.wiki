
# 1. Introduction
The "Forgot Password" feature allows users to reset their password if they forget it. This feature is crucial for user account security and provides a convenient way for users to regain access to their accounts.

# 2. Features
i) Email Input: Users can enter the email associated with their account.

ii) Reset Button: Initiates the process of resetting the password.

iii) Email Confirmation: After initiating the process, users receive an email containing a secure link to reset their password.

iv) Security Measures: Implement security measures such as rate limiting, CAPTCHA, or multi-factor authentication to prevent abuse.

#  3. Program Flow
The program flow for the "Forgot Password" fragment can be broken down into the following steps:

## 3.1 user Initiates Password Reset
•	User opens the mobile app and navigates to the "Forgot Password" page.
•	User enters the email address associated with their account.

## 3.2. Server-Side Processing
•	Mobile app sends a request to the server with the user's email.
•	Server generates a unique token and associates it with the user account.
•	An email is sent to the user's email address containing a link with the token.
## 3.3. User Receives Email
•	User checks their email and clicks on the provided link.

## 3.4. Reset Password Page
•	The link redirects the user to a page within the mobile app where they can reset their password.
•	User enters a new password and confirms the change.

## 3.5. Password Reset Confirmation
•	After successfully resetting the password, the user receives a confirmation message.

# 4. SEQUENCE DIAGRAM

![image](https://github.com/tuk-seed/seed-fe-client-mobile/assets/105270691/81ecd925-651e-4be5-8c56-01f32bf9c2c7)

