# Use Case Details


### Title: Sign-up

**Actor:** User

**Scenario:**

1. User has to put his/her name, age, sex, contact number, email id and full home address.
2. User has to fill-up the registration form to create his own account.
3. User should be to fill-up the right information on this form.
4. User has to create his own password.

**Exception:**
1. Too much user at a same time can cause server traffic.
2. User input error.

**Precondition:**
1. Users have devices that support internet service.
2. Users have internet connection.
3. Users are familiar with web browsing and can interact with website.

**Post condition:**
1. Successful: User can get the access for login page.
2. Unsuccessful: User can’t get the access and showing error message and ask for try again.
3. Exception : Stay in the same page if possible.

### Title: Login

**Actor:** User

**Scenario:**
1. User has to put his/her ID name and password.
2. User should be put correct password. 
3. Users can view the login page.
4. User can see the medicine and other product. 

**Exception:**
1. Handling unregistered users & redirecting them to register page.

**Precondition:**
1. Users are registered.
2. Users can read and write English.
3. Users have devices that support internet service.
4. Users have internet connection.
5. Users are familiar with web browsing and can interact with website.
6. User has register on the system.
7. User have to logged into the system with correct password.

**Postcondition:**

Successful: Users login to the site.
Unsuccessful: Due to network error or internet connectivity, users are unable to log in.
Exception : Redirect the unregistered users to the register page.

### Title: Search Medicine.
**Actor:** User

**Scenario:**

1. User have to put the medicine generic name to search for medicine.
2. User can also search by medicine name.
3. User can view the medicine indication.
4. User also have to put the medicine generic name to search for similar medicine brands.
5. User can view the medicine price.

**Exception:**
1. Too many server request is not controllable for the server.
2. Too much user at a same time can cause server traffic.
3. User Input error.

**Precondition:**
1. Users have devices that support internet service.
2. Users have internet connection.
3. Users are familiar with web browsing and can interact with website.
4. User has to register on the system.
5. User have to logged into the system for search medicines.

**Postcondition:**

1. Successful: User can search medicines successfully.
2. Unsuccessful: Due to server problem and database error user can’t find the medicine. User can see an error message and system are asking for try again.
3. Exception : Stay in the same page if possible.

### Title: Order Medicine

**Actor:** User

**Scenario:**

1. User has to put patients name, age, sex, contact number, email id and full home address.
2. User has to choose medicine.

**Exception:**

1. Too many server request is not controllable for the server.
2. Too much user at a same time can cause server traffic.
3. User Input error.

**Precondition:**

1. Users can read and write English.
2. Users have devices that support internet service.
3. Users have internet connection.
4. Users are familiar with web browsing and can interact with website.
5. User has register on the system.
6. User have to logged into the system for order medicine from home.

**Postcondition:**

1. Successful: User can order for medicine from home successfully.
2. Unsuccessful: Due to server problem user can’t order for medicine from home. User can see an error message and system are asking for try again.
3. Exception : Stay in the same page if possible.

### Title: Search Equipment's.

**Actor:** User

**Scenario:**

1. User have to put the medical equipment name to search.
5. User can view the medical equipment price.

**Exception:**
1. Too many server request is not controllable for the server.
2. Too much user at a same time can cause server traffic.
3. User Input error.

**Precondition:**
1. Users have devices that support internet service.
2. Users have internet connection.
3. Users are familiar with web browsing and can interact with website.
4. User has to register on the system.
5. User have to logged into the system for search medical equipment's.

**Postcondition:**

1. Successful: User can search medical equipment successfully.
2. Unsuccessful: Due to server problem and database error user can’t find the equipment. User can see an error message and system are asking for try again.
3. Exception : Stay in the same page if possible.

### Title: Billing System.