# How SteVe Supports OCPP 1.2, 1.5, and 1.6

Supporting several generations of a protocol in one server is rarely as simple as accepting a version number. Each generation has its own message types, capabilities, namespaces, serialization details, and transport behavior. Implementing every version as a separate application would avoid some branching, but it would also duplicate most of the business logic and make the versions drift apart over time.

SteVe takes a different approach. It keeps OCPP 1.2, 1.5, and 1.6 separate at the protocol boundary, then brings them together behind _version adapters_. The result is one CSMS that can communicate with multiple generations of charging stations over both SOAP and JSON-over-WebSocket without maintaining three independent backends.

This is one of the earlier design decisions I am still particularly fond of, and it has served the project well for years. Whenever I described it in private conversations, the reaction was often more enthusiastic than I expected. Yet I had never written about it publicly. This article walks through that architecture and the design choices behind it.

Some of the ideas described here may no longer seem particularly novel. That is fair: _this architecture dates back to 2018_. Consider this article partly a time capsule from that period, capturing how we approached the problem then and why the solution has held up over the years.

## Three OCPP versions and two transports

OCPP version and transport are separate concepts in SteVe. The application models three versions:

- OCPP 1.2
- OCPP 1.5
- OCPP 1.6

Each can run over SOAP or JSON-over-WebSocket, giving SteVe six protocol combinations (even though not all of them are official OCPP flavors):

```
OCPP 1.2 SOAP      OCPP 1.2 JSON
OCPP 1.5 SOAP      OCPP 1.5 JSON
OCPP 1.6 SOAP      OCPP 1.6 JSON
```

Administrators can enable every version and transport independently:

```yaml
steve:
  ocpp:
    enabled-protocols:
      v12: { soap: true, json: true }
      v15: { soap: true, json: true }
      v16: { soap: true, json: true }
```

These settings control both network exposure and the corresponding UI elements.

## The beginnings and the idea

SteVe began with an OCPP 1.2 SOAP implementation. OCPP 1.5 SOAP followed. The two versions had parallel implementations with duplicated business logic, but at that point the duplication was still manageable. When we set out to implement OCPP 1.6, however, we knew we did not want to add a third copy. So, around 2018, we went back to the drawing board. I remember the question: what are the commonalities between these versions? What do they share?

After studying the specifications for a while, I vividly remember the realization that followed: OCPP 1.6 is a superset of OCPP 1.5. OCPP 1.5, in turn, is a superset of OCPP 1.2. They were like _matryoshka dolls_: 1.6 contains 1.5, which contains 1.2.

<img width="800" height="520" alt="ocpp-version-hierarchy" src="https://github.com/user-attachments/assets/42550324-9e96-4ce1-8f75-e877d1589dc0" />

The Open Charge Alliance (OCA) had evolved these versions largely additively: new functionality was introduced, while existing operations were retained. For the operations shared between versions, the syntactic differences were straightforward enough to make lossless translation possible.

This gave us the central idea: the business logic should be based on the most feature-rich version: OCPP 1.6. The shared service layer would accept only OCPP 1.6 requests and produce OCPP 1.6 responses. Converters would _"upgrade"_ an OCPP 1.2 request to 1.5 and an OCPP 1.5 request to 1.6. In the other direction, they would _"downgrade"_ an OCPP 1.6 response to 1.5 and an OCPP 1.5 response to 1.2.

<img width="800" height="560" alt="ocpp-version-conversion-flow" src="https://github.com/user-attachments/assets/0297e835-a94e-48d3-bcc6-c32956ed40f1" />


There is another layer of nuance: SOAP was the standardized transport for OCPP 1.2 and 1.5, while OCPP 1.6 introduced JSON over WebSocket. This led to another useful realization. Within a given OCPP version, the business object payloads share the same semantic model across transports; it is the wire envelope that differs between SOAP and JSON. By handling transport-specific concerns at the edge of the application, the core can remain transport-agnostic and operate solely on business objects. For example, the OCPP 1.2, 1.5, and 1.6 variants of "StartTransactionRequest" are different Java types, even though they represent the same operation.

