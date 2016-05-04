[TOC]
## Experimenter interfaces

vcweb has pre-built experimenter user interfaces for managing experiments, experiment configurations, and subject
recruitment but allows for arbitrary participant interfaces.

### Experiment configuration
Experiment configurations are clonable, sharable, and editable online. To modify an experiment configuration, first
clone it and then modify your copy of it.
![Editable experiment configurations](screenshots/boundary-effects-configuration.png "Experimenter dashboard: Editable experiment treatment configurations")

### Starting a new experiment
First select an experiment treatment to run.
![Start a new experiment](screenshots/start-new-experiment.png "Experimenter dashboard: Start a new experiment")

### Registering participants with the experiment

Once you know the _exact number_ of participants that will be participating in your experiment, proceed to this step.
If participants will be physically present for the experiment you can generate @mailinator.com addresses and hand
them out to each participant along with their password. 

![Participant registration](screenshots/experiment-participant-registration.png "Registering participants with your experiment")

### Monitor experiments in real-time

The experiment monitor page enables experimenters to observe and control the status of their experiment in real-time,
for example transitioning all participants from one round to the next.

![Monitor a new experiment](screenshots/monitor-experiment.png)

### Subject recruitment

You can use vcweb to send invitations to randomly selected subjects to participate in your experiment.

![Subject recruitment](screenshots/subject-recruitment-1.png "Subject recruitment: Create and manage experiment sessions and randomized invitations to a subject pool")

## Participant interfaces

Existing participant UIs have been implemented using Sencha Touch, jQuery Mobile, Bootstrap 3, and Knockout JS. If you
are developing a new experiment, you are free to use as much of the existing scaffolding for these tools as you want or
ignore them completely and roll your own.

### Boundary Effects
![Boundary Effects Experiment Interface](screenshots/boundary-effects.png "Example participant interface for the boundary effects experiment")

### Lighter Footprints

The participant interface for the Lighter Footprints experiment was designed by [Fervor Creative](http://fervorcreative.com/). Thanks, Fervor! 
<sub>Also, sorry we were not able to implement your design to spec, we ran out of time.</sub>

![Lighter Footprints Experiment Interface](screenshots/lighter-footprints-1.png "Example participant interface for the lighter footprints experiment")
![Lighter Footprints Experiment Interface](screenshots/lighter-footprints-2.png "Example participant interface for the lighter footprints experiment")
![Lighter Footprints Experiment Interface](screenshots/lighter-footprints-3.png "Example participant interface for the lighter footprints experiment")

### Forestry
![Forestry Experiment Interface](screenshots/forestry.png "Example participant interface for the forestry experiment")
