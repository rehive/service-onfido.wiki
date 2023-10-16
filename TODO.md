There are some additional features that should be added to this extension as the project matures:

- Generate Onfido applicant data with all available Rehive user data. Currently applicants do not get any Rehive user data populated on them.
- Automatically update Onfido applicant data when a Rehive user's data is updated. 
- Create endpoints for viewing document and check resources so their extension status can be observed.
- Implement a cleanup task to pick up on missing updates. In the case of missed webhooks it can be useful to have some redundancy to ensure that documents/checks don't remain processing indefinitely. 
- Investigate implementing other types of "checks" that Onfido supports.
