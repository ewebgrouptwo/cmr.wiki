**Scenario**

This is a group coursework.  You will be assigned to a group.
You need to adopt agile scrum working practices, and document your meetings appropriately.  Ideally you need a database designer, an information architect, a programmer, a web designer and a tester, as well as a scrum master and product owner, but more than one person can be in any technical role.  No one is to take the role of project manager, but there could be a technical team leader.

You will get an individual grade (40%) based on your report.  There is also a group grade (60%), weighted by your contribution to the team effort (from 0% to 100%).


**Specification**

You are required to build a web-based secure role-based system for Course Monitoring Reports (CMR) in a large university.

The system must meet the following criteria:
* All courses are identified by a Course  Code (eg C12345) and are assigned to Faculties .
* All Faculties have a Pro-Vice Chancellor (PVC) and a Director of Learning and Qualit y (DLT).
* Every course is assigned a Course Leader  (CL) and a Course Moderator  (CM) for an academic year.  
* A CL may have one or more courses to report on, and needs to do a CMR each academic year for each course.
* The CMR  is stored in a database across a number of fields (not as a document).
The University of Greenwich example CMR can be used as the template (available from http://www.gre.ac.uk/offices/aqu/qa_handbook), or the product owner can research to find appropriate requirements.
* Once a CMR is submitted by the CL, the system emails a copy of the CMR to the CM for approval.  
* Once approved by the CM, a copy of the CMR is also sent to the PVC and DLT of the Faculty.
* The CL and CM can only access their own CMRs until they are approved, and PVCs and DLTs can view all approved CMRs for all Faculties.
* An administrator account is to be used to maintain the data of courses, staff and roles.
* A guest account for each Faculty can be used to view approved CMRs and to see statistical reports and exception reports.
* All CMRs must be commented on by the DLT for the Faculty within 14 days
* When the DLT response is submitted a copy of the CMR is sent to the CL and CM of the course, and a copy is also sent to the PVC and DLT of the Faculty.
* The interface must be suitable for all devices (eg mobile phones, tablets, desktops)

**Assumptions**

You must clearly state any assumptions you make.

**Reports**
A number of reports need to be made available.  For example
*  Statistics
 * Number of completed CMRs for each EE for each academic year
 * Percentage of completed CMRs for each Faculty for any academic year
 * Percentage of CMRs with responses for each Faculty

* Exception reports
 * Courses without a CL or CM.
 * Courses without a CMR for each Faculty for any academic year.
 * CMRs without a response, listed with the days since the CMR was submitted.

**Tasks**

1. Work as a team using agile scrum methods to develop and test a secure web-based system to meet the above specification.

2. Create a brief screencast recording (including screen and sound) demonstrating the key functionalities of the system. This can be created using any suitable software (eg Camtasia or Jing) and hosted securely on the cloud.

3. Present the finished product to a non-technical audience to try to persuade them to purchase your system.

4. Document the system to an appropriate standard, including an evaluation of the design process you followed and your reflection on the finished product, and on the contributions of your team members.

 
**Deliverables**

1. A Group Repository containing all the artefacts produced by the team (eg ERD, minutes, test log, product backlog) with a menu allowing easy access to its content.  The repository must be secure, but accessible by the Greenwich moderator.

2. An Individual PDF Report
The report must give the URL of the Group Repository, the Screencast and the website and any usernames or passwords needed to access it.  The individual component of the marking will be based on your report, so ensure this has evidence that your system meets the specified requirements. The text in your individual report must be entirely your own words.

3. A Presentation and Screencast
You must be present as part of the team that presents the finished product to your tutor, and should contribute to the screencast.  The presentation should be pitched at a non-technical audience to try to persuade them to purchase the product; the screencast should demonstrate the functionality of the system
