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
- [h.) Additional Invariants](#h-additional-invariants)

<!-- /code_chunk_output -->

---

## abc.) Entity-Aggregate Diagram

![](./assets/export/entity-aggregate-diagram.pdf)

Entity overview:
- `Client` - a registered user who can place reservations for tickets.
- `Match` - a scheduled soccer match for which tickets can be reserved.
- `TicketInventory` - represents the available ticket capacity and pricing for a specific match and price category, i.e., the number of seats available in that category in the specific match (= stadium).
  - the price per ticket is individually configurable for each ticket inventory (where the ordering of ticket prices should match the corresponding price categories in the stadium). But different matches may still have different prices even if the categories stay the same. For example: a final match may have higher prices than a group stage match for the same seat/pricing category.
- `Reservation` - represents the "connection table" between a `Client` and a `TicketInventory`, tracking the number of *requested* tickets for the specific category (= inventory instance).
- `Ticket` - represents an individual *materialized* ticket that has been issued/sold for a specific reservation (only possible after the reservation has been accepted/won the lottery and payment has been completed).
- `Notification` - a transactional outbox to ensure that notification emails are sent at least once for each relevant domain event, tracks delivery attempts and status for each notification, and ensures that successfully sent notifications are not sent again.

Diagram notes/justifications:
- `Reservation::unitPrice` represents a snapshot of the `TicketInventory::ticketPrice` taken at the time the reservation was placed, to ensure the total price of the "order" remains consistent even if the ticket price changes later (since reservation \(\approx\) an order that has been placed).
- We need the `Notification` aggregate as a sort of transactional outbox to ensure that notification emails are successfully sent at least once for each relevant domain event. We assume a `NotificationService` is executed periodically to process process, e.g., reservations for ticket inventories after the payment deadline has passed. This transactional outbox avoids sending the same email multiple times for the same event once successful dispatch has been recorded.
- `TicketInventory` date times:
  - reservation and payment deadlines are tracked for each ticket inventory for each event, so different categories may be subject to different deadlines (e.g., "last-minute" categories may have shorter reservation windows and later payment deadlines).
  - all reservations of the same ticket inventory are subject to the same deadlines
  - `lotteryCompletedAt` keeps track of whether the lottery service has already processed this ticket inventory instance (idempotent check to avoid re-processing every time the lottery service runs); the completion timestamp must be persisted at the same time or after the state of associated reservations has been updated. If transactional update across aggregate boundaries is not possible, then at least all reservations must be updated atomically and reservations must be idempotent to repeated lotteries / illegal state transitions (lottery must require the `ReservationStatus::new` state). In that case `lotteryCompletedAt` serves as a cheap marker to avoid more expensive checks across all associated reservations.
- `Reservation::status` lifecycle:

<div class="centered">

```latex {cmd=true, hide=true, run_on_save=false, modify_source=true}
\documentclass{standalone}
\usepackage{tikz}
\usetikzlibrary{arrows.meta, positioning, shapes.geometric, calc}
\begin{document}
\begin{tikzpicture}[->,>=stealth,shorten >=1pt,auto,node distance=5cm,
  main node/.style={circle,draw,minimum size=28mm},
  end node/.style={circle,draw,minimum size=26mm},
  invisible node/.style={},
  group node/.style={rectangle,draw,rounded corners,fill=gray!20}]
      
      \node[invisible node] (start) {};
      \node[main node] (new) [right of=start,below of=start, node distance=2.5cm] {\texttt{new}};
      \node[main node] (accepted) [right of=new] {\large\texttt{accepted}};
      \node[main node] (rejected) [below of=new] {\large \texttt{rejected}};
      \node[end node] (E1) at (rejected) {};
      \node[main node] (paid) [right of=accepted] {\large \texttt{paid}};
      \node[end node] (E2) at (paid) {};
      \node[main node] (cancelled) [below of=accepted] {\large \texttt{cancelled}};
      \node[end node] (E3) at (cancelled) {};
      
      \path[every node/.style={fill=none,inner sep=3pt}]
          (start) edge node {\large \textit{start}} (new)
          (new) edge node {\large won lottery} (accepted)
              edge node {\large lost lottery} (rejected)
              edge node {\large cancel} (cancelled)
          (accepted) edge node {\large pay} (paid)
              edge node {\large cancel} (cancelled);
      
\end{tikzpicture}
\end{document}
```

<!-- code_chunk_output -->

![](../tmp/crossnote_pdf-d-4eUnOj/390de2b403c3f1005db5ddfeb6a67c1f_1.svg)


<!-- /code_chunk_output -->


</div>

## g.) Specifications

> Each client cannot reserve tickets for more than 2500 €

\(\implies\) Assumption: "reserved tickets" \(\iff\) *pending* or *unpaid* reservations

This constraint can be enforced using the `ReservationSpecification` class, since it cannot be enforced locally to a single reservation instance and requires knowledge of the client's total reservations.

```puml
@startuml
class           ReservationSpecification  <<specification>>
ReservationSpecification : -reservations: ReservationRepository
ReservationSpecification : +isAllowedToPlaceReservation(reservation: Reservation): boolean
@enduml
```

Conceptually:

```ocl
context ReservationSpecification::isAllowedToPlaceReservation(reservation: Reservation)
  pre: self.reservations.findByClient(reservation.client.id)->forall(r | r.id <> reservation.id)
  post: result =
    self.reservations.findByClient(reservation.client.id)
      ->select(r | r.status = ReservationStatus::new or r.status = ReservationStatus::accepted)
      ->collect(r | r.ticketCount * r.unitPrice.amountMinor)
      ->sum()
    + reservation.ticketCount * reservation.unitPrice.amountMinor
    <= 2500 * 100
```

So, the `ReservationSpecification` ensures that a client cannot place a reservation that would cause their total reserved amount to exceed 2500 €. As a precondition, the candidate reservation must not already have been persisted in the repository.

For the sake of simplicity, we assume that all monetary values are in euros, which allows us to focus on the domain logic without dealing with currency conversions. We express these assumptions as invariants on the `Money` class:

```ocl
context Money
  inv: self.currencyCode = 'EUR'
  inv: self.amountMinor >= 0
```

## h.) Additional Invariants

```puml
@startuml
class Match <<Entity>>
Match : +id: UUID
Match : +name: String
Match : +description: String
Match : +dateTime: DateTime
Match : +stadium: String

class TicketInventory  <<Entity>>
TicketInventory : +id: UUID
TicketInventory : +capacity: Integer
TicketInventory : +reservationDeadline: DateTime
TicketInventory : +paymentDeadline: DateTime
TicketInventory : +lotteryCompletedAt: DateTime [0..1]

class TicketCategory  <<ValueObject>>
TicketCategory : +code: String

Match "1" <-- "0..*" TicketInventory: match
TicketInventory o-right-> "1" TicketCategory: category
@enduml
```

For any given match, there must be no two ticket inventories with the same category. Also, the lottery must be completed after the reservation deadline and before the payment deadline; the lottery completion date serves as an idempotency marker for the lottery process.

```ocl
context TicketInventory
  inv: self.capacity >= 0
  inv: self.reservationDeadline < self.paymentDeadline
  inv: self.lotteryCompletedAt <> null implies 
    self.reservationDeadline < self.lotteryCompletedAt
    and self.lotteryCompletedAt < self.paymentDeadline
  inv: TicketInventory.allInstances()->forAll(i1,i2 |
    i1 <> i2 and i1.match = i2.match
    implies i1.category <> i2.category)

```

---

```puml
@startuml
class Client  <<Entity>>
Client : +id: UUID
Client : ...

class Reservation  <<Entity>>
Reservation : +id: UUID
Reservation : +ticketCount: Integer
Reservation : +status: ReservationStatus

class TicketInventory  <<Entity>>
TicketInventory : +id: UUID
TicketInventory : +capacity: Integer
TicketInventory : +reservationDeadline: DateTime
TicketInventory : +paymentDeadline: DateTime
TicketInventory : +lotteryCompletedAt: DateTime [0..1]

Client "1" <-right- "0..*" Reservation: client
Reservation "0..*" -right-> "1" TicketInventory: inventory
@enduml
```

The number of accepted ticket reservation must not exceed the available capacity of the corresponding ticket inventory:

```ocl
context TicketInventory
  inv: self.capacity >= Reservation.allInstances()
    ->select(r | r.inventory = self)
    ->select(r | r.status = ReservationStatus::accepted or r.status = ReservationStatus::paid)
    ->collect(r | r.ticketCount)
    ->sum()
```

> &lsqb;Clients&rsqb; can reserve up to 6 tickets (of one particular price category &lsqb;per match&rsqb;) &lsqb;...&rsqb;

```ocl
context Reservation
  inv: self.ticketCount > 0 and self.ticketCount <= 6
  inv: Reservation.allInstances()
    ->select(r | r.status <> ReservationStatus::cancelled)
    ->forall(r1, r2 | 
      r1.client = r2.client and r1 <> r2 
      implies r1.inventory.match <> r2.inventory.match)
```

\(\implies\) Any two distinct, non-cancelled reservations made by the same client must be for some price category of different matches.