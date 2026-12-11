## v8.1.0 YYYY-mm-DD
### Breaking changes
* Description ([ISSUE](https://folio-org.atlassian.net/browse/ISSUE))

### New APIs versions
* Provides `API_NAME vX.Y`
* Requires `API_NAME vX.Y`

### Features
* Add Kafka producer foundation and publish Note create domain events ([MODNOTES-295](https://folio-org.atlassian.net/browse/MODNOTES-295))
* Publish Note update and delete domain events to Kafka ([MODNOTES-296](https://folio-org.atlassian.net/browse/MODNOTES-296))
* Publish Note update and delete domain events when notes are assigned to or unassigned from records ([MODNOTES-304](https://folio-org.atlassian.net/browse/MODNOTES-304))
* Allow saving "style" attribute in notes' content ([MODNOTES-301](https://folio-org.atlassian.net/browse/MODNOTES-301))

### Bug fixes
* Set "permissions: contents: read" in maven.yml ([FOLIO-4553](https://folio-org.atlassian.net/browse/FOLIO-4553))

### Tech Dept
* Add third-party license notes to README ([MODNOTES-297](https://folio-org.atlassian.net/browse/MODNOTES-297))

### Dependencies
* Add `folio-service-tools-spring-dev 6.0.0`
* Add `spring-boot-starter-kafka`
* Add `spring-boot-starter-kafka-test`

## v8.0.0 2026-04-15
### Breaking changes
* Migrate to Spring Boot v4.x ([MODNOTES-282](https://folio-org.atlassian.net/browse/MODNOTES-282)), ([MODNOTES-293](https://folio-org.atlassian.net/browse/MODNOTES-293))

### New APIs versions
* Remove `configuration v2.0` from required interfaces

### Features
* Use static value for note types limit ([MODNOTES-274](https://folio-org.atlassian.net/browse/MODNOTES-274))
* Update an error message for note types limit reached ([MODNOTES-277](https://folio-org.atlassian.net/browse/MODNOTES-277))
* Add support for FQM entity type generation based on the mod-notes data schema ([MODNOTES-294](https://folio-org.atlassian.net/browse/MODNOTES-294))

### Tech Dept
* Refactor code to comply with Checkstyle method length limit (max 25 lines) ([MODNOTES-283](https://folio-org.atlassian.net/browse/MODNOTES-283))
* Use GitHub workflow for CI/CD ([MODNOTES-291](https://folio-org.atlassian.net/browse/MODNOTES-291))

### Dependencies
* Bump `spring-boot` from `3.4.3` to `4.0.5`
* Bump `folio-spring-support` from `9.0.0` to `10.0.0`
* Bump `jsoup` from `1.18.3` to `1.22.1`
* Bump `lombok` from `1.18.36` to `1.18.44`
* Add `spring-boot-docker-compose`
* Add `spring-boot-devtools`
* Remove `jackson-module-jaxb-annotations`
* Remove `jackson-datatype-jdk8`
* Replace `hibernate-validator` with `spring-boot-starter-validation`

---

## v7.0.0 2025-03-03
### Breaking changes
* Upgrade to Java 21 ([MODNOTES-273](https://issues.folio.org/browse/MODNOTES-273))

### Dependencies
* Bump `java` from `17` to `21`
* Bump `spring-boot` from `3.3.5` to `3.4.3`
* Bump `folio-spring-support` from `8.2.0` to `9.0.0`
* Bump `jsoup` from `1.18.1` to `1.18.3`
* Bump `lombok` from `1.18.34` to `1.18.36`

---

## v6.0.0 2024-10-30
### Breaking changes
* Remove `notes.domain.all` permission
* Rename `notes.collection.get.by.status` permission to `note.links.collection.get`

### New APIs versions
* Provides `notes v4.0`

### Dependencies
* Fix scope of `folio-spring-testing` from default (compile) to test ([MODNOTES-268](https://folio-org.atlassian.net/browse/MODNOTES-268))

### Tech Dept
* Review and cleanup permissions ([MODNOTES-269](https://folio-org.atlassian.net/browse/MODNOTES-269))

### Dependencies
* Bump `spring-boot` from `3.2.3` to `3.3.5`
* Bump `folio-spring-support` from `8.1.0` to `8.2.0`
* Bump `jsoup` from `1.17.2` to `1.18.1`
* Bump `lombok` from `1.18.30` to `1.18.34`

## v5.2.0 2024-03-18
### Dependencies
* Bump `spring-boot` from `3.1.1` to `3.2.3`
* Bump `folio-spring-support` from `7.2.0` to `8.1.0`
* Bump `jsoup` from `1.16.1` to `1.17.2`

### Tech Dept
* Migrate tests to `folio-spring-testing`

## v5.1.0 2023-10-11
### Tech Dept
* Migrate to new version folio-spring-support ([MODNOTES-261](https://issues.folio.org/browse/MODNOTES-261))
* Changed maximum records limit value ([MODNOTES-261](https://issues.folio.org/browse/MODNOTES-255))

### Dependencies
* Bump `folio-spring-base` from `6.0.2` to `7.2.0`
* Bump `spring-boot-starter-parent` from `3.0.5` to `3.1.1`
* Bump `mapstruct` from `1.5.3.Final` to `1.5.5.Final`
* Bump `jsoup` from `1.15.3` to `1.16.1`
* Bump `lombok` from `1.18.26` to `1.18.30`
* Bump `maven-openapi-generator` from `6.2.1` to `7.0.1`
* Add  `folio-spring-cql` `7.2.0`

## v5.0.1 2023-03-09
### Dependencies
* Bump `folio-spring-base` from `6.0.1` to `6.0.2`

## v5.0.0 2023-02-15
### Breaking changes
* Migration to Spring Boot v3.0.0 and Java 17 ([MODNOTES-252](https://issues.folio.org/browse/MODNOTES-252))

### Tech Dept
* Align logging configuration with common Folio solution ([MODNOTES-250](https://issues.folio.org/browse/MODNOTES-250))
* Improve logging according common Folio solution ([MODNOTES-209](https://issues.folio.org/browse/MODNOTES-209))

### Dependencies
* Bump `java` from `11` to `17`
* Bump `spring-boot-starter-parent` from `2.7.4` to `3.0.2`
* Bump `folio-spring-base` from `5.0.1` to `6.0.1`
* Bump `mapstruct` from `1.5.2.Final` to `1.5.3.Final`
* Bump `jsoup` from `1.15.1` to `1.15.3`
* Bump `testcontainers` from `1.17.5` to `1.17.6`
* Changed `wiremock` from `wiremock` `2.27.2` to `wiremock-standalone` `2.27.2`

## 4.0.0 2022-10-19
* MODNOTES-233 Do not include # of notes assigned to note types in response
* MODNOTES-247 Upgrade to folio-spring-base v5.0.0

## 3.1.2 2022-08-08
* Revert Nolana features (MODNOTES-233)

## 3.1.1 2022-08-05
* MODNOTES-234 Respond with note if user can't be fetched
* MODNOTES-236 Supports users interface 15.1 16.0

## 3.1.0 2022-06-28
* MODNOTES-211 Define perm note.types.collection.get
* MODNOTES-218 Migration Issue from Kiwi-Lotus - improve note-links migration script
* MODNOTES-219 Fix migration when userId is undefined
* MODNOTES-223 Jenkinsfile healthChkCmd: Prefer wget over curl
* MODNOTES-224 Improve note type count calculation
* MODNOTES-226 Update folio-spring-base to v4.1.0

## 3.0.0 2022-02-23
* MODNOTES-190 Fix permissions for note-types
* MODNOTES-194 Log4j vulnerability verification and correction
* UXPROD-3356 Migrate module to Spring

## 2.13.0 2021-10-04
* MODNOTES-172 Add script to update function update_search_content()

## 2.12.0 2021-06-09
* MODNOTES-174 Add `class` attribute to whitelist
* MODNOTES-176 Upgrade to RMB 33 and Vert.x 4.1.0.CR1

## 2.11.0 2021-03-01
* MODNOTES-163 Support search by title and content
* Use new api-lint FOLIO-2893
* MODNOTES-167 Upgrade to RMB 32.x and Vert.x 4.0
* MODNOTES-165 Extend note schema to add additional properties
* MODNOTES-171 Add personal data disclosure form

## 2.10.2 2020-11-03
* MODNOTES-158 Fix note content sanitizing
* Update copyright year FOLIO-1021
* Update to RMB v31.1.5 and Vert.x 3.9.4

## 2.10.1 2020-10-23
 * Fix logging issue
 * Update RMB to v31.1.2 and Vertx to 3.9.3

## 2.10.0 2020-10-06
 * MODNOTES-144 - Notes Accordion: Make Note type column heading sortable
 * MODNOTES-141 Extend Note title limit to 255 characters
 * MODNOTES-146 - Notes Accordion: Make Date column heading sortable
 * MODNOTES-147 Make Note title and details column sortable
 * MODNOTES-153 Update to RMB v31.x and JDK 11

## 2.9.0 2020-06-08
 * MODNOTES-150 - Update RMB to v30.0.2
 * MODNOTES-140 - Fix Maven ${} variable replacement in src/main/resources
 * MODNOTES-143 - Securing APIs by default

## 2.8.0 2019-12-02
 * MODNOTES-137 - Set fromModuleVersion attributes
 * MODNOTES-136 - Update RMB version to 29.0.1
 * MODNOTES-132 - Update jackson to 2.10.0 to fix security vulnerabilities
 * MODNOTES-135 - FOLIO-2358 manage container memory
 * FOLIO-2321   - Remove old MD metadata
 * MODNOTES-131 - Upgrade RMB to 27.1.1
 * MODNOTES-130 - Unable to add notes to Agreements/eholdings apps witho…
 * FOLIO-2256   - Enable kube-deploy pipeline
 * FOLIO-2234   - Add LaunchDescriptor settings

## 2.7.0 2019-09-10
 * MODNOTES-121 - Fix error message on POST /notes
 * MODNOTES-128 - Update RMB to 27.0.0 to use "snippetPath" schema attribute
 * MODNOTES-124 - Internal server error during creation of the note
 * MODNOTES-127 - Update folio-service-tools with newer version
 * MODNOTES-117 - Remove dangerous html tags from note content
 * MODNOTES-119 - Fix error message for quering notes
 * MODNOTES-100 - Fix error message when we try to delete a note type

## 2.6.1 2019-07-24
 * MODNOTES-115 - Ability to filter by notes types
 * MODNOTES-113 - Get funky error message after you exceed Note details character limit
 * MODNOTES-116 - Support the ability to sort Notes by links number
 * MODNOTES-111 - Searching note titles - Support wildcard searching
 * MODNOTES-109 - Set a default Note Type
 * MODNOTES-110 - Note Links: Sorting doesn't work as expected for status = assigned/unassigned
 * MODNOTES-104 - Refactoring: split NoteLinksImpl into fine grained REST / Service / Repository parts
 * MODNOTES-107 - Upgrade to RMB 25
 * MODNOTES-105 - Refactoring: split NotesResourceImpl into fine grained REST / Service / Repository parts

## 2.6.0 2019-07-23
 * MODKBEKBJ-290 - Ability to filter by notes types
 * MODNOTES-113 - Get funky error message after you exceed Note details character limit
 * MODKBEKBJ-289 - Support the ability to sort Notes by links number
 * MODNOTES-111 - Searching note titles - Support wildcard searching
 * MODNOTES-109 - Set a default Note Type
 * MODNOTES-110 - Note Links: Sorting doesn't work as expected for status = assigned/unassigned
 * MODNOTES-104 - Refactoring: split NoteLinksImpl into fine grained REST / Service / Repository parts
 * MODNOTES-107 - Upgrade to RMB 25
 * MODNOTES-105 - Refactoring: split NotesResourceImpl into fine grained REST / Service / Repository parts

## 2.5.0 2019-06-06
 * MODNOTES-102 - Add endpoint for searching notes by assignment status
 * MODNOTES-101 - Update to RMB 24 / remove notify dependency
 * MODNOTES-99 - Migrate the code to folio-service-tools library
 * MODNOTES-96 - Check note title and detail limit
 * MODNOTES-93 - Improvements: Modify metadata triggers not to use additional columns

## 2.4.0 2019-05-08
 * MODNOTES-97 - Modify Module Descriptor, Dependencies and group id
 * MODNOTES-98 - Fix failing API Tests - missing validate annotation

## 2.3.0 2019-05-07
 * MODNOTES-71 - Notes: Limit the number of note types that can be defined in the system
 * MODNOTES-88 - Note metadata fields are not completely stored on PUT
 * MODNOTES-69 - Notes: Support bulk method to add/remove notes from/to an entity
 * MODNOTES-66 - Notes: Support create new note
 * MODNOTES-67 - Notes: Support note update
 * MODNOTES-65 - Notes: Support to GET note by id
 * MODNOTES-61 - Notes: Implement POST new type endpoint
 * MODNOTES-63 - Notes: Implement DELETE type endpoint
 * MODNOTES-59 - Notes: Implement GET type collection endpoint
 * MODNOTES-62 - Implement PUT type endpoint
 * MODNOTES-60 - Implement GET type endpoint
 * MODNOTES-48 - Notes: update note's DB schema to support new fields
 * MODNOTES-58 - Create RAML definition for the endpoints and note type object schema

## 2.2.0 2018-11-30

 * MODNOTES-45 Fix Bad pageable
 * MODNOTES-46 Use notify 2.0

## 2.1.1 2018-09-06
 * MODNOTES-43 Update mod-notes to RAML 1.0

## 2.1.0 2018-06-06
 * MODNOTES-31 "readonly" fields like creatorUserName, etc should be ignorable
 * MODNOTES-34 Update the 'domain-models-runtime' dependency version
 * MODNOTES-37 GET /notes/_self requires unexpected permission
 * MODNOTES-15 Query validation
 * MODNOTES-39 Fix invalid UUIDs
 * general tightening of error responses, using RMB's helpers where possible
 * Code cleanup

## 2.0.1 2017-11-14
 * MODNOTES-24 Upgrade to RMB 15
 * Requires interface 'users' in 14.0 or 15.0
 * MODNOTES-29 /notes endpoint accepts arbitrary key-value pairs
 * MODNOTES-30 Add "populateJsonWithId" to the db-schema json file

## 2.0.0 2017-10-20
 * MODNOTES-19: parse tags and trigger notifications to users mentioned
 * MODNOTES-16: More granular permissions for domains
 * MODNOTES-18: include user full name
 * MODNOTES-23: PUT request wipes out creator details

Breaking changes:
 * Much stricter permissions, need to have notes.domain.XXX, matching the domain
of the notes you operate on (for example, notes.domain.users).
 * PUT request validates that the creatorUserName and creatorLastName are required.
(not so in POST, they get looked up).
 * New dependencies: mod-users and mod-notify

## 1.0.1
 * FOLIO-834

## 1.0.0
 * 'metaData' renamed to 'metadata', due to RMB 14.0.0. This is a BREAKING CHANGE!
   Changes the way records are returned, and what queries are accepted.
 * MODNOTES-13 Execute a git submodule init/update in mvn install
 * More test cases

## 0.2.0
 * MODNOTES-2: Metadata section
 * MODNOTES-3: Unit tests
 * MODNOTES-7: Implement the `_self` endpoint
 * MODNOTES-9: Permissions in the ModuleDescriptor
 * MODNOTES-10: totalRecords instead of total_records

## 0.1.1
* Docker image

## 0.1.0
* Initial implementation: basic CRUD operations in place

