<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,30:1a1b27,60:4CAF50,100:8BC34A&height=200&section=header&text=Mandai&fontSize=40&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Hyperlocal%20Grocery%20%26%20LPG%20Delivery%20Platform&descSize=15&descAlignY=55" />

<br/>

![Status](https://img.shields.io/badge/Status-Production-4CAF50?style=for-the-badge)
![NDA](https://img.shields.io/badge/Source-NDA%20Protected-red?style=for-the-badge&logo=lock&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Android%20%2B%20Web-3DDC84?style=for-the-badge&logo=android&logoColor=white)

<br/>

*Full-stack hyperlocal delivery platform — customer app, rider app, admin dashboard, and cloud-native backend.*
*Source code is private under NDA — this repo documents the architecture, design decisions, and my contributions.*

</div>

---

## Overview

**Mandai** is a hyperlocal grocery and LPG delivery platform serving customers in India. The system comprises three client applications and a cloud-native backend handling the complete delivery lifecycle — from catalog browsing and cart management through order placement, rider assignment, real-time routing, and payment settlement.

### Platform Components

| Component | Description |
|-----------|-------------|
| **Customer App** | Android app (Play Store) — browse groceries, add to cart, checkout, track delivery |
| **Rider App** | Android app — accept orders, navigate pickup-to-dropoff, confirm delivery |
| **Admin Dashboard** | Web panel — manage catalog, track orders, monitor riders, analytics |
| **Backend API** | Cloud-native REST API — order orchestration, routing, payments, notifications |

---

## App Screenshots

<div align="center">
<table>
<tr>
<td align="center"><b>Home</b></td>
<td align="center"><b>Browse</b></td>
<td align="center"><b>Categories</b></td>
<td align="center"><b>Cart</b></td>
</tr>
<tr>
<td><img src="assets/home.png" width="200"/></td>
<td><img src="assets/browse.png" width="200"/></td>
<td><img src="assets/groceries.png" width="200"/></td>
<td><img src="assets/cart.png" width="200"/></td>
</tr>
</table>
</div>

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              MANDAI                                      │
│                                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐       │
│  │  Customer     │  │  Rider       │  │  Admin Dashboard         │       │
│  │  Android App  │  │  Android App │  │  (Web)                   │       │
│  │  (Play Store) │  │  (Internal)  │  │                          │       │
│  └──────┬───────┘  └──────┬───────┘  └────────────┬─────────────┘       │
│         │                 │                        │                      │
│         └─────────────────┼────────────────────────┘                      │
│                           │  REST API                                     │
│  ┌────────────────────────▼────────────────────────────────────────┐     │
│  │                  Fastify Backend (Node.js)                       │     │
│  │                                                                  │     │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌──────────────┐ │     │
│  │  │  Catalog   │ │  Orders    │ │  Delivery  │ │  Payments    │ │     │
│  │  │  Service   │ │  Service   │ │  Service   │ │  Service     │ │     │
│  │  └────────────┘ └────────────┘ └────────────┘ └──────────────┘ │     │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌──────────────┐ │     │
│  │  │  Rider     │ │  Routing   │ │  Auth &    │ │  Notification│ │     │
│  │  │  Mgmt      │ │  (OSRM)   │ │  Users     │ │  Service     │ │     │
│  │  └────────────┘ └────────────┘ └────────────┘ └──────────────┘ │     │
│  │                                                                  │     │
│  │  Durable Job Queue · Image Processing Pipeline                   │     │
│  └────────────────────────┬────────────────────────────────────────┘     │
│                           │                                              │
│  ┌────────────────────────▼────────────────────────────────────────┐     │
│  │                    PostgreSQL                                    │     │
│  │  Products · Orders · Users · Riders · Routes · Payments          │     │
│  └─────────────────────────────────────────────────────────────────┘     │
│                                                                          │
│  ┌────────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────────┐     │
│  │  AWS ECS   │  │  AWS ECR │  │  OSRM    │  │  S3 (Assets)     │     │
│  │  (Compute) │  │  (Images)│  │  (Routes)│  │                   │     │
│  └────────────┘  └──────────┘  └──────────┘  └───────────────────┘     │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

<div align="center">

| Layer | Technology |
|-------|-----------|
| **Customer App** | ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) |
| **Rider App** | ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) (Internal distribution) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white) ![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| **Database** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **Routing** | ![OSRM](https://img.shields.io/badge/OSRM-000000?style=flat-square) (Open Source Routing Machine — real road network) |
| **Cloud** | ![AWS ECS](https://img.shields.io/badge/AWS_ECS-FF9900?style=flat-square&logo=amazon-ecs&logoColor=white) ![AWS ECR](https://img.shields.io/badge/AWS_ECR-FF9900?style=flat-square&logo=amazon-web-services&logoColor=white) ![S3](https://img.shields.io/badge/AWS_S3-569A31?style=flat-square&logo=amazon-s3&logoColor=white) |
| **Security** | Decoder isolation · Image verification pipeline · OCI artifact packaging |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) |

</div>

---

## Key Features

### Customer Experience
- **Category browsing** — Vegetables, Fruits, Dairy, Pantry, Snacks & more
- **Smart search** — Find products by name with instant results
- **Dynamic pricing** — Percentage-based discounts, weight-based pricing
- **Cart management** — Add/remove items, quantity adjustment, checkout flow
- **Delivery tracking** — Real-time rider location and ETA
- **Address management** — Multiple delivery addresses with GPS pinning

### Rider System
- **Order acceptance** — Push notifications for nearby orders
- **Navigation** — OSRM-powered turn-by-turn routing (pickup → dropoff)
- **Delivery confirmation** — Mark delivery complete with proof
- **Pay snapshot** — Transparent delivery-based compensation

### Operations & Admin
- **Catalog management** — Add/edit products, categories, pricing, images
- **Order monitoring** — Real-time order status dashboard
- **Rider management** — Onboarding, assignment, performance tracking
- **Analytics** — Order volume, delivery times, revenue tracking

### Cloud Infrastructure
- **Container orchestration** — AWS ECS for auto-scaling backend services
- **Image registry** — AWS ECR for versioned container images
- **Route optimization** — Self-hosted OSRM with regional OSM data
- **Asset delivery** — S3 for product images and app assets
- **Security hardening** — Decoder isolation, image verification, SBOM scanning

---

## Delivery Flow

```
Customer places order
        │
        ▼
┌─────────────────┐
│  Order Service   │ ← Validates cart, calculates total, creates order
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment Service │ ← Processes payment, confirms order
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rider Matching  │ ← Finds nearest available rider
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  OSRM Routing   │ ← Calculates optimal pickup → dropoff route
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rider App      │ ← Rider navigates, picks up, delivers
└────────┬────────┘
         │
         ▼
   Order Complete ✓
```

---

## My Role

**Backend & Cloud Engineer**

- Architected the cloud-native backend on Fastify with PostgreSQL
- Built and deployed containerized services on AWS ECS/ECR
- Implemented OSRM routing engine integration for real-time delivery routes
- Designed the order orchestration pipeline (cart → payment → rider assignment → delivery)
- Built the image processing and security pipeline with decoder isolation
- Developed OCI artifact packaging for versioned deployments
- Managed 29+ versioned releases of the customer app and 6+ internal rider app builds
- Production deployment at scale with automated backup and retention policies

---

<div align="center">

<sub>Source code is proprietary and protected under NDA. This repository serves as a technical portfolio piece.</sub>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,30:1a1b27,60:4CAF50,100:8BC34A&height=100&section=footer" />

</div>
