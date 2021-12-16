
## **`MUST-HAVE`**

## Story: User wants to sign-up

-  ### Homepage (label)

<details>
<summary>Tasks</summary>

### **`Front-end (milestone)`**

-  [ ] When the user accesses the homepage, He can see a banner with a join us button.

-  [ ] When the user clicks on the button, He will be redirect to sign-up page.

</details>

-  ### Sign-up page (label)

<details>
<summary>Tasks</summary>

### **`Front-end (milestone)`**

-  [ ] Create a form with first name, last name, email, password, and confirm password fields.

-  [ ] Display a div on the left side of the form with a welcome message.
-  [ ] Validation form. Make sure that user entered the right data, in the right format.

-  [ ] Before the user is able to create an account, the user must click on a checkbox next to "I agree..." and then must click on the "Create account" button.

-  [ ] When the user clicks the create account button, verify if the email already exists. If it exists, send a warning message.

-  [ ] When the entire form is filled and the submit button is pressed, the user goes to the profile form screen.

### **`Back-End (milestone)`**

- [ ] Set up user routes.

- [ ] User can enter first name, last name, password, and email.

- [ ] Verify if the email already exists in the database.

- [ ] If the user exists, send an error message.

- [ ] Check if user password has more than 6 characters.

- [ ] If the user does not exist, create a new user.

- [ ] Generate salty and hash password.

- [ ] Store user Information in the database

- [ ] Send a success message to the user.


**`Database (label)`**

-  [ ] Create data model schema for Users.

</details>


## Story: Registered user wants to create a profile

- ### Profile form page (label)

<details>
<summary>Tasks</summary>

### **`Front-end (milestone)`**

-  [ ] Create a form to take the entries for user profile and a button for submitting the form data.

-  [ ] User can add a profile picture.

-  [ ] Display Nationality, Type of the user, Class, Region, Skills and Languages fields in a drop-down list.

-  [ ] Validation form. Make sure that user entered the right data, in the right format.

-  [ ] When the entire form is filled and the submit button is pressed, the user goes to the my profile page or homepage?

### **`Back-End (milestone)`**

-  [ ] Sending and receiving data from the client using RestAPI.

-  [ ] Validation checks. Check if the user filled all the mandatory fields, if format of fields such as email address is correct, e.g. name@email.com and user password has more than 6 characters.

-  [ ] Redisplay the form with error information if there are any problems.

**`Database (label)`**

-  [ ] Create data model schema for Language

-  [ ] Create data model schema for Skills

-  [ ] Create data model schema for Region

-  [ ] Create data model schema for Class

-  [ ] Create data model schema for Region

-  [ ] Create data model schema for Type

</details>

## Story: Registered user wants to log-in

-  ### Homepage (label)
<details>
<summary>Tasks</summary>

### **`Front-end (milestone)`**

-  [ ] When the user enters the homepage, He can see a login button on the nav-bar.

-  [ ] When the user clicks on the button, He will be redirect to log-in page.

</details>

-  ### Log-in page (label)
<details>
<summary>Tasks</summary>

### **`Front-end (milestone)`**

-  [ ] Create a login form that contains the welcome text, two input fields for email and password and a sign-in button.

-  [ ] If email and password fields are empty, show please enter valid email or password message.

-  [ ] If the user is not registered yet, he can find a not member text and a sign-up button. When he clicks the button, user will be redirect to sign-up page.

### **`Back-End (milestone)`**

-  [ ] Sending and receiving data from the client using RestAPI.
-  [ ] User can login with email and password
-  [ ] Give an error if the password or email files are empty.
-  [ ] Verify user email.
-  [ ] If the user does not exist, send a error message.
-  [ ] Compare hashed passwords in database and user input.
-  [ ] User login with JWT Authentication.
-  [ ] Reset forgotten password.

</details>
<br>


  ## **`SHOULD-HAVE`**

## Story: User wants to sign-up

-  ### Sign-up page (label)

<details>
<summary>Tasks</summary>


### **`Back-End (milestone)`**

-  [ ] Send a welcome email after the user created an account.
</details>

## Story: Registered user wants to log-in
-  ### Log-in page (label)
<details>
<summary>Tasks</summary>

### **`Front-end (milestone)`**

- [ ] Show password reset form.

### **`Back-End (milestone)`**

-  [ ] Reset forgotten password.

</details>
<br>