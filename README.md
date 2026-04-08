# Tech Stack of X (Formerly Twitter)

## Overview
X, previously known as Twitter, is a social media platform used by millions globally. Users post content, follow others, and interact in real time. Behind the sleek interface, X relies on a **complex, highly scalable web architecture** to ensure fast responses, reliability, and real-time communication.

This document explores X’s **frontend, backend, databases, APIs, messaging, and infrastructure**, with explanations for why each technology is used.

---

## Frontend

- **React.js**
  - A JavaScript library for building dynamic and interactive user interfaces.
  - Enables **component-based development**, making it easy to reuse elements like tweet boxes, timelines, and notifications.
  - **Why X uses it:** Provides smooth, responsive updates to user feeds and allows millions of concurrent users to interact without page reloads.

- **Redux**
  - Manages application state across components.
  - Ensures the frontend can **efficiently update UI** when user data or tweets change.
  - **Why X uses it:** Complex state changes (feeds, notifications, likes) are synchronized in real time across the platform.

- **HTML5 & CSS3**
  - Standard technologies for rendering content in web browsers.
  - **Why X uses them:** Core to displaying web pages consistently and responsively on all devices.

---

## Backend

- **Scala / Java**
  - High-performance languages designed for concurrency and heavy load.
  - **Why X uses them:** Able to handle millions of requests per second, especially for tweets, follows, and likes.

- **Finagle (Twitter RPC framework)**
  - Handles remote procedure calls between microservices.
  - **Why X uses it:** Allows **distributed services** to communicate efficiently, crucial for a platform of X’s scale.

- **Node.js**
  - Used for lightweight microservices and specific API endpoints.
  - **Why X uses it:** Fast I/O for smaller, high-frequency tasks, like notifications or realtime chat features.

---

## Databases

- **MySQL**
  - Relational database storing structured information like user profiles, tweets, and relationships.
  - **Why X uses it:** Reliable storage for relational data where **data integrity** matters.

- **Redis**
  - In-memory database used for caching frequently accessed data.
  - **Why X uses it:** Reduces latency, allowing timelines, trending topics, and notifications to load **instantly**.

- **Manhattan (Twitter’s NoSQL solution)**
  - Handles massive distributed data storage for high-read/write workloads.
  - **Why X uses it:** Ensures scalability for global operations and supports millions of concurrent users.

---

## Messaging & Queueing

- **Apache Kafka**
  - Distributed streaming platform for handling real-time data.
  - **Why X uses it:** Processes billions of tweets, notifications, and events daily; ensures **reliable, ordered message delivery**.

---

## API Layer

- **REST API**
  - Provides endpoints for frontend and third-party app interaction.
  - **Why X uses it:** Standard interface for web and mobile clients to interact with backend services.

- **GraphQL (select features)**
  - Lets clients request only the data they need.
  - **Why X uses it:** Reduces over-fetching of data, improves efficiency for third-party apps or mobile clients.

---

## Infrastructure & Deployment

- **Docker**
  - Containerizes services for consistent deployment.
  - **Why X uses it:** Ensures applications run **the same way everywhere**, reducing environment issues.

- **Kubernetes**
  - Orchestrates containers across servers.
  - **Why X uses it:** Automates scaling and management of services, which is critical during viral trends or traffic spikes.

- **AWS & On-Prem Data Centers**
  - Hosts services, stores data, and delivers content globally.
  - **Why X uses it:** Provides **reliability, redundancy, and global availability**.

---

## Summary

X combines a **modern, distributed tech stack**:

- Frontend: React, Redux, HTML5/CSS3 → smooth, interactive experience.
- Backend: Scala, Java, Node.js → high performance, concurrency, and microservices.
- Databases: MySQL, Redis, Manhattan → structured, cached, and scalable storage.
- Messaging: Kafka → real-time processing.
- APIs: REST & GraphQL → frontend and third-party communication.
- Infrastructure: Docker, Kubernetes, AWS → scalable, reliable deployment.

**Goal:** Deliver a platform that is **fast, reliable, and highly scalable**, serving millions of real-time users worldwide.

---

## References

1. [Twitter Engineering Blog](https://blog.twitter.com/engineering)
2. [High Scalability: Twitter Architecture](http://highscalability.com/blog/2012/4/9/twitter-architecture.html)
3. [StackShare: Twitter Tech Stack](https://stackshare.io/twitter/twitter)
