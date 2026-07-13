# API types: a detailed reference

A comparison of REST, SOAP, GraphQL, gRPC, and WebSocket — what they are, how they work, and when to reach for each one.

---

## 1. REST (Representational State Transfer)

**Analogy:** Ordering off a restaurant menu. You ask for a specific dish (resource) by name, and you get it back in a standard format, no matter which kitchen made it.

- **Data format:** JSON (sometimes XML)
- **Protocol:** HTTP, using verbs — GET, POST, PUT, PATCH, DELETE
- **Connection style:** Stateless. Each request is independent; the server holds no memory of previous calls.
- **Best for:** Public web and mobile APIs, CRUD-style applications, anything that benefits from caching and wide tooling support.

**Example request:**
```
GET /students/1024

Response:
{ "id": 1024, "name": "Priya", "grade": 8 }
```

**Strengths**
- Simple mental model — resources and URLs
- Cacheable by default (HTTP caching just works)
- Huge ecosystem, every language and tool supports it
- Easy to debug with a browser or curl

**Weaknesses**
- Over-fetching or under-fetching data (you get the whole resource even if you need one field)
- Multiple round-trips for related data (e.g. student, then their grades, then their teacher)
- No enforced contract — documentation can drift from reality

**Real-world examples:** Twitter/X API, Stripe API, GitHub API

---

## 2. SOAP (Simple Object Access Protocol)

**Analogy:** Sending a registered postal letter with a legal contract attached. Every field is specified, every step is verified, and there's a paper trail.

- **Data format:** XML only
- **Protocol:** Can run over HTTP, SMTP, or other transports
- **Connection style:** Stateless, but with a strict, machine-readable contract (WSDL — Web Services Description Language) defining exactly what's allowed
- **Best for:** Enterprise systems, banking, government/financial integrations, anything needing formal contracts, guaranteed delivery, or built-in transaction rollback

**Example request:**
```xml
<soap:Envelope>
  <soap:Body>
    <GetStudent>
      <StudentId>1024</StudentId>
    </GetStudent>
  </soap:Body>
</soap:Envelope>
```

**Strengths**
- Strict contract (WSDL) means client and server can't drift out of sync
- Built-in standards for security (WS-Security), transactions, and reliable messaging
- Language- and transport-agnostic by design
- Strong audit trail — favored where compliance matters

**Weaknesses**
- Verbose — XML envelopes add significant overhead
- Steeper learning curve, more tooling complexity
- Slower to develop against than REST or GraphQL
- Feels dated for modern web/mobile use cases

**Real-world examples:** Payment gateways, legacy banking systems, many government interoperability layers (relevant if TN School Education systems interface with older enterprise/banking-grade platforms)

---

## 3. GraphQL

**Analogy:** A custom order form where you tick exactly which ingredients you want on your dish — nothing more, nothing less.

- **Data format:** JSON
- **Protocol:** Typically a single HTTP endpoint (POST), with queries describing exactly what data is wanted
- **Connection style:** Client-driven — one request can pull data that would take REST several round-trips
- **Best for:** Apps with varied clients (web, mobile, partner integrations) that each need different slices of the same data; dashboards with deeply nested data

**Example request:**
```graphql
query {
  student(id: 1024) {
    name
    grade
    teacher { name }
  }
}
```
```json
{ "data": { "student": { "name": "Priya", "grade": 8, "teacher": { "name": "Mr. Kumar" } } } }
```

**Strengths**
- No over-fetching or under-fetching — client gets exactly the fields it asks for
- One request can replace several REST calls for nested/related data
- Strong typing via schema, self-documenting
- Great for rapidly evolving frontends

**Weaknesses**
- Harder to cache than REST (single endpoint, varied queries)
- More complex server-side setup (resolvers, schema design)
- Can allow expensive/abusive queries if not rate-limited carefully
- Overkill for simple, stable APIs

**Real-world examples:** GitHub API v4, Shopify Storefront API, Facebook's internal APIs (where GraphQL originated)

---

## 4. gRPC (Google Remote Procedure Call)

**Analogy:** A pit crew's radio headset during a race — extremely fast, compact, and efficient, but both sides need the same equipment (schema) to understand each other.

- **Data format:** Protocol Buffers (Protobuf) — compact binary, not human-readable
- **Protocol:** HTTP/2
- **Connection style:** Supports unary calls, plus streaming (client, server, or bidirectional)
- **Best for:** Internal microservice-to-microservice communication where speed and low bandwidth matter; polyglot backend systems

**Example (schema-first, `.proto` file):**
```protobuf
service StudentService {
  rpc GetStudent (StudentRequest) returns (StudentReply);
}
message StudentRequest { int32 id = 1; }
message StudentReply { string name = 1; int32 grade = 2; }
```

**Strengths**
- Very fast — binary payloads are much smaller than JSON/XML
- Strong contract via `.proto` files, auto-generates client/server code in many languages
- Native support for streaming (e.g. live sensor data, chat)
- Efficient over HTTP/2 (multiplexing, header compression)

**Weaknesses**
- Not natively browser-friendly (needs gRPC-Web + proxy for frontend use)
- Binary format isn't human-readable — harder to debug without tooling
- Smaller ecosystem/tooling compared to REST
- Steeper setup cost for simple use cases

**Real-world examples:** Internal service meshes at Google, Netflix, and many microservice architectures; Kubernetes API internals use similar patterns

---

## 5. WebSocket

**Analogy:** An open phone call instead of exchanging letters. Once connected, both sides can talk anytime, back and forth, without hanging up and redialing.

- **Data format:** JSON, plain text, or binary
- **Protocol:** Starts as an HTTP handshake, then upgrades to a persistent, full-duplex TCP connection
- **Connection style:** Stateful, long-lived — server can push data without the client asking again
- **Best for:** Real-time communication — chat apps, live notifications, multiplayer games, live dashboards, collaborative editing

**Example:**
```
Client connects: ws://server/updates
Server pushes anytime:
{ "event": "grade_updated", "studentId": 1024, "grade": 9 }
```

**Strengths**
- True real-time, bidirectional — no polling needed
- Lower latency for frequent updates compared to repeated REST calls
- Efficient for high-frequency, small messages

**Weaknesses**
- Stateful connections are harder to scale horizontally (need sticky sessions or a pub/sub backbone)
- No built-in request/response semantics — you design your own message protocol
- Not cacheable, not RESTful — different mental model for the team to learn
- Firewalls/proxies occasionally interfere with long-lived connections

**Real-world examples:** Slack, WhatsApp Web, live sports score updates, multiplayer games, live TN EMIS dashboards showing enrollment updates in real time

---

## Quick decision guide

| If you need... | Reach for |
|---|---|
| A simple, cacheable public API | REST |
| Formal contracts, compliance, legacy enterprise/banking integration | SOAP |
| Different clients needing different data shapes from one API | GraphQL |
| Fast internal service-to-service calls | gRPC |
| Live, two-way updates without polling | WebSocket |

## A note for government/EMIS-style systems

Most citizen-facing platforms (like a Citizen Digital Education Platform) are best served by **REST** as the default — it's the easiest for other departments, vendors, and mobile apps to integrate with, and it's what most government interoperability guidelines assume. **GraphQL** becomes worth the added complexity only if multiple very different consumers (public portal, admin dashboard, partner NGOs) need different slices of the same underlying data. **SOAP** typically only enters the picture if you're integrating with an older banking, treasury, or PSU-grade backend that mandates it. **WebSocket** is worth adding on top of REST specifically for live dashboards (e.g. real-time enrollment counters) rather than as the primary API layer.