The result is the [de.rwth.idsg.steve.ocpp.converter](https://github.com/steve-community/steve/tree/master/src/main/java/de/rwth/idsg/steve/ocpp/converter) package, whose version-specific _converter_ classes use pure functions to map these business objects.

## SOAP implementation

For SOAP, SteVe publishes a dedicated endpoint for each version:

```
/CentralSystemServiceOCPP12     (using CentralSystemService12_SoapServer.java)
/CentralSystemServiceOCPP15     (using CentralSystemService15_SoapServer.java)
/CentralSystemServiceOCPP16     (using CentralSystemService16_SoapServer.java)
```

We also provide a common router endpoint at `/CentralSystemService` for stations configured with a generic central-system address. The router examines the message and forwards the request to the matching version-specific service.

These Java classes also apply the necessary request and response conversions. Here is an example from [CentralSystemService12_SoapServer](https://github.com/steve-community/steve/blob/master/src/main/java/de/rwth/idsg/steve/ocpp/soap/CentralSystemService12_SoapServer.java):

```java
public StartTransactionResponse startTransaction(StartTransactionRequest parameters, 
                                                 String chargeBoxIdentity) {
    return Convert.start(parameters, Server12to15Impl.SINGLETON::convertRequest)
                  .andThen(Server15to16Impl.SINGLETON::convertRequest)
                  .andThen(req -> service.startTransaction(req, chargeBoxIdentity))
                  .andThen(Server15to16Impl.SINGLETON::convertResponse)
                  .andThen(Server12to15Impl.SINGLETON::convertResponse)
                  .apply(parameters);
}
```

In essence, the entire message flow is modeled as a composable pipeline that includes the required conversion steps.

```
OCPP 1.2 request
        |
        v
   1.2 -> 1.5 request conversion
        |
        v
   1.5 -> 1.6 request conversion
        |
        v
CentralSystemService16_Service (core business logic)
        |
        v
   1.6 -> 1.5 response conversion
        |
        v
   1.5 -> 1.2 response conversion
        |
        v
OCPP 1.2 response
```

This arrangement keeps database access, registration handling, authorization, transaction processing, status updates, event publication, and heartbeat behavior in one shared service layer. The converters focus only on semantic differences between protocol generations.

The adapter chain also makes version evolution incremental. The 1.2 adapter only needs to understand the difference between 1.2 and 1.5; it does not need a separate set of mappings directly to 1.6.

Perhaps most importantly, this gives us one uniform database model with no version-specific flags or columns.

## WebSocket implementation

There is a single WebSocket endpoint at `/websocket/CentralSystemService`. SteVe selects one of the following implementations based on the OCPP version requested in the connection's `Sec-WebSocket-Protocol` header:

```
Ocpp12WebSocketEndpoint.java
Ocpp15WebSocketEndpoint.java
Ocpp16WebSocketEndpoint.java
```

These classes contain the WebSocket-specific details, but for business object handling they are thin wrappers around their SOAP counterparts. For example, [Ocpp12WebSocketEndpoint](https://github.com/steve-community/steve/blob/master/src/main/java/de/rwth/idsg/steve/ocpp/ws/ocpp12/Ocpp12WebSocketEndpoint.java) delegates message processing to [CentralSystemService12_SoapServer](https://github.com/steve-community/steve/blob/master/src/main/java/de/rwth/idsg/steve/ocpp/soap/CentralSystemService12_SoapServer.java). This keeps even the conversion steps in one central place.

## Why this architecture works

SteVe's design draws a useful boundary between protocol mechanics and application behavior.

At the edges, it is strict and version-aware:

- Separate schema-generated message classes
- Separate WebSocket endpoint and action maps
- Separate SOAP services and namespaces
- Explicit version-specific serialization
- Explicit feature availability

Behind those edges, it shares as much as possible:

- One central OCPP 1.6-oriented service implementation
- One persistence model
- Shared repositories and validation

This avoids two common failure modes in multi-version protocol servers. It does not collapse meaningful differences into a lowest-common-denominator data structure, and it does not clone the entire backend for every version.

## The broader lesson and the OCPP 2 future

Protocol compatibility is easiest to maintain when versions are treated as adapters around stable application behavior. The wire format should remain strongly typed and honest about differences, while conversions happen at a deliberate boundary before business logic begins.

That is how SteVe can welcome a 1.2 station, a 1.5 station, and a 1.6 station at the same time. Each speaks its own protocol at the network edge, but all three ultimately participate in the same charging-management system.

I also recognize that OCPP 1.2 and 1.5 are no longer particularly relevant to new deployments. The OCA has even stopped listing them, and the landscape is moving toward OCPP 2.x. Does that mean SteVe should stop supporting the older versions? I do not think so. Many older stations are likely still operating with these protocols in closed environments, and people depend on SteVe to keep those stations usable. Our architecture makes that compatibility straightforward and inexpensive to maintain. So, we intend to keep it.

Looking forward, OCPP 2.x and its models differ substantially from OCPP 1.x. It will not be simply another layer in the matryoshka doll. Supporting it will probably require re-architecting many parts of SteVe rather than adding another pair of converters.

---

_**This article was originally written and published at https://powerfill.io/blog/steve-ocpp-1x-architecture**_