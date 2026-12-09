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

- [Entity-Aggregate Diagram](#entity-aggregate-diagram)
  - [a.) Entity and value object classification](#a-entity-and-value-object-classification)
  - [b.) Association simplification](#b-association-simplification)
  - [c.) Aggregate decomposition](#c-aggregate-decomposition)
- [d.) Application Services](#d-application-services)
- [e.) Repositories](#e-repositories)
- [f.) Factories](#f-factories)
- [g.) Specifications](#g-specifications)
- [h.) Additional Invariants](#h-additional-invariants)

<!-- /code_chunk_output -->

---

## Entity-Aggregate Diagram

![](./assets/export/entity-aggregate-diagram.pdf)

Entity overview:
- `Client` - a registered user who can place reservations for tickets.
- `Match` - a scheduled soccer match for which tickets can be reserved.
- `TicketInventory` - represents the available ticket capacity and pricing for a specific match and price category, i.e., the number of seats available in that category in the specific match (= stadium).
  - the price per ticket is individually configurable for each ticket inventory (where the ordering of ticket prices should match the corresponding price categories in the stadium). But different matches may still have different prices even if the categories stay the same. For example: a final match may have higher prices than a group stage match for the same seat/pricing category.
- `Reservation` - represents the "connection table" between a `Client` and a `TicketInventory`, tracking the number of *requested* tickets for the specific category (= inventory instance).
- `Ticket` - represents an individual *materialized* ticket that has been issued/sold for a specific reservation (only possible after the reservation has been accepted/won the lottery and payment has been completed).
- `Notification` - stores persistent notification requests and serves as a transactional outbox. It tracks dispatch attempts and successful dispatch and allows retries independently of the originating domain operation.

Diagram notes/justifications:
- `Reservation::unitPrice` represents a snapshot of the `TicketInventory::ticketPrice` taken at the time the reservation was placed, to ensure the total price of the "order" remains consistent even if the ticket price changes later (since reservation \(\approx\) an order that has been placed).
- We need the `Notification` aggregate as a sort of transactional outbox to ensure that notification emails are successfully sent at least once for each relevant domain event. We assume a `NotificationService` is executed periodically to process process, e.g., reservations for ticket inventories after the payment deadline has passed. This transactional outbox avoids sending the same email multiple times for the same event once successful dispatch has been recorded.
- `TicketInventory` date times:
  - reservation and payment deadlines are tracked for each ticket inventory for each event, so different categories may be subject to different deadlines (e.g., "last-minute" categories may have shorter reservation windows and later payment deadlines).
  - all reservations of the same ticket inventory are subject to the same deadlines
  - `lotteryCompletedAt` keeps track of whether the lottery service has already processed this ticket inventory instance (idempotent check to avoid re-processing every time the lottery service runs); the completion timestamp must be persisted at the same time or after the state of associated reservations has been updated. If transactional update across aggregate boundaries is not possible, then at least all reservations must be updated atomically and reservations must be idempotent to repeated lotteries / illegal state transitions (lottery must require the `ReservationStatus::new` state). In that case `lotteryCompletedAt` serves as a cheap marker to avoid more expensive checks across all associated reservations.
    - `Notification` requests must be similarly created in the same transaction as the corresponding state updates, or eventual consistency between `Reservation` and `Notifications` must be otherwise guaranteed (e.g., via reliable at-least-once event message delivery between them), depending on where the consistency boundaries are drawn.
- `Reservation::status` lifecycle:

<div class="centered">

```latex {cmd=true, hide=true, run_on_save=true, modify_source=true}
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

![](../tmp/crossnote_pdf-d-9q1yfe/b00ff91fd550b9ee29f0abfc28c4b818_1.svg)


<!-- /code_chunk_output -->


</div>


### a.) Entity and value object classification 

Entities represent individually identifiable domain objects with independent identity and relevant lifecycles. Value objects such as `PostalAddress`, `EmailAddress`, `CreditCard`, `Money` and `TicketCategory` describe properties of entities and are distinguished by their attribute values rather than independent identities.

### b.) Association simplification

Associations are predominantly navigable from dependent entities towards referenced entities. Reverse collection navigations are omitted where they are not required for domain behavior. Repositories can provide reverse lookups without introducing additional navigational dependencies into the domain model.

### c.) Aggregate decomposition
Aggregates encapsulate closely related domain objects and establish explicit ownership boundaries. `Client`, `Reservation`, `Match`, `TicketInventory` and `Notification` are aggregate roots. Issued tickets belong exclusively to their corresponding reservation, while notifications have an independent delivery lifecycle. Cross-aggregate entity associations exclusively reference aggregate roots. We opted to model `Ticket` as an entity since in practice it would require some form of identity, e.g., for ticket validation at the entrance of the stadium. For now, tickets are only accessible via `Reservation::tickets`; if needed, the `Reservation` (aggregate root) repository could provide a shortcut to retrieve a specific ticket for a given reservation, rather than always fetching all tickets for no reason.

## d.) Application Services

Application services orchestrate use cases: they load aggregates via repositories, call domain logic (aggregates, factories, specifications) and persist the results. They hold no business rules themselves. Technical capabilities outside the domain (random numbers, e-mail dispatch) are accessed via interfaces whose implementations live in the infrastructure layer.

```puml
@startuml
class AccountService  <<service>>
AccountService : -clients: ClientRepository
AccountService : +register(email: EmailAddress, password: String, address: PostalAddress, creditCard: CreditCard): Client
AccountService : +login(email: EmailAddress, password: String): Client
@enduml
```

Constructs a new `Client` instance (via constructor, because no complex/non-local invariants here) and saves it to the `ClientRepository` if the email isn't already in use.

---

```puml
@startuml
class ReservationService  <<service>>
ReservationService : -clients: ClientRepository
ReservationService : -inventories: TicketInventoryRepository
ReservationService : -reservations: ReservationRepository
ReservationService : -reservationFactory: ReservationFactory
ReservationService : -ticketFactory: TicketFactory
ReservationService : -reservationSpecification: ReservationSpecification
ReservationService : +reserveTickets(matchId: Uuid, clientId: Uuid, category: TicketCategory, quantity: Integer): Reservation
ReservationService : +cancelReservation(reservationId: Uuid): void
ReservationService : +reduceTicketCount(reservationId: Uuid, newCount: Integer): Reservation
ReservationService : +search(clientId: Uuid, matchName: String): Reservation[]
ReservationService : +processPayment(reservationId: Uuid): void
ReservationService : +resendTickets(reservationId: Uuid): void
@enduml
```

Coordinates the reservation lifecycle (use cases 1 and 3):

- `reserveTickets(...)` resolves the `TicketInventory` via `getByMatchAndCategory(...)`, creates the reservation with the `ReservationFactory`, checks the 2500 € limit with the `ReservationSpecification`, and persists it.
- `cancelReservation(...)` and `reduceTicketCount(...)` are only allowed while the reservation is in state `new` or `accepted`.
- `search(...)` uses `ReservationRepository::findByClient(...)` instead of a navigation from `Client`.
- `processPayment(...)` sets the status to `paid` and materializes the `Ticket` instances via the `TicketFactory` into `Reservation::tickets`.
- `resendTickets(...)` allows a client to request his/her tickets again (e.g., if the email did not arrive) by scheduling a new `ticketDelivery` notification.

---

```puml
@startuml
class LotteryService  <<service>>
LotteryService : -inventories: TicketInventoryRepository
LotteryService : -reservations: ReservationRepository
LotteryService : -notificationService: NotificationService
LotteryService : -random: RandomSource
LotteryService : +process(inventoryId: Uuid): void
@enduml
```

Retrieves and processes relevant reservations (state `new`) for the specified inventory, draws the winners using the `RandomSource` until the capacity of the inventory is used up, and uses the notification service to schedule notifications. Reservations are won or lost as a whole (no partial allocation), so that the group can sit together. Manages the transaction in which the following are committed: `TicketInventory::lotteryCompletedAt`, reservation state updates (`accepted`/`rejected`), related notifications (transactional outbox). Called by some background service when the `TicketInventory::reservationDeadline` has passed (inventories are found via `TicketInventoryRepository::findLotteryDue(...)`).

---

```puml
@startuml
class NotificationService <<service>>
NotificationService : -notifications: NotificationRepository
NotificationService : -notificationFactory: NotificationFactory
NotificationService : -reservations: ReservationRepository
NotificationService : -inventories: TicketInventoryRepository
NotificationService : -mailGateway: MailGateway
NotificationService : +scheduleNotifyStatusChanged(reservations: Reservation[]): void
NotificationService : +scheduleTicketDeliveries(inventoryId: Uuid): void
NotificationService : +schedulePaymentReminders(inventoryId: Uuid): void
NotificationService : +dispatchPending(): void
@enduml
```

Implements the transactional outbox for use cases 2 and 4:

- `scheduleNotifyStatusChanged(...)` creates `reservationAccepted` or `reservationRejected` notifications after the lottery (the accepted ones include the payment deadline).
- `scheduleTicketDeliveries(...)` and `schedulePaymentReminders(...)` are called periodically after `TicketInventory::paymentDeadline` has passed: paid reservations get a `ticketDelivery` notification, accepted but unpaid reservations a `paymentReminder`. Per reservation and notification type at most one notification is created, which makes repeated runs idempotent.
- `dispatchPending()` repeatedly calls `NotificationRepository::acquireEligible()`, sends the e-mail via the `MailGateway` (for `ticketDelivery` with the tickets as attachment), and records success or a failed attempt on the notification. Since successful dispatch is tracked in the `Notification`, no additional `sent` status is needed on `Reservation`.

---

```puml
@startuml
interface RandomSource <<gateway>>
RandomSource : +nextInt(bound: Integer): Integer
@enduml

@startuml
interface MailGateway <<gateway>>
MailGateway : +send(to: EmailAddress, subject: String, body: String, attachments: Ticket[]): void
@enduml
```

Technical interfaces used by the services above. `RandomSource` makes the lottery testable (deterministic implementation in tests) and keeps the domain independent of a concrete random number generator. `MailGateway` hides the e-mail infrastructure; failures are reported as exceptions so that `dispatchPending()` can record the failed attempt.

**Assumption:** Matches and ticket inventories are set up by the organiser outside the four use cases (e.g., via data import, using `TicketInventoryFactory`); therefore no application service is modelled for their creation.


## e.) Repositories

Each aggregate root has exactly one repository: `Client`, `Reservation`, `Match`, `TicketInventory` and `Notification`. The interfaces belong to the domain layer; implementations are infrastructure concerns. Value objects (`PostalAddress`, `EmailAddress`, `CreditCard`, `Money`, `TicketCategory`) have no repository since they are persisted as part of their owning aggregate. `Ticket` has none either, since it is not an aggregate root and is only reachable via `Reservation::tickets`. Reservations are never deleted; cancellation is modelled by the status `cancelled`, so no `remove` operation is needed.

```puml
@startuml
class ReservationRepository <<repository>>
ReservationRepository : +getById(id: Uuid): Reservation
ReservationRepository : +findByClient(clientId: Uuid): Reservation[]
ReservationRepository : +findByClient(clientId: Uuid, matchName: String): Reservation[]
ReservationRepository : +findByInventory(inventoryId: Uuid): Reservation[]
ReservationRepository : +findByInventory(inventoryId: Uuid, allowedStates: Set<ReservationStatus>): Reservation[]
ReservationRepository : +save(reservation: Reservation): void
@enduml
```

```puml
@startuml
class ClientRepository <<repository>>
ClientRepository : +getById(id: Uuid): Client
ClientRepository : +getByEmail(email: EmailAddress): Client
ClientRepository : +save(client: Client): void
@enduml
```

```puml
@startuml
class MatchRepository <<repository>>
MatchRepository : +getById(id: Uuid): Match
MatchRepository : +findAll(): Match[]
MatchRepository : +save(match: Match): void
@enduml
```

```puml
@startuml
class TicketInventoryRepository <<repository>>
TicketInventoryRepository : +getById(id: Uuid): TicketInventory
TicketInventoryRepository : +getByMatchAndCategory(matchId: Uuid, category: TicketCategory): TicketInventory
TicketInventoryRepository : +findLotteryDue(now: DateTime): TicketInventory[]
TicketInventoryRepository : +findPaymentDeadlinePassed(now: DateTime): TicketInventory[]
TicketInventoryRepository : +save(inventory: TicketInventory): void
@enduml
```

`getByMatchAndCategory(...)` resolves the inventory a client reserves tickets for (`ReservationService::reserveTickets`). `findLotteryDue(...)` returns all inventories whose reservation deadline has passed and whose `lotteryCompletedAt` is still unset; it is used by the background job that triggers `LotteryService::process(...)`. `findPaymentDeadlinePassed(...)` returns all inventories whose payment deadline has passed and whose lottery has been completed; it is used by the periodic background job that triggers `NotificationService::scheduleTicketDeliveries(...)` and `NotificationService::schedulePaymentReminders(...)`. Since these methods are idempotent (at most one notification per reservation and type), inventories may be returned again in later runs without side effects.

`getByMatchAndCategory(...)` resolves the inventory a client reserves tickets for (`ReservationService::reserveTickets`). `findLotteryDue(...)` returns all inventories whose reservation deadline has passed and whose `lotteryCompletedAt` is still unset; it is used by the background job that triggers `LotteryService::process(...)`.

```puml
@startuml
class NotificationRepository <<repository>>
NotificationRepository : +getById(id: Uuid): Notification
NotificationRepository : +acquireEligible(): Notification?
NotificationRepository : +save(notification: Notification): void
@enduml
```

`acquireEligible()` retrieves a notification that is eligible for processing (not yet successfully dispatched, attempts not yet exhausted), if any. If no eligible notifications exist, it returns `null` (or equivalent).

## f.) Factories

Factories encapsulate the creation of objects whose construction involves more than simple assignment, so that no object can come into existence in an invalid state. Creation of simple aggregates without non-local invariants (`Client`, see `AccountService`) uses the constructor directly. Invariants that span several aggregates and require repository access (e.g., the 2500 € limit) are not checked in factories but in the `ReservationSpecification`, which `ReservationService` calls before persisting.

```puml
@startuml
class ReservationFactory  <<factory>>
ReservationFactory : + create(client: Client, inventory: TicketInventory, ticketCount: Integer): Reservation
@enduml
```

Assigns a new UUID, sets the status to `new`, snapshots `unitPrice` from `TicketInventory::ticketPrice` and enforces the local invariant `1 <= ticketCount <= 6`. References to `Client` and `TicketInventory` are stored as aggregate root references.

```puml
@startuml
class TicketInventoryFactory <<factory>>
TicketInventoryFactory : + create(match: Match, capacity: Integer, category: TicketCategory, ticketPrice: Money,\n        reservationDeadline: DateTime, paymentDeadline: DateTime): TicketInventory
@enduml
```

Creates a ticket inventory with `lotteryCompletedAt` unset and ensures `capacity >= 0` and `reservationDeadline < paymentDeadline`. Uniqueness of the category per match is a non-local invariant and is checked via `TicketInventoryRepository` by the caller.

```puml
@startuml
class TicketFactory  <<factory>>
TicketFactory : + createFor(reservation: Reservation): Ticket[]
@enduml
```

Precondition: the reservation has the status `paid`. Creates exactly `Reservation::ticketCount` tickets, each with its own UUID and a unique `validationCode` (e.g., for validation at the stadium entrance). Called by `ReservationService::processPayment(...)`, which stores the result in `Reservation::tickets`. This keeps code generation out of the `Reservation` entity.

```puml
@startuml
class NotificationFactory  <<factory>>
NotificationFactory : + create(reservation: Reservation, type: NotificationType): Notification
@enduml
```

Creates a pending notification (outbox entry) for a reservation with a new UUID, `createdAt` set to the current time, `retryCount = 0` and no `succeededAt`/`lastAttemptAt`. Called by `NotificationService` in the same transaction as the corresponding state change, so no status change is lost.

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
  pre: self.reservations.findByClient(reservation.client.id)->forAll(r | r.id <> reservation.id)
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
    ->select(r | r.status <> ReservationStatus::cancelled and r.status <> ReservationStatus::rejected)
    ->forAll(r1, r2 | 
      r1.client = r2.client and r1 <> r2 
      implies r1.inventory.match <> r2.inventory.match)
```

\(\implies\) Any two distinct, non-cancelled reservations made by the same client must be for some price category of different matches.
