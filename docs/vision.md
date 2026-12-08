# Product vision

## Problem
People who need to move their pet (relocation, long-distance adoption, international travel) depend on specialised carriers. Today the process tends to be opaque:
- It is hard to find reliable carriers and compare quotes.
- Health documentation (microchip, rabies vaccine, veterinary certificate) varies by country and is handled manually.
- **During the trip, the owner does not know where their pet is or how it is doing.** This is the main source of anxiety.

## Solution
**PetTransit** is a marketplace that connects customers with verified pet carriers and provides **real-time visibility** of the whole trip.

## Users (roles)
| Role | Main needs |
|---|---|
| **Customer** (`CUSTOMER`) | Register pets and their documents, publish transport requests, compare and accept quotes, pay, **track the trip live**, rate the service |
| **Carrier** (`CARRIER`) | Sign up with vehicles and licences, get verified, browse requests in their area, send quotes, run the trip reporting position, rest stops and incidents, confirm delivery |
| **Administrator** (`ADMIN`) | Verify carriers, oversee bookings and incidents |

## Main flow
1. The customer registers their pet and uploads its health documents.
2. They publish a **transport request** (origin, destination, dates, pet).
3. Verified carriers send **quotes**.
4. The customer accepts one; the **payment** is processed and the booking becomes **confirmed**.
5. A **trip** is created. The carrier app sends GPS positions and records rest stops ("walk and water") and incidents.
6. The customer follows the live map and receives notifications.
7. **Delivery** is confirmed (photo and signature) and the service is rated.

## Scope
**In scope (project goal):**
- Accounts, carrier verification, pets and documents, travel requirements per country.
- Transport requests, quotes, bookings and payments (simulated gateway or Stripe test mode).
- Real-time tracking and trip timeline.
- Email and push notifications.
- Android app (customer and carrier) and web client.
- CI/CD, quality and observability.

**Out of scope (for now):**
- Real payments, invoicing, tax.
- Real legal regulations per country: travel requirement rules are a simplified, didactic model.
- Customer–carrier chat and advanced reviews (candidates for future epics).
- Paid cloud deployment.

## Learning goal
The domain was chosen because it justifies everything the project aims to teach: microservices, relational and document persistence, synchronous and asynchronous communication, sagas, real time, security, mobile and web clients, CI/CD and observability.
