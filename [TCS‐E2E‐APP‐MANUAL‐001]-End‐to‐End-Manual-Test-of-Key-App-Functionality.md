# Overview
This End-to-End was introduced to cover the missing autoamted End-to-End test and they should endure, that no regressions are released to the customer and that new functionalities work as expected. The tests are executed as part of the manual release process.
Both (tests and the release) must be automated with further development.

**Document Identifier**: TCS-E2E-APP-MANUAL-001
## Test Items
* Mobile App (Release Candidate)
* Integration to Backend Server

## Change History 
* 2025-05-09: Initial test version

# Test case 1 - Personal data functionality
Prerequisite: Login with an active account

## Steps
1. View Profile - User taps on the "Profile" section
2. Open your Personal Data - User can see the maintained personal data
3. Delete an entry - User deletes an Entry and the deletion reports no error

# Test case 2 - Basic assistant Chat
Prerequisite: Login with an active account

## Steps
1. View Home section - User taps on the "Home" section
2. Enter a  healthy eating related question - E.g. "Which kind of food should I eat in the evenings?"
3. Submit your question - User taps the submit button and the new chat starts
4. Read the answer - Verify if your question was answered
5. Ask follow-up question - E.g. "Provide me with a good recipie for tomorrow which follows your advice"

