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

## Journal

### **View Journal Entries**
- **Scenario:** As an authenticated user, I want to view my journal entries.
  - **Given:** I'm on the `journal` page.
    - **Then:** I should see my past journal entries ordered by date.
  - **Given:** I haven't written any entries.
    - **Then:** The system should inform me that no entries have been made.

### **Manage Journal Entries**
- **Scenario:** As an authenticated user, I want to add a new journal entry.
  - **Given:** I'm on the `journal/new` page.
    - **Then:** I should be able to fill in the date, content, mood emoji, and mood scale.
    - **Then:** After successful addition, I should see my new entry in the journal list.

### **Edit Journal Entries**
- **Scenario:** As an authenticated user, I want to edit my journal entry.
  - **Given:** I'm on a specific journal entry's edit page.
    - **Then:** I should be able to modify my content and save the changes.
    - **Then:** The edited entry should reflect on the main journal page.

### **Delete Journal Entries**
- **Scenario:** As an authenticated user, I want to delete a journal entry.
  - **Given:** I'm viewing a specific journal entry.
    - **Then:** I should have an option to delete the entry.
    - **Then:** After deletion, I should no longer see the entry in the journal list.

## Nutrition & Meal Planning

### **View Nutrition Entries**
- **Scenario:** As an authenticated user, I want to see my nutrition details.
  - **Given:** I'm on the `nutrition` page.
    - **Then:** I should see my past nutrition entries organized by date and meal type.
  - **Given:** I haven't logged any meals.
    - **Then:** The system should prompt me to add a new nutrition entry.

### **Manage Nutrition Entries**
- **Scenario:** As an authenticated user, I want to log my meals.
  - **Given:** I'm on the `nutrition/new` page.
    - **Then:** I should be able to enter details about my meal.
    - **Then:** After successful logging, my new entry should be listed in my nutrition records.

## Exercise & Physical Activity Tracker

### **View Exercise Entries**
- **Scenario:** As an authenticated user, I want to review my exercise history.
  - **Given:** I'm on the `exercise` page.
    - **Then:** I should see a list of exercises I've done sorted by date.
  - **Given:** I haven't logged any exercises.
    - **Then:** The system should encourage me to record a new exercise.

### **Manage Exercise Entries**
- **Scenario:** As an authenticated user, I want to log my physical activities.
  - **Given:** I'm on the `exercise/new` page.
    - **Then:** I should be able to detail the type, duration, and intensity of my exercise.
    - **Then:** Post submission, the new record should be available in my exercise logs.

## Meditation & Mindfulness Practices

### **View Meditation Sessions**
- **Scenario:** As an authenticated user, I want to review my meditation sessions.
  - **Given:** I'm on the `meditation` page.
    - **Then:** I should see a list of my past meditation sessions sorted by date.
  - **Given:** I haven't logged any meditation sessions.
    - **Then:** The system should encourage me to record a new session.

### **Manage Meditation Sessions**
- **Scenario:** As an authenticated user, I want to log my meditation practices.
  - **Given:** I'm on the `meditation/new` page.
    - **Then:** I should be able to detail the duration and type of my meditation.
    - **Then:** After submitting, my new session should be visible in my meditation logs.

## Reminder Notifications

### **View Reminders**
- **Scenario:** As an authenticated user, I want to see my reminders.
  - **Given:** I'm on the `reminders` page.
    - **Then:** I should see a list of my reminders sorted by the scheduled date.
  - **Given:** I haven't set any reminders.
    - **Then:** The system should prompt me to create a new reminder.

### **Manage Reminders**
- **Scenario:** As an authenticated user, I want to set reminders.
  - **Given:** I'm on the `reminders/new` page.
    - **Then:** I should be able to input the type, content, and scheduled time for my reminder.
    - **Then:** After successful creation, my reminder should be listed on the reminders page.

## Resource Hub

### **View Resources**
- **Scenario:** As an authenticated user, I want to browse the resource hub.
  - **Given:** I'm on the `resource-hub` page.
    - **Then:** I should see a list of available resources categorized by type.
  - **Given:** No resources are available.
    - **Then:** The system should notify me that no resources are currently available.

### **Access Resources**
- **Scenario:** As an authenticated user, I want to access resources.
  - **Given:** I'm viewing a specific resource in the `resource-hub`.
    - **Then:** I should be able to access the content, type, and link associated with the resource.
