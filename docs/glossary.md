# Glossary — Ubiquitous language

The **ubiquitous language** (DDD) is the shared vocabulary between business and code. Each business concept has **exactly one name**, used identically in docs, conversations and code.

> If a new term appears in a story, it is added here **before** it is used in code.

## Actors
| Term | Code name | Definition |
|---|---|---|
| Customer | `Customer` | Person who hires the transport of their pet |
| Carrier | `Carrier` | Person or company that transports pets. Must be verified to send quotes |
| Administrator | `Admin` | Platform operator |

## Accounts (`account-service`)
| Term | Code name | Definition |
|---|---|---|
| Vehicle | `Vehicle` | A carrier's vehicle, with capacity and equipment (air conditioning, crates) |
| Carrier verification | `CarrierVerification` | Process by which an administrator validates a carrier's licences and documents. States: `PENDING`, `VERIFIED`, `REJECTED` |

## Pets (`pet-service`)
| Term | Code name | Definition |
|---|---|---|
| Pet | `Pet` | Animal owned by a customer (species, breed, weight, microchip) |
| Health document | `HealthDocument` | Document attached to a pet: health record, veterinary certificate, vaccines |
| Travel requirement | `TravelRequirement` | Documentation required to enter a destination country (simplified) |

## Bookings (`booking-service`)
| Term | Code name | Definition |
|---|---|---|
| Transport request | `TransportRequest` | A customer's request to move a pet from an origin to a destination on given dates |
| Quote | `Quote` | A carrier's price and conditions offer for a transport request |
| Booking | `Booking` | Agreement resulting from accepting a quote. Has a lifecycle (see architecture) |

## Payments (`payment-service`)
| Term | Code name | Definition |
|---|---|---|
| Payment | `Payment` | Charge associated with a booking |
| Refund | `Refund` | Reversal of a payment (saga compensation or cancellation) |

## Trip and tracking (`tracking-service`)
| Term | Code name | Definition |
|---|---|---|
| Trip | `Trip` | Physical execution of a confirmed booking |
| Position | `Position` | The carrier's GPS coordinates at a given instant |
| Rest stop | `RestStop` | A recorded break during the trip (water, walk, food) |
| Incident | `Incident` | A relevant event during the trip (motion sickness, delay, vet visit), with a severity |
| Timeline | `Timeline` | Chronological sequence of a trip's events (pickup, stops, incidents, borders, delivery) |
| Pickup | `Pickup` | Moment the carrier receives the pet |
| Delivery | `Delivery` | Moment the pet reaches its destination and receipt is confirmed |

## Notifications (`notification-service`)
| Term | Code name | Definition |
|---|---|---|
| Notification | `Notification` | Message sent to a user through a channel |
| Notification channel | `NotificationChannel` | Delivery medium: email, push |
