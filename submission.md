@import "./.crossnote/style.less";

<div class="header">

MIN-SWA

Gizem Ergün, Frederik Höft

2026-12-10

</div>

# FooBaTic Case Study &mdash; DDD Project

*Please develop in a group of two or three students a domain model of the application scenario
described below. Apply Domain-driven Design according to the following steps and justify your
decisions in a document.*

<!-- @import "[TOC]" {cmd="toc" depthFrom=2 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [abc.) Entity-Aggregate Diagram](#abc-entity-aggregate-diagram)
- [g.) Specifications](#g-specifications)

<!-- /code_chunk_output -->

---

## abc.) Entity-Aggregate Diagram

![](./assets/export/entity-aggregate-diagram.pdf)

## g.) Specifications

> Each client cannot reserve tickets for more than 2500 €

This constraint can be enforced using the `ReservationSpecification` class, since it cannot be enforced locally to a single reservation instance and requires knowledge of the client's total reservations. Conceptually:

```puml
@startuml
class           ReservationSpecification  <<specification>>
ReservationSpecification : +isAllowedToPlaceReservation(reservation: Reservation): boolean
@enduml
```

```ocl
TODO
```