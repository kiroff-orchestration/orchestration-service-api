# Orchestration Service API

This project holds the API of the Orchestration Service

The API is separated from the service to enable API first approach.
- the API is defined, approved, released and then implemented by the service
- the API follows SEMVER
- the API has its own lifecycle and versioning distinct from the service fixes and improvements
- the API changes are considered a very big deal and happen rarely
- the API is used in different contexts and protocols

# Few crucial rules

- The only user of the Java artifact is the defining service. Everything else must use the runtime agnostic OpenApi documents
- The API follows SEMVER with backward compatibility. 
  - breaking changes must happen rarely, and it must be ensured that proper communication to the clients and other teams was executed
- the API versioning is done in the path of the endpoints, so that old and new endpoints co-exist for a period of time

# How to build

1. Check out the source code of the API
2. Build with Maven or just import in IntelliJ (it will build it for you)
   ``` mvn clean install ```