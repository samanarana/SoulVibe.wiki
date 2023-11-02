# API Routes

## Auth/Users

### **Login**
- `POST /login`: Submit login credentials and authenticate the user.

### **User**
- `GET /session`: Get the current users information.

### **Sign Up**
- `POST /signup`: Submit new user data and register the user.

### **Demo Account**
- `POST /login`: Authenticate and log in as a demo user.

## Journal

### **Fetch All Journal Entries**
- `GET /journals`: Fetch all journal entries for the authenticated user.

### **Create Journal Entry**
- `POST /journals`: Create a new journal entry for the authenticated user.

### **Fetch, Update, Delete Specific Journal Entry**
- `GET /journals/:id`: Fetch a specific journal entry.
- `PUT /journals/:id`: Update a specific journal entry.
- `DELETE /journals/:id`: Delete a specific journal entry.

## Nutrition

### **Fetch All Nutrition Entries**
- `GET /nutrition`: Fetch all nutrition entries for the authenticated user.

### **Create Nutrition Entry**
- `POST /nutrition`: Create a new nutrition entry for the authenticated user.

### **Fetch, Update, Delete Specific Nutrition Entry**
- `GET /nutrition/:id`: Fetch a specific nutrition entry.
- `PUT /nutrition/:id`: Update a specific nutrition entry.
- `DELETE /nutrition/:id`: Delete a specific nutrition entry.

## Exercise

### **Fetch All Exercise Entries**
- `GET /exercise`: Fetch all exercise entries for the authenticated user.

### **Create Exercise Entry**
- `POST /exercise`: Create a new exercise entry for the authenticated user.

### **Fetch, Update, Delete Specific Exercise Entry**
- `GET /exercise/:id`: Fetch a specific exercise entry.
- `PUT /exercise/:id`: Update a specific exercise entry.
- `DELETE /exercise/:id`: Delete a specific exercise entry.

## Meditation

### **Fetch All Meditation Entries**
- `GET /meditation`: Fetch all meditation entries for the authenticated user.

### **Create Meditation Entry**
- `POST /meditation`: Create a new meditation entry for the authenticated user.

### **Fetch, Update, Delete Specific Meditation Entry**
- `GET /meditation/:id`: Fetch a specific meditation entry.
- `PUT /meditation/:id`: Update a specific meditation entry.
- `DELETE /meditation/:id`: Delete a specific meditation entry.

## Reminders

### **Fetch All Reminders**
- `GET /reminders`: Fetch all reminders for the authenticated user.

### **Create Reminder**
- `POST /reminders`: Create a new reminder for the authenticated user.

### **Fetch, Update, Delete Specific Reminder**
- `GET /reminders/:id`: Fetch a specific reminder.
- `PUT /reminders/:id`: Update a specific reminder.
- `DELETE /reminders/:id`: Delete a specific reminder.

## ResourceHub

### **Fetch All Resources**
- `GET /resource-hub`: Fetch all resources available in the hub.

### **Fetch Specific Resource**
- `GET /resource-hub/:id`: Fetch a specific resource from the hub.

