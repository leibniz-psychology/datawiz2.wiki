Requirement elicitation is hard and without a requirement engineer in our team, we will most likely make mistakes on the way. This is the first draft to collect all known requirements.

# Functional requirements

- [ ] DataWiz must be able to read data encoded from R and SPSS (covering datatypes and missing values).
- [ ] DataWiz must provide a Single-Sign-on via Keycloak.
- [ ] DataWiz must be implemented with Symfony.
- [ ] DataWiz must be reachable over HTTPS.

# Non-functional requirements

- [ ] DataWiz should have loading times for every view under 750ms tested with the internal Symfony profiler.
- [ ] DataWiz must be maintanable by our operations team with a communicated interface between dev and ops.
- [ ] DataWiz should recover from any outage without human intervention.