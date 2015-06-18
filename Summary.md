Given that JCORE is explicitly SOA (Service Oriented Architecture), [Services](https://github.com/CHGLongStone/just-core-stub/wiki#project-nameservices) are meant to be discrete discrete tool sets based on the ESB (Enterprise Service Bus). 

Services are called by name-space via the transport layer in their native transport envelope, the service manager then calls the service in the format `[serviceName][methodName]` with the arguments being supplied as the transport envelope dictates. Services must conform to one of the name spaces specified in [supported composer autoload formats](https://getcomposer.org/doc/04-schema.md#autoload).

Services can be called singly, chained or on demand within the application architecture.

Services can be configured with their own auto loaded values if they follow the format shown [here](https://github.com/CHGLongStone/just-core-stub/wiki#application-configuration)


