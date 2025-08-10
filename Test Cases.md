**Test cases**

**Test Case 1:** Adding a new employee with valid input values  
**Priority:** High  
**Preconditions:**   
The user is logged in with an HR account.

| Steps | Test Steps | Test Data | Expected Results |
| :---: | ----- | ----- | ----- |
| 1\. | Click on the Employee section from the sidebar. | / | Employee section is displayed. |
| 2\. | Click on the "+ Add Employee" button. | / | User is redirected to “Add Employee” page. |
| 3\. | Fill in the Name field:  | "Ana" | The "Name" field displays "Ana". The avatar field shows a circle with "A" inside it. |
| 4\. | Fill in the Surname field: | “Ivanovic” | The “Surname” fields displays “Ivanovic” The avatar shows “AI” |
| 5\. | Choose Birthday date |  | The birthday date is displayed |
| 6\. | Fill in the Email field | “anaivanovic@gmail.com” | Email address is displayed, format is validated (has @) |
| 7\. | Choose Enroll date |  | Enroll date is displayed |
| 8\. | Fill in the contact field (phone number) | “635292064”, “65433129” | Phone number is displayed, valid 8-digit or 9-digit number format is accepted |
| 9\. | Fill in the Team field | “QA” | Team name is displayed |
| 10\. | Choose Gender |  | The gender is displayed |
| 11\.  | Fill in the Unique ID field | “Q321” | Unique ID is displayed |
| 12\.  | Fill in the Position field | “Qa tester” | Position is displayed |
| 13\. | Choose Relationship status |  | Relationship status is displayed |
| 14\. | Choose Locations |  | Selected locations are displayed |
| 15\.  | Choose Tier |  | Selected Tier is displayed |
| 16\. | Click on “Add” to add the employee |  | The employee is added and his information is saved. Message: “Employee created successfully” appears. The user is redirected to the Employees page. Employee appears in the list with correct details |

**Test case 2**: Adding a new employee with invalid email address  
**Priority:** High  
**Preconditions:**   
The user is logged in with an HR account.

| Steps | Test Steps | Test Data | Expected Results |
| :---: | ----- | ----- | ----- |
| 1\. | Click on the Employee section from the sidebar. | / | Employee section is displayed. |
| 2\. | Click on the "+ Add Employee" button. | / | User is redirected to “Add Employee” page. |
| 3\. | Fill in the Name field  | “Milos” | The "Name" field displays "Milos". The avatar field shows a circle with "M" inside it. |
| 4\. | Fill in the Surname field  | “Petrovic” | The “Surname” field displays “Petrovic”. The avatar shows “MP” |
| 5\. | Enter Email address in an incorrect form | “hejhej”  “hejhej@” “hejhej@gmail” | Error: “invalid\_email” On submission,if @ is missing, error message appears “Please include an @ in the email address. “Hejhej” is missing a ‘@’”. If the input includes the symbol @ but the email address is incomplete, the following message appears: “Please enter a part following ‘@’. hejhej@.is incomplete ” For hejhej@gmail, there is an error message “invalid email” |
| 6\. | Select locations |  | Selected locations are displayed |
| 7\.  | Select Tiers package  |  | Tier package is displayed |
| 8\.  | Click “Add” |  | Form is not submitted, the above mentioned error message appears. |

**Test case 3**: Adding a new Tier with valid input values  
**Priority:** High  
**Preconditions:**   
The user is logged in with an HR account.

| Steps | Test Steps | Test Data | Expected Results |
| :---: | ----- | ----- | ----- |
| 1\. | Click on the Settings section from the sidebar. |  | Settings section is displayed. |
| 2\. | Click on the "+ Add Tier" button. |  | “Add Tier” window is displayed  |
| 3\. | Fill in the Name field | “Tier 1” | Name is displayed |
| 4\.  | Fill in the Description field | “This is the first tier” | The description is displayed |
| 5\. | Enter numeric value in currency  | “10000” | Value is displayed and it is calculated into tokens (divided by 20\) |
| 6\.  | Click on “Add” |  | The Tier is saved. Tier appears in the list with correct details |

**Test cases \- mobile app**

**Test Case 1:** Log In on Instagram mobile app  
**Priority:** High  
**Preconditions:** Instagram app is installed  
User already has a registered account  
Device has an internet connection

| Steps | Test Steps | Test Data | Expected Results |
| :---: | ----- | ----- | ----- |
| 1\. | Open the Instagram mobile app | / | The login page is displayed  |
| 2\. | Enter a valid username | test.user | Username appears in the text field exactly as entered |
| 3\. | Enter the correct password | test.password123\! | The password field hides the characters with dots. "Show" icon (if present) toggles visibility. |
| 4\. | Tap on the "Log In" button |  | The user is successfully logged in No error messages are shown User is redirected to their feed. Correct account details (profile picture, username) are visible in the feed. |

**Test Case 2a:** Liking a post from Instagram feed via double tap  
**Priority:** High  
**Preconditions:** User is logged in  
Home feed is loaded

| Steps | Test Steps | Test Data | Expected Results |
| :---: | ----- | ----- | ----- |
| 1\. | Open the Instagram mobile app Scroll to the desired post  | / | Post is visible with heart icon in default state (not liked).  |
| 2\. | O Double-tap anywhere on the post (image/video) | / | Heart animation appears over the post, heart icon turns red, like count increases by 1\.  |
| 3\. | Refresh the app and  find the post again |  | The like is saved. Heart icon is still red, like count persists.  |

**Test Case 2b:** Liking a post from Instagram feed via heart icon  
**Priority:** High  
**Preconditions:** User is logged in  
Home feed is loaded

| Steps | Test Steps | Test Data | Expected Results |
| :---: | ----- | ----- | ----- |
| 1\. | Open the Instagram mobile app Scroll to the desired post  | / | Post is visible with heart icon in default state (not liked).  |
| 2\. | O Tap the heart icon under the post | / | Heart animation appears over the post, heart icon turns red, like count increases by 1\.  |
| 3\. | Refresh the app and  find the post again |  | The like is saved. Heart icon is still red, like count persists.  |

