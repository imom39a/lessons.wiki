## Rest Endpoints ##
   - endpoints should all be prefixed with `api/<version>/<module_name>`. (i.e. `api/v1/cost_tracking`)
   - do not use verbs in rest endpoint (i.e. `api/v1/cost_tracking/getPeople` should be `api/v1/cost_tracking/people` GET request)
   - We want to use plural nouns as a preference (i.e. `api/cost_tracking/person` should be `api/v1/cost_tracking/people`)
   - Use the HTTP Verbs correctly
      - `GET`
         - Retrieve a representation of the addressed member of the collection
         - This should never change state.
      - `POST`
         - Create a new entry in the system where the ID is assigned automatically. The ID created is usually included as part of the data returned by this operation.
      - `PUT`
         - Update the addressed member or create it with the specified ID if it does not exist.
      - `DELETE`
         -  Delete the addressed member.
   - [See here also](https://github.build.ge.com/PGS-AGILE-COE/smart-outage/wiki/REST-Guidelines)

## Configuration ##
Application Configuration should be handled via environment variables instead of property files

## Testing ##
Standardize using Mockito and Hamcrest for unit tests

Each MicroService project will have the following standard set of packages:
  - `com.ge.smartoutage.<module>.configs`
    - Naming convention is `*Config.java`
    - Configuration classes for SpringBoot
  - `com.ge.smartoutage.<module>.controllers`
    - Naming convention is `*Controller.java`
    - Classes defining the REST API
    - Controllers can only call into a single manager workflow per method.
  - `com.ge.smartoutage.<module>.managers`
    - Naming convention is `I*Manager.java`
    - Interfaces defining the the Manager workflow methods
    - Managers handle orchestration of workflows (i.e. gathers data needed and calls into engines to do the work on said data)
    - Managers can talk to engines and Resource accessors.
  - `com.ge.smartoutage.<module>.managers.impl`
    - Naming convention is `*Manager.java`
    - Classes implementing the manger workflows
  - `com.ge.smartoutage.<module>.engines`
    - Naming convention is `I*Engine.java`
    - Interfaces defining engine methods
    - Engines contain the business logic for one step of a workflow
    - Engines can only talk to Utilities
  - `com.ge.smartoutage.<module>.engines.impl`
    - Naming convention is `*Engine.java`
    - Classes implementing the Engine interfaces
  - `com.ge.smartoutage.<module>.ras`
    - Naming convention is `I*ResourceAccessor.java`
    - The Resource Accessors are the Data Access layer
    - This could be communicating with a Database, another REST service or really anything that lives outside this MicroService
    - When it is a Database, we will be using Spring Data, so this interfaces will be extending one of their Repository interfaces
  - `com.ge.smartoutage.<module>.ras.impl`
    - Naming convention is `*ResourceAccessor.java`
    - If the need arises to write custom SQL to query the database, those implementations would live here
    - The actual implementations that reach out to other outside services will be implemented here
  - `com.ge.smartoutage.<module>.utilities`
    - Naming convention is `I*Utility.java`
    - Interfaces defining utility methods
    - Utility functions are for things that are used across the application, there should be a limited number of these and decided on a case by case basis
  - `com.ge.smartoutage.<module>.utilities.impl`
    - Naming convention is `*Utility.java`
    - This is the classes implementing Utility interfaces.