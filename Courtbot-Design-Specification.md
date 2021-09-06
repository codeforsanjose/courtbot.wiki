This courtbot application exists to assist people who need to attend court. It provides timely reminders that help people get to court at the correct time. It may be helpful, if anyone has questions about this document, to edit it, place your questions in the document, save that and create a pull-request from it. Responses can then be made in the pull-request or in the main document.

The courtbot application has three main functions:

* connect to the Santa County Court site, at pre-defined intervals, and locally store case calendar information.
* allow a person to connect a phone number and a case number and save this connection.
* find case-connected phone numbers and text information to the phone number one or more times, at pre-determined intervals before a required court appearance.

This application can be implemented as four separate projects. This would give us flexibility in enabling code or implementation re-use. These four projects can be:

1. a UI project which connects to REST endpoints,
2. a data service which vends data via a REST protocol,
3. a service which sends texts via a texting service,
4. a service which stores notification preferences and initiates notifications, connecting the other three services.

## Court Data Needs

The court website in Santa Clara County has a REST service behind it which vends data as JSON files. The keys to each court appearance on the calendars consists only of the case numbers, the list of parties and the scheduled time for the court appearance.

Strictly speaking, this service does not require any links to anything but the case number and scheduled time. The name of the parties may be helpful if we have an interface through which someone can locate their case, but this feature is not planned for the current release. On the other hand, we get the parties information with the response no matter what. It is just as easy to store it as not, while the application is not storage-constrained.

It has been brought up that we can decide not to store the court data and only fetch it when we need it. The application would be simpler if it does not store data. It would also mean that we do not need to worry about changes to the court data, such as when court dates are re-scheduled before they occur.

One reason to store the data ourselves, though, is to reduce risk. It is a general principle of engineering that, when one is building a system linked to other systems, constructing things so that a failure in one system immediately leads to a failure in other systems is not a good idea. There are times when data is extremely time dependent, such as stock prices in a stock market or bid information in an auction. Court data is not of this type. Court appearances are, in general, scheduled weeks or sometimes months in advance.

Another reason is that, because of how court appearances are scheduled, we do not have to worry about court dates being changed. In general, court appearances are only scheduled at other court appearances. Before an arrested person is arraigned, there is no scheduled court data as such. But there is also no case number before arraignment. At an arraignment, a subsequent court appearance is scheduled. Also, I believe that a court will only schedule one court appearance at a time. It may be known that several court appearances are needed, but the date and time of each one is only set at a court appearance. So the court calendar is, in general, only added to. 

Also, it is easy to write code which looks at a newly observed court appearance on the calendar and determines, in the stored data, if this case number was seen to have scheduled at another future time. One then conforms that the previously observed court appearance date does not appear in the newly fetched calendar, whereupon one can delete the previously observed court appearance date and store the newly fetched court appearance date.

## Connecting Court Appearances and Phone Numbers

All that is needed here is that we connect a scheduled court appearance with a phone number. We do not need any other information about the person requesting a notification and, since any information we would collect about the requester would be PII (Personally Identifiable Information), it is better to not collect it.

We do need to keep the phone number and we can do that securely. See this [OWASP Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) on storing passwords. We can use the same techniques to store the phone number after it has been salted and peppered to ensure that it can be stored safely and retrieved when needed.

This implies that any person can ask to be notified about any case appearance. This may not be within our goals, but I cannot think of any reasons we should be bothered by this. The court appearance information is completely public and so notifying any person about any court date does not impinge upon any rights to privacy.

## Notifications of Court Appearances

We can use one of a few or several different providers to send text messages. I would suggest that there no important technical differences between them. The APIs are not complex and there is only so much one can do. Non-technical considerations should probably drive our decision on which texting provider to use.

We can notify at different times. Existing implementations may only notify once, one day before a court appearance date. I think we can do something a little smarter than that, but this is a good MVP design goal.



##  Comments

ying: The actual elaboration of the design is a bit terse, please expand them.

rrk: I think it makes sense that a first version is a bit terse. We can all participate in writing this, yes? ("Version control means never having to say you are sorry.")

ying: Other content relating to data has been discussed in the tasks as well as in the meeting-minutes.  They are good to include to explain why we determine what data is needed. 

rrk: I am not sure about this suggestion. I think that meeting minutes stand by themselves, to represent the discussion that occurred in the meeting. This design document is an attempt to capture my thoughts on the design. I do not feel that I should  or can represent someone else's viewpoint. Anyone can make changes to the design doc if they feel that they made a point in a meeting which is not captured in it.

ying2: It was a statement about how the data was included.  We probably should include data in the design consideration section 


ying: 1. Please add additional details to the UI and user experience. (component 1) 
   - What does this UI do ?
   - What REST services would this UI require? 
   - Is this UI mobile enabled? web page? etc? 

rrk: I am deliberately not giving much detail to the UI design. UI design is not really in my skill set. For myself, I do apps that showcase data and I have minimal UIs for them. Can someone else take on this job? Or can we find someone to do it?

ying2: That is ok. The idea for design doc is to have a vision of how this application should work.  We can hash it out as a team. 


ying: 2. Please add additional details to the data service. (component 2) 
   - What does this data service do? 
   - Is this the REST services that this UI connects to?

rrk: I have not gotten to designing the REST endpoints yet. The data job is always the same though: CRUD (Create, Retrieve, Update, Delete). The answer to the second question is yes.

ying2: Ok. We may do: frontend <-> frontend REST <-> backend REST.  This shields the backend REST api to be exposed. But we can think about it. 


ying: 3. Notification of court date / services (component 3) 
   - Is this a cron job? or is this service triggered when? 
   - If this is a cron job, then how often would this run? 

rrk: This is an implementation question, and not really something needed in a design document. If we decide, in the design document, that notifications should be go out on a schedule, then an implementer can find any of a number of tools to do that.

ying2: We should decide on the behavior, so that there are enough details for people who want to implement this.  


ying: 4. Data details.  It seems that the discussion goes back/forth relating to whether we keep data or we don't keep data. 
   - per "Connecting Court Appearances and Phone Numbers" - i think we will be keeping phone data.  I also agree that we don't need to require that the person wanting to be notified for a specific case is related to the case.  Any phone number should be fine.

rrkL +1

ying: 5. Any particular framework for these tasks ?

rrk: I am not trying to answer this question yet. 

ying2: ok. 

