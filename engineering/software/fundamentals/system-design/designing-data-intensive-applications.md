[← Back to system-design](./contents.md)

# Contents

- [Designing Data-Intensive Applications](#designing-data-intensive-applications)
  - [Reliability](#reliability)
  - [Scalability](#scalability)
    - [Latency and response time](#latency-and-response-time)
    - [Performance under load](#performance-under-load)
  - [Maintainability](#maintainability)
    - [Operability](#operability)
    - [Simplicity](#simplicity)
    - [Evolvability](#evolvability)

<br>
<br>
<br>



# Designing Data-Intensive Applications

<br/>
<br/>
<br/>

## Reliability

- **Reliability:** the system continues to work correctly when things go wrong.
- **Fault:** a component deviates from its specification.
- **Failure:** the system as a whole stops providing the required service.
- **Fault tolerance / resilience:** anticipate faults and keep the service working.
- Deliberately induce faults to exercise error handling and build confidence in recovery.
- Common fault sources: hardware, software, and human error.

<br/>
<br/>
<br/>

## Scalability

- **Scalability:** the ability to cope with increased load.
- Define load with parameters that fit the system, such as:
  - Requests per second
  - Read/write ratio
  - Simultaneously active users
  - Cache hit rate

<br/>
<br/>

### Latency and response time

- **Response time:** what the client experiences; includes service, network, and queueing time.
- **Latency:** time a request waits to be handled.
- Response times vary; measure and reason about their distribution, not just one value.

![Response-time chart](./resources/images/response-time-chart.png)

- The **mean** can hide how many requests are slow, so it is a poor measure of typical user experience on its own.
- The **mean** (sum of response times divided by the number of requests) can hide how many requests are slow, so it is a poor measure of typical user experience on its own.
- The **median (p50)** splits requests in half: 50% are faster and 50% are slower.
- A user making several requests has a greater than 50% chance of at least one request exceeding the median.
- **Percentiles** describe the slow tail. For example, p95 = 1.5 s means 95% of requests finish within 1.5 s and 5% take at least that long.
- High-percentile response times are **tail latencies** and strongly affect user experience.
- Optimizing extreme tails (such as p99.99, the slowest 1 in 10,000 requests) may cost more than it is worth; external events often dominate them.

<br/>
<br/>

### Performance under load

When a load parameter increases, ask:

- How does performance change if resources (CPU, memory, bandwidth) stay constant?
- How many additional resources are needed to keep performance constant?
- - SQL hides on-disk and in-memory structures, concurrent requests, and crash-related inconsistencies.

- There is no universal scalable architecture; the right design depends on the application and workload.
- **Scale up (vertical):** use a more powerful machine.
- **Scale out (horizontal):** distribute load across multiple machines; often called a **shared-nothing** architecture.
- A single machine is simpler, but may become too expensive or insufficient. Large systems often combine scaling up and out.
- **Elastic scaling** adds resources automatically as load changes; it suits unpredictable demand but can add operational surprises.
- **Manual scaling** is simpler to reason about, but requires people to assess capacity and add resources.
- Stateless services are relatively easy to distribute. Distributing stateful data systems adds substantial complexity.
- Keep a database on one node until scaling cost or availability requirements justify distribution.

<br/>
<br/>
<br/>

## Maintainability

- Most software cost comes after initial development: operations, bug fixes, failure investigation, platform changes, new use cases, technical debt, and features.
- Design for:

1. Operability
2. Simplicity
3. Evolvability

<br/>
<br/>

### Operability

- Make it easy for operations teams to keep the system healthy:
  - Monitor health and restore service quickly.
  - Keep software and platforms updated, including security patches.
  - Use reliable deployment and configuration-management practices.
  - Maintain security as configuration changes.
- Help operations with:
  - Visibility into runtime behavior and internals.
  - Automation and integration with standard tools.
  - Resilience to individual machine maintenance or outages.
  - Clear documentation and an understandable operating model.
  - Sensible defaults with room for administrators to override them.

<br/>
<br/>

### Simplicity

- Reduce accidental complexity so engineers can understand the system.
- Warning signs include a growing state space, tight coupling, tangled dependencies, inconsistent terminology, performance hacks, and excessive special cases.
- **Abstraction** hides implementation detail behind a reusable interface, reducing duplication and allowing improvements to benefit all users.
  - High-level languages hide machine code, registers, and system calls.
  - SQL hides storage structures, concurrency, and crash-recovery details.

<br/>
<br/>

### Evolvability

- Make future changes easier as requirements and use cases change; also called extensibility, modifiability, or plasticity.
- Agile practices support change; useful technical practices include test-driven development (TDD) and refactoring.
