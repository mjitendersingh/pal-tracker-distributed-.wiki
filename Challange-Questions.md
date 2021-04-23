## Challenge questions of "Distributed Systems" lab
(Component-based application architecture)
- If you are responsible for a greenfield project, would
  you start with Microservice architecture or monolith
  architecture? Why?
- In the component architecture, what is the role of
  component and what is the role of application? How
  would you divide the required logic between the two?
- Why are we using a single repository for all 4 microservices?
  Isn't it a violation of the first rule of 12 factor app guidelines?
(Database related)
- In the "pal-tracker-distributed", we use 4 different
  databases, one for each application.
  - Is it a recommended practice?
    Should we have a single database instead?
    What factors would you consider?
  - Is it possible to have database inconsistency among
    the databases if there are multiple databases?  (For example,
    a user is deleted in User database, how does other databases
    reflect that change?) What would be the consequence to
    overall application behavior?
  - Is it OK to have duplication among the multiple databases?
    (In 'pal-tracker-distributed", we don't have any duplicate data.)
  - Is distributed transaction possible in micro-service architecture?
- Application code should be insulated from data access logic?
  How do we achieve that in the "pal-tracker-distributed"?
(Monolith to Microservices - Database related)
- What strategies can we take to break up tangled database schema
  (maybe with foreign key relationship among themselves)
  when migrating monolithic application to micro services?
(Event-driven architecture)
- What would be the use cases where even-driven architecture
  is prefered?
- Would it make sense to use event-driven architecture
  in the current form of pal-tracker-distributed app?
  (In other words, would it make sense
  to make the invocation of the registration server
  from other 3 servers event-driven?)
(pal-tracker-distribtued app)
- Why are there variations of a domain class, for example,
  why are there `TimeEntryForm`, `TimeEntryInfo`, `TimeEntryRecord`,
  `TimeEntryFields` classes? Where are they used?
- When Timesheet server needs to talk to registration server via
  REST call, where does the Timesheet server finds the address
  of the registration server?
- Why is ProjectClient code duplicated in backlog, timesheets, allocation
  server apps?
- Why do we have projects, accouts, users in a registration server?
  (In other words, why we did not have separate server for each of domain
  objects? Hint: See @Transactional in the RegistrationService class) (edited) 