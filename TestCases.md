# Test Cases for Login page of School 21 platform.

## Test Case 1 - Valid Login 

**ID:** TC_O1

**Title:** Login with valid credentials

**Steps:** 
- Open login page on this domain: "https://platform.21-school.ru/"
- Enter valid nickname
- Enter valid password
- Click "Log in" button

**Expected result:**
- User is redirected to the dashboard**


## Test Case 2 - Invalid nickname

**ID:** TC_02

**Title:** Attept to login with invalid nickname

**Steps:**
- Open login page on this domain: "https://platform.21-school.ru/"
- Enter invalid nickname
- Enter valid password
- Click "Log in" button

**Expected result:**
- User must to recive error message about invalid nickname.

## Test Case 3 - Invalid password

**ID:** TC_03

**Title:** Attept to login with valid password 

**Steps:**
- Open login page on this domain: "https://platform.21-school.ru/"
- Enter valid nickname
- Enter invalid password
- Click "Log in" button


**Expected result:**
- User must to recive error message about invalid password.


## Test Case 4 - Login with UPPERCASE nickname


**ID:** TC_04

**Title:** Login with valid uppercase nickname

**Steps:**
- Open login page on this domain: "https://platform.21-school.ru/"
- Enter valid nickname at uppercase format.
- Enter invalid password
- Click "Log in" button


**Expected result:**
- User must redirect to the dashboard.




## Test Case 5 - Login with UPPERCASE password


**ID:** TC_05

**Title:** Attept with valid uppercase nickname

**Steps:**
- Open login page on this domain: "https://platform.21-school.ru/"
- Enter valid nickname 
- Enter invalid password at uppercase format.
- Click "Log in" button


**Expected result:**
- User doesn't need to login to site.
- User must recive a message about wrong password.

