# User stories

## US1 - User story 1 : Sign Up

**As** a guest user,\
**I want** to create my account\
**so that** I can login to the system.

### Entering the first name
#### US1-S1 - Scenario 1: The first name is optional.
**Given** I started the sign up wizard\
**and** I tapped to the first name text field\
**and** the keyboard was presented\
**when** I don't want to enter the first name\
**and** I tap to the next button\
**then** the email text field should be showed.

#### US1-S2 - Scenario 2: The first name limits 200 characters.
**Given** I started the sign up wizard\
**and** I tapped to the first name text field\
**and** the keyboard was presented\
**when** I enter more than 200 characters\
**then** the first name field only accepts 200 characters.

### Entering the email
#### US1-S3 - Scenario 3: The email is required.
**Given** I started the sign up wizard\
**and** I went to the step to enter the email\
**and** the email text field was focused on\
**and** the keyboard was presented\
**then** the next button are disabled.

#### US1-S4 - Scenario 4: The email is invalid.
**Given** I started the sign up wizard\
**and** I went to the step to enter the email\
**and** the email text field was focused on\
**and** the keyboard was presented\
**when** I enter an invalid email\
**then** the error message "The email is invalid" is showed\
**and** the next button are still disabled.

#### US1-S5 - Scenario 5: The email is valid.
**Given** I started the sign up wizard\
**and** I went to the step to enter the email\
**and** the email text field was focused on\
**and** the keyboard was presented\
**when** I enter a valid email\
**then** no error message is showed\
**and** the next button are enabled\
**when** I tap to the next or go button\
**then** the password field should be showed.

#### US1-S6 - Scenario 6: The email limits 200 characters.
**Given** I started the sign up wizard\
**and** I went to the step to enter the email\
**and** the email text field was focused on\
**and** the keyboard was presented\
**when** I enter more than 200 characters\
**then** the email field only accepts 200 characters.

### Entering the password
#### US1-S7 - Scenario 7: The password is required.
**Given** I started the sign up wizard\
**and** I went to the step to enter the password\
**and** the password field was focused on\
**and** the keyboard was presented\
**then** the next button are disabled.

#### US1-S8 - Scenario 8: The password is invalid.
**Given** I started the sign up wizard\
**and** I went to the step to enter the password\
**and** the password field was focused on\
**and** the keyboard was presented\
**when** I enter an invalid password\
**then** the error message "The password must have at least 6 characters and less than or equal 200 characters and contains at least 1 lowercase, 1 uppercase and 1 special character" is showed\
**and** the next button are still disabled.

#### US1-S9 - Scenario 9: The password is valid.
**Given** I started the sign up wizard\
**and** I went to the step to enter the password\
**and** the password field was focused on\
**and** the keyboard was presented\
**when** I enter a valid password\
**then** the next and go button are enabled\
**when** I tap to the next button\
**then** the website field should be showed.

#### US1-S10 - Scenario 10: The password limits 200 characters.
**Given** I started the sign up wizard\
**and** I went to the step to enter the password\
**and** the password field was focused on\
**and** the keyboard was presented\
**when** I enter more than 200 characters\
**then** the password field only accepts 200 characters.

### Entering the website
#### US1-S11 - Scenario 11: The website is optional.
**Given** I started the sign up wizard\
**and** I went to the step to enter the website\
**and** the website field was focused on\
**and** the keyboard was presented\
**when** I don't want to enter the website\
**and** I tap to the next button\
**then** the term of use should be showed.

#### US1-S12 - Scenario 12: The website limits 200 characters.
**Given** I started the sign up wizard\
**and** I went to the step to enter the website\
**and** the website field was focused on\
**and** the keyboard was presented\
**when** I enter more than 200 characters\
**then** the website name field only accepts 200 characters.

#### US1-S13 - Scenario 13: The website is invalid.
**Given** I started the sign up wizard\
**and** I went to the step to enter the password\
**and** the password field was focused on\
**and** the keyboard was presented\
**when** I enter an invalid website url\
**then** the error message "The url is invalid" is showed\
**and** the next button are disabled.

### Viewing term of use
#### US1-S14 - Scenario 14: Term of use.
**Given** I started the sign up wizard\
**when** I go to the last step\
**then** I am able to view the term of use\
**and** the submit button is enable.

### Submitting
#### US1-S15 - Scenario 15: The email is already in use.
**Given** I submitted the sign up form\
**and** the loading indicator is showing\
**when** the app receive error about "The email is already in use"\
**then** the email field is showed\
**and** the error message "The email is already in use" is showed\
**and** the loading indicator is hiding.

#### US1-S16 - Scenario 16: The account is created successfully.
**Given** I submitted the sign up form\
**and** the loading indicator is showing\
**when** the app receive successful response\
**then** the confirmation view should be showed\
**and** the loading indicator is hiding.

#### US1-S17 - Scenario 17: The device is offline.
**Given** The device is offline (no internet connection)\
**and** I am at the last step sign up wizard\
**when** I tap to submit button\
**then** the app shows the error alert with the message "Please check your network condition and try again"

## US2 - User story 2: Light And Dark Mode

**As** a user,\
**I want** the application supports the dark and light style\
**so that** I can choose the better one for my eye.

#### US2-S1 - Scenario 1: Light mode.
**Given** I set up the appearance setting to light mode\
**when** I open the application\
**then** it should show the light theme.

#### US2-S2 - Scenario 2: Dark mode.
**Given** I set up the appearance setting to dark mode\
**when** I open the application\
**then** it should show the dark theme.

#### US2-S3 - Scenario 3: Set Light/Dark automatically
**Given** I set up the appearance setting to automatic\
**when** I open the application\
**then** it should show the light or dark theme base on the current mode.

## US3 - User story 3: Localization

**As** a user, \
**I want** the application supports my preferred language \
**so that** I can use it easier.

#### US3-S1 - Scenario 1: Preferred language is English.
**Given** I set up the language setting to English\
**when** I open the application\
**then** it should show content in English.

#### US3-S2 - Scenario 2: Preferred language is Vietnamese.
**Given** I set up the language setting to Vietnamese\
**when** I open the application\
**then** it should show content in Vietnamese.

## US4 - User story 4: Automation testing

**As** the project manager, \
**I want** the app is tested automatically \
**so that** it will help to avoid breaking current feature when adding a new feature.

