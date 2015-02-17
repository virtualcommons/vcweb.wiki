#Lighter Footprints Protocol

### Subject Recruitment

* Create a single ExperimentSession via the subject recruitment at /subject-pool, set the start date / end date on Monday at midnight - Friday at 11:59 PM and capacity to number of requested participants. The location is Online.
* Create Invitations for N * capacity and set the following fields
* Invitation subject: [vcweb] experiment invitation
* Invitation text: 

> We are conducting experiments that investigate how people think, act, and make decisions and would like to invite you to participate in an online experiment. It will be scheduled over the course of 5 days where you will be able to participate by signing into the experiment website and performing virtual actions on the website. The expected time commitment is about 2 minutes a day and your participation in this study is completely voluntary.

> For participating in this study, you can earn up to $25 ($5 per day) depending on the decisions you and the other participants make during the experiment. After the experiment is completed you will have until `final-payment-date` to collect your payment in person at the Tempe campus. After you've signed up for the experiment session below you will receive an email on Sunday evening, `day-before-experiment-starts`, with more detailed instructions on how to log in and the rules of the exercise. 

> Please note that the start time of 12:00 AM in the session below is when the experiment will become available. You do not need to be physically present at any location in order to participate, this is a purely online experiment.

* Make sure to edit the `final-payment-date` and the `day-before-experiment-starts` dates
* Preview message, verify, and then send invitations. Sending emails to over a thousand students takes a long time, the browser will probably time out.

### Verify Experiment Configuration
Verify experiment parameterizations - there is a test suite but manual inspection of the participant interface is still needed to ensure that the logic to switch between treatment information displays are working correctly.

### Verify Email Templates
Verify that the emails that are sent out are correct. This includes the experiment registration email (templated at experiment/lighterprints/templates/lighterprints/email/experiment-registration.txt) and customized when registering participants for the experiment.