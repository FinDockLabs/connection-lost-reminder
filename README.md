## FinDock Connection Lost Reminder Flow

Production </br>
<a href="https://githubsfdeploy.herokuapp.com?owner=FinDockLabs&repo=connection-lost-reminder&ref=main">
  <img alt="Deploy to Salesforce"
       src="https://raw.githubusercontent.com/afawcett/githubsfdeploy/master/deploy.png">
</a>


Sandbox </br>
<a href="https://githubsfdeploy.herokuapp.com?owner=FinDockLabs&repo=connection-lost-reminder&ref=main">
  <img alt="Deploy to Salesforce"
       src="https://raw.githubusercontent.com/afawcett/githubsfdeploy/master/deploy.png">
</a>


A simple scheduled Flow template that sends a daily email while the WebHub or ProcessingHub connection is lost. Each application gets its own email.

The flow reads the latest FinDock Log of the WebHub and ProcessingHub connection heartbeats. When the latest log is an error, the connection is still lost and an email with the log message is sent for that connection. Once the connection is restored, the heartbeat logs a "connection restored" message and the emails stop.


## Requirements

- FinDock with the WebHub and/or ProcessingHub connection heartbeat.
- By default, the flow uses the Support & product contact email(s) defined in the FinDock Setup on the Contact settings page. You can override this by manually defining email receiver(s) in the flow configuration.

## Installation

Simply install and activate the flow (Scheduled Flow - FinDock Connection Lost Reminder). The flow runs daily and includes Start Date and Frequency options. Before activating the flow, be sure the Contacts settings are correct in FinDock Setup and/or manually define email receiver(s) in the flow. Then, activate the flow as normal from the Flow page in Salesforce Setup.

To deploy the flow to your Salesforce environment, you can:
- use `sf project deploy start`.
- press the "Deploy to Salesforce" button at the top of this README and then press "Login to Salesforce" in the top right of your screen.
- any other deployment method you prefer.

## Contributing

When contributing to this repository, please first discuss the change you wish to make via an issue or any other method with FinDock before making a change.
