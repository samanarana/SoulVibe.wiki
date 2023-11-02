# User Stories

## Users

### **Sign Up**
- **Scenario:** As an unregistered user, I want to register using a form.
  - **Given:** I'm on the `/signup` page.
    - **Then:** I should provide my email, username, and password in a structured form.
    - **Then:** After successful registration, I should be logged in automatically.
  - **Given:** I provide invalid data.
    - **Then:** The system should display validation errors and retain all correct fields, except the password.

### **Log In**
- **Scenario:** As a registered user, I want to log in using my credentials.
  - **Given:** I am on the `/login` page.
    - **Then:** I expect to input my email and password through an intuitive form.
    - **Then:** Upon successful login, I should gain immediate access to the site.
  - **Given:** I provide incorrect login data.
    - **Then:** The site should notify me of the errors while preserving the correct input, apart from my password.

### **Demo User**
- **Scenario:** As an unregistered user, I want an easily accessible "Demo User" button.
  - **Given:** I am on the `/signup` or `/login` pages.
    - **Then:** The "Demo User" option should grant me regular user access.

### **Log Out**
- **Scenario:** As an authenticated user, I want a conspicuous logout option.
  - **Given:** I am on any site page.
    - **Then:** Logging out should redirect me to a recent activity display page.