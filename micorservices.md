12 factor Application:

* Code base - all application code and server provising should be in version control.Each mircoservice should have it's own code repository with in svn.

* Dependencies:-
* explicitly declare dependencies using build tools like maven or gradle.

* configuration:-

* Store your application configuration (especially your environment-specific configuration) independently from your code. Your application configuration should never be in the same repository as your source code.

Backing Services:
* Your microservice will often communicate over a network to a data- base or messaging system. When it does, you should ensure that at any time, you can swap out your implementation of the database from an in-house managed service to a third-party service.

Build,release,run :

* Once code is built, the developer should never make changes to the code at runtime.any changes need to go back to the build process and be redeployed. A built service is immutable and cannot be changed.

Processes— Your microservices should always be stateless. They can be killed and replaced at any timeout without the fear that a loss-of-a-service instance will result in data loss.

Port binding:- A microservice is completely self-contained with the runtime engine for the service packaged in the service executable. You should run the service without the need for a separated web or application server. The service should start by itself on the command line and be accessed immediately through an exposed HTTP port.

Concurrency—When you need to scale, don’t rely on a threading model within a single service. Instead, launch more microservice instances and scale out horizontally.

Disposability— Microservices are disposable and can be started and stopped on demand. Startup time should be minimized and processes should shut down grace- fully when they receive a kill signal from the operating system.

Dev/Pro parity : - Minimize the gaps that exist between all of the environments in which the service runs (including the developer’s desktop). A developer should use the same infrastructure locally for the service development in which the actual ser- vice will run

logs - Logs are a stream of events. As logs are written out, they should be streamable to tools that will collate the logs and write them to a cental location.

Admin processes—Developers will often have to do administrative tasks against their services (data migration or conversion). These tasks should never be ad hoc and instead should be done via scripts that are managed and maintained through the source code repository. These scripts should be repeatable and non-changing (the script code isn’t modified for each environment) across each environment they’re run against.