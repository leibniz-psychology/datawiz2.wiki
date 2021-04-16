# Preface

**must** - this requirement is needed and can't be skipped

**should** - this requirement is recommended and will provide value, but can be skipped

**could** - this requirement is not needed and optional

# Requirements

Requirement elicitation is hard and without a requirement engineer in our team, we will most likely make mistakes on the way. This is the first draft to collect all known requirements.

## Functional

- [x] DataWiz must work with the future (5.4) Symfony Long-Term-Support.
- [x] DataWiz must use Uuid's for all internal identifiers.
- [x] DataWiz should be able to be developed localy without any setup (database, sso, s3, etc.).
- [x] DataWiz should provide automations for the most used developer tasks within his own codebase.
- [x] DataWiz must provide different environment profiles like production and development.
- [x] DataWiz should be able to switch third party integration between every provided environment.
- [ ] DataWiz must be documented for future contributors
- [ ] DataWiz must administer the application specific access rights within his own data storage.
- [ ] DataWiz should provide a systematic way to expand certain functionality (Api integration, Input data formats)
- [ ] DataWiz must provide Api endpoints for basic communication with different services (input and output).
- [ ] DataWiz must be able to read data encoded from R and SPSS (covering datatypes and missing values).
- [ ] DataWiz must provide a Single-Sign-on via Keycloak.
- [x] DataWiz must be reachable over HTTPS.
- [ ] DataWiz must always fail gracefully, if any third party service is non-reachable.
- [ ] DataWiz must signal any significant states for the data of the user

## Non-functional

- [x] DataWiz should provide reuseable 'modules' for other products within our organisation.
- [x] DataWiz should require minimal input for any desired 'code administration' part.
- [x] DataWiz should have a single source of truths for all documentations.
- [ ] DataWiz could support high-availibility.
- [ ] DataWiz should have loading times for every view under 750ms tested with the internal Symfony profiler.
- [ ] DataWiz must be maintanable by our operations team with a communicated interface between dev and ops.
- [ ] DataWiz should recover from any outage without human intervention].
- [ ] DataWiz should display the most important actions a user could take without any scolling.


#### Thesaurus

**module** - for this use-case a module is any piece of code that can run by itself within the right context. This could be a Symfony Bundle, but most likely it will be a good decoupled folder of services, interfaces etc. within DataWiz. This also includes the tooling developed for DataWiz (Makefile).

**code administration** - for this use-case all tasks needed to run DataWiz (installing dependencies, generating and appling migrations, etc.) are considered code administration. This includes deployments.

**significant states** - everything that leads to data loss or overrides.