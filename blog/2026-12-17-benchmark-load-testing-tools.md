---
title: Benchmarking Load Testing Tools 2026
tags: [nbomber, load-testing]
draft: true
---

When we started working on NBomber 6.8.0, we planned several optimizations to the engine and HTTP plugin, mainly to reduce buffering, garbage collection pressure, and overall memory consumption. We already run internal benchmarks to measure the performance of important components and verify that each optimization delivers measurable improvements. This time, we decided to take things a step further: **how does NBomber compare to other popular load testing tools?**

In this article, we'll compare several popular load testing frameworks, explain the benchmarking setup, and look at the results.

## Load Testing Tools in Our Comparison

There are many load testing tools available, but we wanted to compare frameworks from the same category: code-first load testing tools. These frameworks share a similar set of core features and, more importantly, allow you to write realistic scenarios of virtually any complexity. This flexibility is one of their biggest advantages.

Here are the frameworks we selected and some of their architectural differences that can affect load generation performance.

| Tool | Language | Execution model |
|---|---|---|
| Locust | Python | Greenlets |
| k6 | JavaScript / Go | Isolated JS runtimes, goroutines |
| Gatling | Scala / JVM | Async, non-blocking |
| JMeter | Java | Thread per VU |
| NBomber | F# / C# | Async Tasks |

- [Locust](https://locust.io/) is a Python-based load testing framework.
  - **Concurrency and parallelism**: Locust uses lightweight coroutine to simulate virtual users. Within a single worker process, **they run on one OS thread**. To utilize multiple CPU cores, Locust supports multiple worker processes or distributed execution. This model works well for I/O-bound workloads, but CPU-intensive operations can block other users running in the same process.

  - **HTTP performance**: By default, Locust uses the Python requests library through HttpUser. For higher throughput, it also provides [FastHttpUser](https://docs.locust.io/en/stable/increase-performance.html), a performance-oriented HTTP client designed to reduce CPU consumption and generate more requests per second.

  - **Extensibility**: Since scenarios are written in Python, you can use the Python ecosystem, including database drivers, Kafka clients, and custom SDKs.

- [k6](https://k6.io/): is a load testing framework written in Go, while test scenarios are written in JavaScript. This is an interesting architectural approach: JavaScript acts as the scripting layer, while much of the underlying functionality, including HTTP communication, is implemented in Go. k6 uses its own JavaScript engine, [Sobek](https://github.com/grafana/sobek).
  - **Concurrency and parallelism**: Each virtual user runs in its own isolated JavaScript runtime. The Go runtime schedules the underlying execution across available CPU cores, allowing a single k6 process to utilize the entire machine.
  - **JavaScript compatibility**: k6 is not Node.js or a browser. It supports its own JavaScript APIs, but standard npm packages that depend on Node.js built-in modules or browser APIs are generally incompatible. For example, you cannot simply use Node.js-based HTTP clients such as Axios or node-fetch. Also you can't use popular database drivers (like pg or mongodb) - they won't run either.
  - **JavaScript execution performance**. Sobek is an interpreter written in Go without JIT compilation (unlike the V8 engine in Node.js). As a result, CPU-intensive JavaScript operations can become a bottleneck in some scenarios. For example, transforming large data sets in loops or complex cryptography on thousands of VUs) will put a lot of load on the CPU. That's why in k6 you should always prefer built-in APIs like the WebCrypto `crypto` object or k6/encoding, which are implemented natively in Go.
  - **Extensibility**: Custom functionality is typically implemented in Go and exposed to JavaScript through k6 extensions. If you need a protocol or a client that isn't there (Kafka, SQL, Redis, etc.), you write an extension in Go.
  - **Memory usage and isolation between VUs**. Each VU has an isolated JavaScript runtime, which introduces per-VU memory overhead. For large read-only datasets, k6 provides [SharedArray](https://grafana.com/docs/k6/latest/javascript-api/k6-data/sharedarray/) to avoid keeping a separate copy of the entire dataset in every VU.

- [Gatling](https://gatling.io/) is a load testing framework written in Scala, but since it runs on the JVM, you can also use it from Java/Kotlin. Gatling also lets you write scenarios in JS/TS, and conceptually it's similar to k6 (JS as a glue layer over a native engine), but we didn't consider this option since it's not the mainstream usage of Gatling.
  - **Concurrency and parallelism**: Gatling uses Netty's asynchronous, non-blocking architecture. Virtual users are lightweight messages rather than dedicated OS threads. A relatively small number of event-loop threads can therefore manage a large number of concurrent users.
  - **Extensibility**: Since Gatling runs on the JVM, you can leverage the Java ecosystem and integrate JVM libraries into your test scenarios.

- [JMeter](https://jmeter.apache.org/) is the oldest tool in our comparison and represents a more traditional approach to load testing. Although it isn't primarily a code-first framework, it supports scripting through languages such as Groovy, so we included it as a familiar industry benchmark.
  - **Concurrency and parallelism**: JMeter uses a thread-per-virtual-user model. Each virtual user is backed by a dedicated Java thread, which introduces additional memory and scheduling overhead as concurrency increases. This can make running large numbers of virtual users on a single machine more resource-intensive.
  - **Extensibility**: JMeter can be extended through plugins and Java code. It includes built-in samplers for common protocols (HTTP, JDBC, JMS, LDAP, TCP, and others), while the community [JMeter Plugins](https://jmeter-plugins.org/) project provides many additional components. For custom logic, you can add JAR files to JMeter's `lib` folder and use them from Groovy scripts in JSR223 samplers, or implement your own samplers in Java.

- [NBomber](https://nbomber.com/) is a load testing framework built with F# on .NET, with support for both C# and F#.
  - **Concurrency and parallelism**: it relies on the standard .NET async model. Virtual users are not threads: each one is an async `Task<T>` running your scenario, and all of them are scheduled on the .NET thread pool, which spreads work across all CPU cores. While a user awaits a network call, no thread is blocked, so a single process can run a large number of concurrent users without the thread-per-user overhead of JMeter or the single-core limitation that Locust has.
  - **Extensibility**: Since scenarios run on .NET, you can use the NuGet ecosystem, including database drivers, Kafka clients, and custom SDKs.

## HTTP Load Test Scenario
HTTP/1, payload size, .NET 10, k6 v2.0, base64
