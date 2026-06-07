# Advanced EIGRP Multi-Domain Routing & Route Control Lab (GNS3)

## 📘 Overview

This GNS3 lab demonstrates advanced EIGRP multi-domain routing control in a large-scale enterprise network environment. The topology consists of multiple EIGRP Autonomous Systems (ASNs) interconnected through controlled route redistribution, route filtering, authentication, summarization, and RIP integration.

The project focuses on maintaining scalability, security, and routing stability while exchanging routes between multiple routing domains.

---

## 📸 Topology

![Network Topology](topology.png)

---

## 🎯 Objectives

### 1. EIGRP Multi-AS Communication

* Implemented multiple EIGRP Autonomous Systems:

  * AS 110
  * AS 111
  * AS 120
  * AS 150
  * AS 156
  * AS 190
  * AS 191
* Established route redistribution between EIGRP domains through border routers.
* Enabled controlled route exchange while maintaining routing policies.

### 2. RIP–EIGRP Redistribution

* Integrated RIP with selected EIGRP routing domains.
* Configured route redistribution between RIP and EIGRP.
* Applied metric translation to ensure protocol compatibility and proper route selection.

### 3. Authentication

* Configured EIGRP authentication to secure neighbor relationships.
* Implemented:

  * Plain-text authentication
  * MD5 authentication
* Prevented unauthorized EIGRP adjacency formation.

### 4. Route Summarization

* Configured manual route summarization at strategic boundary routers.
* Reduced routing table size.
* Improved convergence time and routing efficiency.

### 5. Route Filtering (Primary Objective)

* Applied ACLs and route-maps during route redistribution.
* Prevented selected prefixes from propagating into specific EIGRP domains.
* Enforced routing policies and minimized the risk of routing loops.

---

## 🧩 Network Features Demonstrated

| Feature                       | Description                                                         |
| ----------------------------- | ------------------------------------------------------------------- |
| EIGRP Multi-AS Redistribution | Controlled route exchange between multiple EIGRP autonomous systems |
| EIGRP–RIP Integration         | Route redistribution between RIP and EIGRP domains                  |
| Route Filtering               | ACL and route-map based filtering of selected prefixes              |
| Authentication                | Plain-text and MD5 authentication for EIGRP neighbors               |
| Route Summarization           | Manual route aggregation at boundary routers                        |
| Routing Policy Control        | Restricting route propagation between domains                       |
| Loop Prevention               | Controlled redistribution and filtering mechanisms                  |

---

## 🔍 Route Filtering Example (Router R5)

### Access Lists

```cisco
access-list 1 deny   192.168.124.64
access-list 1 deny   192.168.210.0 0.0.0.255
access-list 1 permit any

access-list 2 deny   200.11.11.0 0.0.0.255
access-list 2 deny   182.56.56.0 0.0.0.255
access-list 2 permit any

access-list 3 deny   172.16.2.0 0.0.0.255
access-list 3 permit any
```

### Route Maps

```cisco
route-map abc permit 10
 match ip address 1

route-map def permit 10
 match ip address 2

route-map xxx permit 10
 match ip address 3
```

### EIGRP Configuration

```cisco
router eigrp 110
 redistribute eigrp 191
 redistribute eigrp 190 route-map abc
 network 200.0.0.0
 no auto-summary

router eigrp 191
 redistribute eigrp 110
 redistribute eigrp 190 route-map xxx
 network 196.0.0.0
 no auto-summary

router eigrp 190
 redistribute eigrp 110
 redistribute eigrp 191 route-map def
 network 200.0.0.0
 auto-summary
```

---

## 🔎 Configuration Analysis

Router R5 acts as a redistribution boundary router between EIGRP Autonomous Systems 110, 190, and 191.

The route-maps apply ACL-based filtering during redistribution:

* Routes matching ACL 1 are filtered when redistributed from AS 190 into AS 110.
* Routes matching ACL 2 are filtered when redistributed from AS 191 into AS 190.
* Routes matching ACL 3 are filtered when redistributed from AS 190 into AS 191.

This design ensures that restricted prefixes are prevented from reaching unauthorized routing domains while allowing all other routes to propagate normally.

---

## 🗺️ Topology Summary

* Multiple EIGRP autonomous systems represent independent routing domains.
* Each domain contains loopback networks simulating internal enterprise subnets.
* Selected loopback networks are intentionally restricted and must not be advertised into specific ASNs.
* RIP routers exchange routes with neighboring EIGRP domains through controlled redistribution.
* Border routers perform:

  * Route filtering
  * Redistribution
  * Summarization
  * Authentication enforcement

---

## 🧮 Skills Demonstrated

* Advanced EIGRP Configuration
* Multi-AS EIGRP Design
* Route Redistribution
* EIGRP–RIP Integration
* Route Filtering with ACLs
* Route-Map Policy Control
* Routing Loop Prevention
* Route Summarization
* EIGRP Authentication
* Enterprise Routing Architecture
* Network Troubleshooting & Verification

---

## 🧰 Tools & Technologies

* GNS3 Network Simulator
* Cisco IOSv Routers
* Cisco Switching Concepts
* EIGRP
* RIP Version 2
* ACLs
* Route Maps
* MD5 Authentication
* Loopback Interfaces

---

## ✅ Verification Commands

```cisco
show ip route
show ip protocols
show ip eigrp neighbors
show ip eigrp topology
show ip route rip
show access-lists
show route-map
```

---

## 💡 Key Learning Outcomes

This lab demonstrates how enterprise networks can securely interconnect multiple routing domains while maintaining full control over route propagation.

The combination of:

* Route filtering using ACLs and route-maps
* Controlled redistribution
* Route summarization
* Authentication mechanisms

helps prevent routing loops, unauthorized route advertisement, excessive routing overhead, and instability in large-scale EIGRP environments.

---

## 📚 Concepts Covered

* EIGRP Autonomous Systems
* Route Redistribution
* EIGRP–RIP Interoperability
* Route Maps
* Access Control Lists (ACLs)
* Route Summarization
* EIGRP Authentication
* Enterprise Routing Design
* Routing Policy Enforcement
* Loop Prevention Strategies


## 👤 Author

**Ahmad07**

Network Engineer


[LinkedIn](https://www.linkedin.com/in/bakhtiyark)
