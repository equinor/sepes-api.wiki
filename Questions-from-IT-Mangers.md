**General**
* Which business area is the solution meant for?
* Who are the users?
* Application description (brief)
* Main technologies (programming languages, frameworks, run-time environments etc)
* Where will the software be hosted?
* Link to architecture diagrams (preferably C4 Model for software architecture)

**Software Development & Software Architecture**
* Have you evaluated how the application should handle personal data, with GDPR regulations in mind? This includes logging of information that can identify a person, like name name, userID, email, etc.
* Is the software subject to export control?
* Have you made your software open source? If not, please explain why.
* If you are considering bying (or already have bought) software tools, frameworks, libraries; Have you evaluated open source alternatives?
* If you are considering consuming services based on proprietary software; Have you evaluated alternative services based on open source software?
* Does the team follow a documented Software Development Lifecycle Process? Describe very briefly.
* Do you do auditable code reviews for at least the major/central parts of the code?
* Do you deliver your software in iterations, with short feedback loops?
* Do you have a process for continuous improvement (e.g. by regular retrospectives)?
* Do the software developers have direct contact with the users of the software?
* Do you have an automated CI/CD pipeline?
* Please describe (using keywords) how the software is being tested?
* Do you have automated tests, run as part of your CI/CD pipeline?
* Have you assessed the technical debt in the software? How will you handle it?

**Data & Information Architecture**
* Where is data in your application coming from?
* How is the data flowing into your application?
* How will other applications consume data from your application?
* Must your application be kept in sync with other applications (where same or related data appears multiple places? If yes, how are they kept in sync (e.g. Event-based? Sync-based?)
* Is data in your application immutable, i.e. data is never updated or deleted? Are there any special requirements regarding retention?
* Is your application considered to be "systems of records" for all data or a subset of data in the application? I.e. It holds the source of truth. If there is a deviation between another system and system of record, the value in the system of record is by definition the correct one.
* Is your application considered to be a "derived data system", i.e. data in your application is the result of taking some existing data from another system and transforming or processing it in some way. If you lose the derived data in your application, can you easily re-create from the original sources?
* If we want to exit the application, but keep data usable other places - how do you plan doing that?
* Is your data named / structured / modeled according to established international or national open standards?

**Security and information management**
* Have you assessed how the information sensitivity impact the security in the software?
* If you will move data into the cloud, in many cases a Risk Assessment must be performed. Have you done this, if relevant?
* Will you (or have you) ordered a penetration test?

**Operations**
* Has the RunBook been created?
* Has service design been done?
* Do you have any operational monitoring of the application?
* What have you done to ensure reliability and resilience in the software?
* What have you done to make it as easy and efficient as possible to operate the solution (reducing Total Cost of Ownership)?