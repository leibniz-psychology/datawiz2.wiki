# Functional requirements

1. DataWiz must be able to read data encoded from R and SPSS (covering datatypes and missing values).
2. DataWiz must provide a Single-Sign-on via Keycloak.
3. DataWiz must be implemented with Symfony.
4. DataWiz must be reachable over HTTPS.

# Non-functional requirements

1. DataWiz should have loading times for every view under 750ms tested with the internal Symfony profiler.
2. DataWiz must be maintanable by our operations team with a communicated interface between dev and ops.
3. DataWiz should recover from any outage without human intervention.