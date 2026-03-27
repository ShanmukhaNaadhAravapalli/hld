### Reliability
For software, typical expectations include:
- The application performs the function that the user expected.
- It can tolerate the user making mistakes or using the software in unexpected
ways
- Its performance is good enough for the required use case, under the expected
load and data volume.
- The system prevents any unauthorized access and abuse.

If all those things together mean “working correctly,” then we can understand reliability as meaning, roughly, “continuing to work correctly, even when things go wrong. The things that can go wrong are called faults, and systems that anticipate faults and
can cope with them are called fault-tolerant or resilient.A fault is usually defined as one component of the system deviating from its spec, whereas a failure is when the system as a whole stops providing the required service to the user.
How do we make our systems reliable
- Design systems in a way that minimizes opportunities for error. For example, well-designed abstractions, APIs, and admin interfaces make it easy to do “the right thing” and discourage “the wrong thing.” However, if the interfaces are too restrictive people will work around them, negating their benefit, so this is a tricky balance to get right.
- Continuous Monitoring & Observability
- Rigorous Testing & Quality Control : Perform various types of testing, including unit, integration, system, and stress tests, to identify and fix bugs and vulnerabilities before they reach production. use environment testing
- Replication: Automate the process of redirecting operations to backup components or systems when a primary one fail.
- Allow quick and easy recovery from human errors, to minimize the impact in the case of a failure. For example, make it fast to roll back configuration changes, roll out new code gradually (so that any unexpected bugs affect only a small subset of users), and provide tools to recompute data (in case it turns out that the old computation was incorrect).
### Scalability 
Scalability is the term we use to describe a system’s ability to cope with increased load. Two types Vertical Scaling and Horizantal Scaling.
How can a System Grow?
- More Users
- More features
- More data
- More complexity
Approaches:
- Vertical Scaling
- Vertical Scaling
- Load Balancing
- Caching
- Content Delivery Networks (CDNs)
- Sharding/Partitioning
- Asynchronous communication(queues)
- Auto-Scaling
- Mircroservices Architecture
- Multi-region Deployment
### Availability
Availability refers to the proportion of time a system is operational and accessible when required
Approaches
- redundency
- Load Balancing
- Failover mechanisms automatically switch to a redundant system when a failure is detected.
- Data replication involves copying data from one location to another to ensure that data is available even if one location fails.
- Monitoring and Alerts
Best practices
- Implement health checks
- practice chaos enigneering
- implement circuit breakers

references-
https://www.designgurus.io/answers/detail/how-to-plan-high-availability

### Maintainability
Operability:Make it easy for operations teams to keep the system running smoothly.
Simplicity: Make it easy for new engineers to understand the system, by removing as much complexity as possible from the system. (Note this is not the same as simplicity of the user interface.)
Evolvability: Make it easy for engineers to make changes to the system in the future, adapting it for unanticipated use cases as requirements change. Also known as extensibil‐ity, modifiability, or plasticity.
- Monitoring
- Establishing good practices and tools for deployment, configuration manage‐
ment, and more

### Reliability
Core pillars of reliability
* Redundancy: No single points of failure (multiple instances, replicas, AZs/regions).
* Idempotency & safe retries: Operations can be retried without bad side effects, so clients and internal components can “retry until success”
* Durable storage: Data written to replicated, logged storage (e.g., WAL + replication) so crashes don’t lose committed data.
* Graceful degradation: Under partial failure or overload, system sheds load or returns partial functionality instead of complete outage

`To make a system reliable, I remove single points of failure via replication, store data durably, and design operations to be idempotent so retries are safe. I use timeouts, backoff, and circuit breakers around all remote calls, plus patterns like transactional outbox for cross‑service consistency. Finally, I invest in metrics, logs, and automated recovery so failures are quickly detected and the system heals itself where possible.”`

### Performance
### Resilience
### Fault Tolerant
