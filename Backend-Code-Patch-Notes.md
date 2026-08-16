# **August 16th, 2026 [v1.7]**

## Bug Fixes
### February 29th [Issue #12]
* Added code to check if the current year is a leap year (photo of flow chart used).
* If the year is a leap year the code will adapt the date (February 30 --> March 1).
<img width="822" height="649" alt="Screenshot 2026-08-16 190911" src="https://github.com/user-attachments/assets/494e9a9b-9812-438e-8e65-444d285b736b" />

### 2026 Constant [Issue #13]
* The year is now set to be the current year instead of 2026, therefore when the input year is before the current year it is set to the current year not 2026.

## Aditions
### Clear Comments [Issue #10]
* Added comments throughout the code to improve readability.
* 4 Comments added to section 1.
* 18 Comments added to section 2.
* 3 Comments added to section 3.
* 4 other comments added.

***

# **August 15th, 2026 [v1.6]**

## **Added Console Logging**
### console.log() 
* Denotes sections or tasks.
### console.info()
* Denotes information.
### console.warn()
* Denotes possible issues or corrections made by the code.
### console.error()
* Denotes known bugs or problematic code.

## **Added create_keys() function** 
* Creates and store a 5 character string unique to each event. 
* This section is denoted by a [1] in console logging.
* Uses a custom 36 character alphabet (abcdefghijklmnopqrstuvwxyz0123456789).
* 60 466 176 possible combinations.
 * Because the discord username is also part of the keys system the possible combinations become around 2 billion.

## **Added form_submission(form) function** 
* Handles the main processing of parsing and sending the answers on the google form. 
* This section is denoted by a [2] in console logging.
 * Logs have been added to before the for loop (denotes entering the for loop), during each for loop (denotes which question is being checked and the answer), and after the for loop (denotes the end of the loop).
 * Console logs if the year entered in the form is already in the past.
 * Console logs if the day entered is not possible for the current month.
* Added a for loop that circles through questions until it has checked every question and the corresponding answer.
* Added "year correction" to default to 2026 if the year entered is in the past.
* Added Switch to check the month and convert to a number (0 index).
* Added a day check which will roll over days if the amount of days is more than the current month.
* Added time formatting to properly send the time/date to the calendar.

## **Added upload_calendar(evntName, evntDescription, evntLocation, evntDate, key, username) function**
* This section is denoted by a [3] in console logging.
* Logs denoted when the event adding process starts and send the key and username.
### evntName
* Stores the name of the event.
### evntDescription
* Stores the decription of the event.
### evntLocation
* Stores the location of the event.
### evntDate
* Stores the date of the location.
### key
* Store the key generated in the create_keys() function.
* Stored in the event as metadata.
### username
* Stores the Discord username of the event creator.
* Stored in the event as metadata.