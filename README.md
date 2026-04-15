# SDE_Switch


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

# 📅 Day-wise Plan

---

## 🗓 Day 1–2: Request Lifecycle (Foundation)

### 📚 Study

* Primer on Latency and Bandwidth
* TCP basics
* TLS basics
* HTTP overview (methods, status codes)

### 🛠 Build

```java
GET /hello
return "hello world";
```

### ✅ Task

Write all steps from:
Typing URL → Response rendered

---

## 🗓 Day 3: Chrome DevTools (Visibility)

### 📚 Study

* Network tab
* Waterfall timing
* TTFB

### 🛠 Practice

* Open any website
* Inspect request in Network tab

### ✅ Task

* Identify TTFB
* Identify where time is spent

---

## 🗓 Day 4–5: Backend Execution Model

### 📚 Study

* Thread per request model
* Thread pool basics
* Blocking vs non-blocking

### 🛠 Build

```java
Thread.sleep(2000);
return "slow response";
```

### ✅ Task

* Hit API
* Observe delay in DevTools
* Identify delay location

---

## 🗓 Day 6–7: Database Latency

### 📚 Study

* Indexing basics
* Query latency

### 🛠 Build

* Add DB (H2/MySQL)
* Create /user/{id}

### 🧪 Inject Delay

* Slow query or sleep

### ✅ Task

* Identify DB bottleneck signals

---

## 🗓 Day 8: External API Latency

### 📚 Study

* API-to-API calls

### 🛠 Build

* Call external API inside your API

### 🧪 Inject Delay

* Add artificial delay

### ✅ Task

* Identify external dependency latency

---

## 🗓 Day 9–10: Bottleneck Thinking

### 🧪 Practice Scenarios

1. Slow during peak traffic
2. Fast locally, slow in production
3. Intermittent slowness

### ✅ Task

For each:

* Causes
* Most likely cause
* Debug plan

---

## 🗓 Day 11: Networking Deep Dive

### 📚 Study

* DNS resolution
* TCP handshake

### ✅ Task

* Why first request is slow?
* Why keep-alive helps?

---

## 🗓 Day 12: Caching Basics

### 📚 Study

* Browser vs server caching

### 🛠 Practice

* Inspect cache headers in DevTools

### ✅ Task

* Explain how caching reduces latency

---

## 🗓 Day 13: Rate Limiting

### 📚 Study

* Why APIs throttle

### ✅ Task

Scenario: 429 error

* Why?
* Debug approach

---

## 🗓 Day 14: Final Integration

### 🧪 Challenge

API latency = 2 seconds

### ✅ Answer:

* Breakdown
* Possible causes
* Most likely cause
* Debug steps

---

# 🧠 Mental Model

Client → Network → Server → Business Logic → Database → Response

Always ask:

1. Where is the bottleneck?
2. Why?
3. Fix?
4. Trade-offs?

---

# 🚀 Execution

Start with Day 1.

No skipping.
No shortcuts.
Only thinking.
