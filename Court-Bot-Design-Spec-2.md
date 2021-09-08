This document is based off the original document: https://github.com/codeforsanjose/courtbot/wiki/Courtbot-Design-Specification - but to include additional detailed content. 

## Overview
This is for the Santa Clara County court system.  This courtbot application exists to assist people who need to attend court. It will provide timely reminders that help people remember when they need to be at court. Missing a court date generally adds additional burden to a person who may already be in financial distress, so this tool is aiming to improve the likely chances that a person would show up in court.


## Use case
- User provides a phone number and a case number to be alerted for via a web form (or text).
- User is notified via text - alerting them that court date is imminent. This information 
- User may have preferences on how soon to be notified / and frequency.  There will be a limit to the length depending on the data retrieved.
- User may want to stop notification for the specific case.
- We may additional provide court location information as part of the text. Links to directions, via car or public transportation.


## Proposed Solution
The application will consists of 3 main components as described below: 
  - UI frontend
  - Data / REST services
  - Notification service 

### UI frontend
Minimal frontend is needed for this application.  This will need to be hosted somewhere and that the connection is secure.  
- User adds notification by providing data to the frontend.
  - REST:
    - Data is passed to the next layer for add (REST / CREATE )
    - (optional) Data may be validated against Santa Clara county court case data (internal REST)
  - User receives feedback that the information is received and processed.
  - User can be notified whether this is a valid case number or not.
- (optional) User can retrieve notification information and adjust notification frequency
  - REST:
    - Data can be retrieved (REST / GET)
    - Data can be updated. NOTE: phone number + case number combo is the key to the record. (REST / POST)
- (optional) User removes notification by providing data to the frontend. Or as part of the notification to "STOP"
  - REST:
    - Data is passed to the next layer for remove (REST / DELETE)
  - User receives feedback that the information is received and processed.

Technology: We will likely want to host this application as part of the REST services below (to avoid cross site exposure).  So if we go with python REST services, we should do Django.  If NodeJS services, we can use bootstrap. 


### Data / REST services
The REST services provided will have a few functions:
  - CREATE/DELETE/GET: function for case number + phone number data. 
    - These information will need to be stored.
    - Additional data may be associated with it - such as frequency of notification if we store it: REST/POST





### Notification services 


### Open questions
  - Deployment.
  - Court cases may have multiple hearings - Do we need a function to purge? 



