@import "./.crossnote/style.less";

### FooBaTic Case Study &mdash; DDD Project

#### abc.) Entity-Aggregate Diagram

![](./assets/export/entity-aggregate-diagram.pdf)

#### g.) Specifications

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