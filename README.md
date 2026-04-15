# SDE Upskill




# 🚀 Backend Latency Deep Dive Sprint (14 Days)

## 🎯 Goal

Become capable of:

* Explaining API latency from first principles
* Debugging slow APIs
* Understanding request lifecycle deeply
* Thinking like a backend engineer (SDE-2 level)

---

## ⚠️ Rules (Non-Negotiable)

* No passive learning
* Every day must produce output
* Always ask: **WHY**
* Focus on bottlenecks: CPU / IO / Network / Memory

---

# 📚 Core Sources (Use Throughout)

### 📖 Book

* High Performance Browser Networking (Ilya Grigorik)

  * Primer on Latency and Bandwidth
  * Building Blocks of TCP
  * Transport Layer Security (TLS)
  * DNS Resolution

### 🌐 Documentation

* MDN Web Docs

  * HTTP overview
  * Request/Response
  * Headers
  * Status codes

### ☕ Backend Docs

* Spring Boot Official Docs

  * Request handling
  * Thread model

---

# 📅 Day-wise Plan

---

## 🗓 Day 1–2: Request Lifecycle (Foundation)

### 📚 Study

From High Performance Browser Networking:

* Primer on Latency and Bandwidth
* TCP basics
* TLS basics

From MDN:

* HTTP overview
* HTTP methods
* Status codes (basic)

---

### 🛠 Build

```java
GET /hello
return "hello world";
```

---

### ✅ Task

Write all steps from:
Typing URL → Response rendered

---

## 🗓 Day 3: Chrome DevTools (Visibility)

### 📚 Study

* Chrome DevTools Network tab
* Waterfall timing
* TTFB (Time to First Byte)

---

### 🛠 Practice

* Open any website
* Inspect request in Network tab

---

### ✅ Task

* Identify TTFB
* Identify where time is spent

---

## 🗓 Day 4–5: Backend Execution Model

### 📚 Study

From Spring Boot Docs:

* How request is handled
* Thread per request model

Also understand:

* Thread pool
* Blocking vs non-blocking (conceptual)

---

### 🛠 Build

```java
Thread.sleep(2000);
return "slow response";
```

---

### ✅ Task

* Hit API
* Observe delay in DevTools
* Identify delay location

---

## 🗓 Day 6–7: Database Latency

### 📚 Study

* Indexing basics
* Why queries become slow

---

### 🛠 Build

* Add DB (H2/MySQL)
* Create endpoint: /user/{id}

---

### 🧪 Inject Delay

* Slow query OR artificial delay

---

### ✅ Task

* Identify DB bottleneck signals
* Explain how DB causes latency

---

## 🗓 Day 8: External API Latency

### 📚 Study

* API to API communication
* Network dependency impact

---

### 🛠 Build

* Call external API inside your API
  [https://jsonplaceholder.typicode.com/users](https://jsonplaceholder.typicode.com/users)

---

### 🧪 Inject Delay

* Add artificial delay / timeout

---

### ✅ Task

* Identify external dependency latency
* Explain how it affects response time

---

## 🗓 Day 9–10: Bottleneck Thinking

### 🧪 Practice Scenarios

1. Slow during peak traffic
2. Fast locally, slow in production
3. Intermittent slowness

---

### ✅ Task

For each scenario:

* Possible causes
* Most likely cause
* Debug plan

---

## 🗓 Day 11: Networking Deep Dive

### 📚 Study

From High Performance Browser Networking:

* DNS resolution
* TCP handshake (3-way handshake)

---

### ✅ Task

* Why first request is slow?
* Why keep-alive improves performance?

---

## 🗓 Day 12: Caching Basics

### 📚 Study

* Browser caching
* Server caching
* Cache headers (from MDN)

---

### 🛠 Practice

* Inspect cache headers in DevTools

---

### ✅ Task

* Explain how caching reduces latency

---

## 🗓 Day 13: Rate Limiting / Throttling

### 📚 Study

* Why APIs throttle
* Basic rate limiting concepts

---

### ✅ Task

Scenario: API returns 429 error

* Why?
* What to check?
* Debug approach

---

## 🗓 Day 14: Final Integration

### 🧪 Challenge

API latency = 2 seconds

---

### ✅ Answer:

* Breakdown
* Possible causes
* Most likely cause
* Debug steps

---

# 🧠 Mental Model (Always Apply)

Client → Network → Server → Business Logic → Database → Response

Always ask:

1. Where is the bottleneck?
2. Why?
3. How to verify?
4. Fix?
5. Trade-offs?

---

# 🚀 Execution

Start with Day 1.

No skipping.
No shortcuts.
Only thinking.

---

# 🔥 Deliverable Format (Daily)

You must respond daily with:

```
1. What I studied:
2. What I built:
3. What I observed:
4. My reasoning:
```

---

This is not a plan.
This is execution.
