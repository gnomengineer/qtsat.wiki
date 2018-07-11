# System Scope and Context

this chapter describes the environment, scope and context of the project. Who uses QtSat? what does it depend upon?

## Business Context
[[puml/business_context.png|alt=business context]]

* User: combines all users (teacher, space engineer, radio amateur) which reads data from the dashboard
* VHF/UHF Receiver: a amateur radio station which collects satellite signals and feeds them into the dashboard
* Storage: a cloud based solution via a REST API accessible storage for collected data

## Technical Context
[[puml/techincal_context.png|alt=techincal context]]

| Service | Protocol | Description |
|---|---|---|
| SatelliteServer | REST | REST API over HTTP to read and write data. |
