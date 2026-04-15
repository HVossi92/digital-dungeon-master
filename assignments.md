# CS Masters — Digital Dungeon Master
## Full Assignment Track: Elixir · Phoenix · LiveView · Ash Framework · SQLite

> **Course premise.** This is not a framework tutorial. It is a course in designing systems that behave correctly when multiple humans interact with them simultaneously. Elixir, Phoenix, Ash, and SQLite are the medium. The dungeon master is the domain. Correctness under concurrency is the subject.

---

## How each assignment is structured

Every assignment follows the same three-part structure used in graduate engineering courses:

1. **Lecture** — The computer science concepts you need to understand before you touch code. Read this first and make sure you could explain every idea to a peer.
2. **Reading** — Primary sources: official documentation, papers, or canonical blog posts. You are expected to have read these before the lab session.
3. **Assignment** — The concrete build task, acceptance criteria, and the fun challenge that makes it memorable.

A character you create in Assignment 1 travels with you for the entire semester. Name them well.

---

---

# Assignment 1 — "The Tavern Exists"

## Part 1: Lecture

### 1.1 What is a domain model?

A **domain model** is a representation of the concepts, rules, and relationships that define a problem space — independent of any database schema, HTTP endpoint, or UI. In software engineering, the term comes from Eric Evans's *Domain-Driven Design* (DDD), which distinguishes the **domain layer** (what the business cares about) from the **infrastructure layer** (how data is stored or transmitted).

In classic object-oriented design, a domain model is expressed as classes with behavior. In functional systems like Elixir, it is expressed as data structures and pure functions that transform them. The key insight is the same in both: **the domain should not know about the database**.

This matters because if your domain logic is entangled with SQL queries, changing your storage engine or adding a cache breaks business rules. Separation of concerns at this level is what makes systems maintainable at scale.

### 1.2 Entities vs. value objects vs. resources

DDD distinguishes two kinds of domain objects:

- An **entity** has a stable identity that persists over time. A `Player` is still the same player whether their email changes or not — because they have a unique ID.
- A **value object** has no identity of its own; it is defined entirely by its data. A `DiceRoll` of `{sides: 20, result: 17}` is interchangeable with any other roll with the same values.

**Ash introduces a third concept: the resource.** An `Ash.Resource` is not simply a model or an ActiveRecord object. It is a declarative description of:
- the data shape (attributes)
- the relationships to other resources
- the actions that are permitted
- the policies that govern access
- the calculations and aggregates exposed

Think of an Ash resource as a contract: it says what the world is allowed to do with this data, not just what columns it has.

### 1.3 Why Ash uses actions instead of CRUD

Traditional web frameworks (Rails, Django, Laravel) expose CRUD — Create, Read, Update, Delete — as the primitive operations on any model. This is convenient but misleading, because most real business operations are not generic. A `User` is not just "updated" — they are `verified`, `suspended`, `promoted_to_admin`, `password_reset`. Each of these has different authorization rules, different side effects, and different validation logic.

Ash makes this explicit through **actions**. Every change to a resource happens through a named action. The default actions (`create`, `read`, `update`, `destroy`) exist for convenience, but you are expected to replace them with domain-specific actions as your model matures. This is the difference between `User.update(id, %{role: "admin"})` and `User.promote_to_admin(id, %{authorized_by: current_user})`.

This design has a practical consequence: **your authorization logic lives in one place** (the action definition and its policies), not scattered across controllers, service objects, and callbacks.

### 1.4 Elixir fundamentals you need here

Before writing any Ash code, make sure you can answer these:

- What is a **module** in Elixir, and how does `use SomeMacro` work? (`use` calls `__using__/1`, which injects code into your module at compile time. This is how `use Ash.Resource` adds all of Ash's DSL to your module.)
- What is a **struct**? (A named map with compile-time-checked keys. Every Ash resource instance is a struct.)
- What is **pattern matching**, and why does Elixir use `{:ok, result}` / `{:error, reason}` tuples? (Because exceptions are for truly exceptional situations; expected failure paths should be explicit in the type system.)
- What is the **pipe operator** `|>`? (It threads the result of one expression as the first argument of the next. Essential for reading Ash code.)

### 1.5 SQLite and AshSqlite

SQLite is a serverless, file-based relational database. Unlike PostgreSQL or MySQL, it runs in the same process as your application. This has profound implications:

- **Concurrency model:** SQLite uses file-level locking. By default, only one writer at a time. You will configure WAL (Write-Ahead Logging) mode, which allows one writer and multiple concurrent readers simultaneously — adequate for a small multi-player game.
- **Durability:** With `synchronous = NORMAL` and WAL mode, SQLite provides crash-safe durability for most workloads. You are not sacrificing correctness; you are trading peak write throughput (which you don't need) for operational simplicity (which you do).
- **When to graduate:** If you ever need concurrent writes from multiple OS processes, or replication, you graduate to PostgreSQL. For this course, SQLite is the right tool.

`AshSqlite` is the Ash data layer for SQLite. It uses Ecto under the hood for migrations and query generation, but you rarely interact with Ecto directly — Ash abstracts it through resource definitions and actions.

---

## Part 2: Reading

Complete all readings before the lab session.

**Primary (required):**
- [Ash Framework: Getting Started Guide](https://ash-hq.org/docs/guides/ash/latest/get_started) — Read the full intro and the "Resources" section.
- [Ash Framework: Actions](https://ash-hq.org/docs/guides/ash/latest/topics/actions) — Understand create, read, update, destroy and when to use custom actions.
- [AshSqlite: Getting Started](https://ash-hq.org/docs/guides/ash_sqlite/latest/get_started_with_sqlite) — Configuration and migrations.
- [Elixir Getting Started Guide: Basic Types through Pattern Matching](https://elixir-lang.org/getting-started/introduction.html) — Chapters 1–9 if you are new to Elixir.

**Secondary (recommended):**
- Evans, Eric. *Domain-Driven Design*, Chapter 2: "Communication and the Use of Language" and Chapter 5: "A Model Expressed in Software." These are the CS foundations Ash is built on.
- [SQLite WAL mode documentation](https://www.sqlite.org/wal.html) — Understand what you are configuring and why.
- [Elixir School: Basics](https://elixirschool.com/en/lessons/basics/basics) — Concise reference if the official guide is too slow.

---

## Part 3: Assignment

### Goal
Build the foundational data model. By the end, the world can hold players, campaigns (groups), and characters.

### Acceptance criteria

- [ ] `Player` resource exists with at minimum: `id`, `email`, `hashed_password`, `inserted_at`
- [ ] `Group` resource exists with: `id`, `name`, `description`, `inserted_at`
- [ ] `Character` resource exists with: `id`, `name`, `class`, `level`, `backstory`, `player_id`, `group_id`
- [ ] `Character` belongs to `Player` and belongs to `Group` — enforced at the Ash relationship level, not just the database level
- [ ] All resources have at minimum a `:create` and a `:read` action
- [ ] Migrations are generated via `mix ash.codegen` and applied via `mix ash.migrate`
- [ ] You can create a character via `iex -S mix` using Ash's code interface and read it back
- [ ] SQLite is configured with WAL mode

### Suggested resource skeleton

```elixir
defmodule MyApp.Accounts.Player do
  use Ash.Resource,
    domain: MyApp.Accounts,
    data_layer: AshSqlite.DataLayer

  sqlite do
    table "players"
    repo MyApp.Repo
  end

  attributes do
    uuid_primary_key :id
    attribute :email, :string, allow_nil?: false
    attribute :hashed_password, :string, allow_nil?: false, sensitive?: true
    create_timestamp :inserted_at
  end

  actions do
    defaults [:read]
    create :create do
      accept [:email, :hashed_password]
    end
  end
end
```

### Fun challenge 🎲

Create your own character — the one you will play all semester. Give them a name, a class (Wizard, Rogue, Paladin, etc.), and a backstory of at least three sentences. Insert them via `iex` and read them back. Keep the character ID; you will need it in every future assignment.

---

---

# Assignment 2 — "World Separation Magic"

## Part 1: Lecture

### 2.1 Multi-tenancy: the problem

Multi-tenancy means a single application instance serves multiple isolated groups of users whose data must never mix. In a dungeon master application, each campaign (Group) is its own universe — Player A in Campaign 1 must never be able to read, write, or influence the state of Campaign 2.

There are three classical strategies:

| Strategy | Isolation | Cost | When to use |
|---|---|---|---|
| Separate databases | Strongest | High | Enterprise SaaS, regulatory requirements |
| Separate schemas | Strong | Medium | PostgreSQL-only, large tenant count |
| Row-level (shared tables) | Adequate | Low | Most applications, including this one |

You will use **row-level isolation**: every sensitive table has a `group_id` column, and every query is automatically scoped to the current group. The challenge is enforcing this consistently — one forgotten `WHERE` clause and data leaks.

### 2.2 Why policies beat controller checks

The naive approach to multi-tenancy is to add a check in every controller action: "does this resource belong to the current user's group?" This has a fatal flaw: **you will forget one**. As the application grows, new endpoints are added, checks are copy-pasted, inconsistencies accumulate.

The correct approach is to enforce isolation at the **data layer**, so it is structurally impossible to retrieve out-of-scope data — not just accidentally missing a check.

Ash policies implement this via `Ash.Policy`. A policy is a declarative rule attached to a resource that determines whether an action is permitted. Policies run before the data layer — they filter queries and reject mutations before any SQL is generated.

```elixir
policies do
  policy action_type(:read) do
    authorize_if expr(group_id == ^actor(:group_id))
  end
end
```

This single declaration makes it impossible to read a character outside the current group, regardless of how many new read actions you add in the future.

### 2.3 Access control models: ACL, RBAC, ABAC

Understanding where Ash policies fit in the broader landscape:

- **Access Control Lists (ACL):** Per-resource permission entries. "User X can read Resource Y." Simple but does not scale — O(users × resources) entries.
- **Role-Based Access Control (RBAC):** Permissions attached to roles, roles attached to users. "Admins can delete characters." Scales well, used in most applications.
- **Attribute-Based Access Control (ABAC):** Policies express conditions over attributes of the actor, the resource, and the environment. "A player can edit their own character, in their own group, during an active session." Most expressive, used in complex systems.

Ash policies are an ABAC system. The `expr/1` macro allows you to write conditions over resource attributes (`group_id`), actor attributes (`actor(:group_id)`), and context. This is more powerful than simple RBAC and appropriate for a game with complex ownership semantics.

### 2.4 The Elixir actor model and `Ash.Policy.Actor`

In Ash, the **actor** is the entity performing an action — typically a `Player`. You pass the actor explicitly:

```elixir
MyApp.Game.Character
|> Ash.Query.new()
|> Ash.read!(actor: current_player)
```

Ash passes the actor to all policy checks automatically. This is different from thread-local "current user" patterns (like Rails's `current_user` in before-filters), where the actor is implicit and can be accidentally omitted. In Ash, omitting the actor fails explicitly unless you configure the resource to allow unauthenticated access.

This design is a direct consequence of Elixir's process model: processes are isolated, there is no shared global state, so global "current user" state is impossible. Making the actor explicit is the correct design.

---

## Part 2: Reading

**Primary (required):**
- [Ash Framework: Policies](https://ash-hq.org/docs/guides/ash/latest/topics/policies) — Read the full policies guide. Pay attention to `authorize_if`, `forbid_if`, `actor`, and `expr/1`.
- [Ash Framework: Multitenancy](https://ash-hq.org/docs/guides/ash/latest/topics/multitenancy) — Understand the attribute-based multitenancy approach.
- [AshSqlite: Multitenancy](https://ash-hq.org/docs/guides/ash_sqlite/latest/topics/multitenancy) — How this maps to the data layer.

**Secondary (recommended):**
- Ferraiolo, D., Sandhu, R., et al. "Proposed NIST Standard for Role-Based Access Control." *ACM Transactions on Information and System Security*, 2001. — The canonical RBAC paper; understanding RBAC makes ABAC more meaningful.
- [OWASP: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — The most common web application vulnerability. Understand what you are preventing.

---

## Part 3: Assignment

### Goal
Make each campaign its own universe. Cross-group data access must be structurally impossible.

### Acceptance criteria

- [ ] All resources with campaign-specific data have a `group_id` attribute
- [ ] Ash policies enforce group scoping on `:read`, `:create`, `:update`, `:destroy` for `Character`
- [ ] A player cannot read characters from a group they do not belong to — verified by a test
- [ ] Policy bypass (omitting actor) is tested and confirmed to fail or return empty results
- [ ] At least one `Ash.Policy` uses `authorize_if expr(...)` with an attribute check, not just `actor_present()`

### Testing requirements

Write at least these three tests using `ExUnit`:

```elixir
test "player can read their own group's characters"
test "player cannot read another group's characters"
test "unauthenticated request returns no characters"
```

### Fun challenge 🎲

Try to break your own system. Write code that deliberately attempts a cross-group read — passing a valid actor who belongs to a different group. Then write a test that asserts this attack fails. Commit both the attack attempt and the test. Understanding how your system breaks is more valuable than assuming it doesn't.

---

---

# Assignment 3 — "The Party Gathers"

## Part 1: Lecture

### 3.1 The problem with polling

The naive approach to real-time UI is polling: every N seconds, the client asks the server "has anything changed?" This works but is wasteful — most polls return nothing, and latency is bounded by the poll interval, not by when events actually happen.

The correct approach is **push-based notification**: the server tells clients when something changes. HTTP does not natively support this (it is a request-response protocol), so we need additional mechanisms.

Three approaches in increasing sophistication:
1. **Short polling** — client polls on a timer. Simple. High latency, wasteful.
2. **Long polling** — client sends a request; server holds it open until there is news. Better latency, but complex server-side state.
3. **WebSockets** — persistent bidirectional connection. Efficient, low latency, the right tool for real-time UI.

Phoenix LiveView uses WebSockets. When a user loads a LiveView page, a WebSocket connection is established. The LiveView process runs on the server. When state changes, the server computes a diff and pushes only the changed HTML to the client. This is called **server-rendered real-time UI** — the browser is a thin rendering layer, not an application runtime.

### 3.2 PubSub: the publish-subscribe pattern

PubSub is a messaging pattern where **publishers** emit events to named topics, and **subscribers** receive those events, without publishers knowing who the subscribers are. This decoupling is essential in distributed systems.

In Phoenix:
- `Phoenix.PubSub` is the broker
- You subscribe to a topic: `Phoenix.PubSub.subscribe(MyApp.PubSub, "group:42")`
- You publish to a topic: `Phoenix.PubSub.broadcast(MyApp.PubSub, "group:42", {:player_joined, player})`
- Every subscribed process receives the message in its mailbox

Critically, in a LiveView, subscriptions are held by the **LiveView process**. When a broadcast arrives, it is delivered as an Elixir message, handled by `handle_info/2`. This is not a callback framework — it is the Elixir actor model applied to UI.

### 3.3 The Elixir actor model

Elixir runs on the BEAM virtual machine, which implements the **actor model** of concurrency (originally from Hewitt, 1973). In this model:
- Everything is a **process** (not an OS thread — BEAM processes are lightweight, you can run millions)
- Processes communicate only by **message passing** — no shared memory
- Each process has a **mailbox** and processes messages sequentially
- Processes can **monitor** each other and receive notifications when one crashes

This is why Phoenix LiveView is so elegant: each connected user gets their own isolated LiveView process with its own state. Broadcasting to a PubSub topic is simply sending messages to those processes. No locks, no shared state, no race conditions between users.

The guarantee that matters here: **a LiveView process handles one message at a time**. So `handle_info/2`, `handle_event/3`, and `handle_params/3` never run concurrently within a single LiveView. This eliminates an entire class of concurrency bugs that plague thread-based frameworks.

### 3.4 Phoenix.Presence

`Phoenix.Presence` builds on top of PubSub to track which processes (users) are currently connected to a topic. It is a CRDT-based (Conflict-free Replicated Data Type) distributed presence system — designed to work correctly across multiple nodes in a cluster, even when nodes partition.

For this assignment, Presence answers: "who is currently in this lobby?" It handles the edge cases — duplicate join events, network disconnections, process crashes — that are surprisingly complex to get right manually.

### 3.5 State synchronisation vs. re-fetching

Two strategies for keeping client state current after an event:

- **Re-fetch:** when something changes, discard all client state and re-fetch from the server. Simple, always correct, but potentially expensive.
- **Incremental sync:** send only the diff. More efficient, but requires careful state management to avoid divergence.

LiveView uses incremental sync at the HTML level (morphdom-style DOM patching), but at the application level, it is often cleaner to re-assign the full `assigns` and let LiveView handle the diff. For a lobby of 10 players, re-fetching the full player list on every join/leave event is perfectly reasonable — do not prematurely optimise.

---

## Part 2: Reading

**Primary (required):**
- [Phoenix LiveView: Getting Started](https://hexdocs.pm/phoenix_live_view/welcome.html) — The full getting started guide.
- [Phoenix LiveView: `handle_info/2`](https://hexdocs.pm/phoenix_live_view/Phoenix.LiveView.html#c:handle_info/2) — How LiveView handles PubSub messages.
- [Phoenix.PubSub documentation](https://hexdocs.pm/phoenix_pubsub/Phoenix.PubSub.html)
- [Phoenix.Presence documentation](https://hexdocs.pm/phoenix/Phoenix.Presence.html)

**Secondary (recommended):**
- Hewitt, C., Bishop, P., Steiger, R. "A Universal Modular ACTOR Formalism for Artificial Intelligence." *IJCAI*, 1973. — The original actor model paper. Short and readable.
- [Chris McCord: "Phoenix LiveView — Interactive, Real-Time Apps" (ElixirConf 2019)](https://www.youtube.com/watch?v=8xJzHq8ru0M) — LiveView's author explains the architecture.
- Armstrong, Joe. *Programming Erlang*, Chapter 8: "Concurrent Programming." — The foundation LiveView is built on.

---

## Part 3: Assignment

### Goal
Players can see each other join and leave the lobby in real time without refreshing the page.

### Acceptance criteria

- [ ] A `LobbyLive` LiveView exists at `/groups/:id/lobby`
- [ ] The page subscribes to `"group:#{group_id}"` on mount via `Phoenix.PubSub`
- [ ] When any player navigates to the lobby, all other players see them appear within 1 second — no refresh required
- [ ] Phoenix.Presence tracks connected players; when a tab closes, the player disappears from other tabs
- [ ] The lobby displays each player's character name and class
- [ ] `handle_info/2` is used to receive PubSub events and update assigns

### Suggested PubSub structure

```elixir
# On mount
Phoenix.PubSub.subscribe(MyApp.PubSub, "group:#{group_id}")
Phoenix.Presence.track(self(), "group:#{group_id}", player.id, %{
  character_name: character.name,
  character_class: character.class
})

# handle_info
def handle_info(%Phoenix.Socket.Broadcast{event: "presence_diff", payload: diff}, socket) do
  presences = Phoenix.Presence.list("group:#{socket.assigns.group_id}")
  {:noreply, assign(socket, :players, presences)}
end
```

### Fun challenge 🎲

Open the lobby in 3–5 browser tabs, each with a different player (you can use different incognito windows or browsers). Watch the party assemble in real time. Then kill one tab — observe the others react. This is the core of the entire system working correctly for the first time.

---

---

# Assignment 4 — "Fate Rolls the Dice"

## Part 1: Lecture

### 4.1 Determinism vs. randomness in game systems

A deterministic system produces the same output from the same input, every time. Randomness introduces non-determinism — the output depends on factors outside the input. Game systems use randomness deliberately (dice rolls create tension and fairness), but implementing randomness correctly in a distributed system requires care.

The key question: **where does randomness get resolved?**

If randomness is resolved on the client (browser), clients can cheat by re-rolling until they get a good result. If it is resolved on the server but the result is not persisted before it is used, a crash during processing can cause the same roll to be resolved differently on retry. The correct approach:

1. Roll the dice on the server (trust boundary)
2. Persist the result immediately (durability)
3. Use the persisted result for all downstream logic (idempotency)

This means `DiceRoll` is an entity, not a transient value. It has an ID, a timestamp, and a result that can be looked up later.

### 4.2 Where business logic belongs in Ash

Ash provides several places to put logic. Understanding which to use matters:

- **`Ash.Calculation`** — Derived values computed from resource attributes. Read-only, no side effects. Use for: `full_name = first_name <> " " <> last_name`, `initiative_modifier = (dexterity - 10) / 2`.
- **Custom actions** — Actions with `run/2` callbacks for non-standard operations. Use for: rolling dice (has side effects — writes to DB), resolving a combat round.
- **`Ash.Reactor`** — A saga/workflow engine for multi-step operations with compensation. Use for: complex multi-resource transactions that need rollback logic. You will use this in later assignments.
- **Plain Elixir modules** — Pure business logic with no Ash dependency. Use for: the `DungeonMasterClient`, mathematical calculations, pure functions with no side effects.

The anti-pattern to avoid: putting logic in LiveView event handlers. LiveView handles UI events — it should call Ash actions, not contain business logic directly.

### 4.3 Initiative in D&D: the domain model

D&D 5e initiative works as follows: at the start of combat, each participant rolls a d20 (twenty-sided die) and adds their Dexterity modifier. The result determines turn order for the entire combat. Ties can be broken by modifier, then by a secondary roll.

This gives us the domain concepts:
- `CombatRound` — a single round of combat, with an ordered list of participants
- `InitiativeRoll` — a specific roll by a specific character, with a raw result and a modifier-adjusted total
- `TurnOrder` — the sorted sequence of participants for a given round

### 4.4 Pure functions and side effects in Elixir

Elixir encourages a style where most functions are pure (no side effects) and side effects are pushed to the edges of the system. A **pure function** takes inputs and returns outputs without modifying external state — it is referentially transparent, meaning you can replace the function call with its return value without changing program behavior.

Side effects (database writes, sending emails, calling external APIs) are not bad — they are necessary. The discipline is: **isolate them, name them, and make them explicit**. In Ash terms: side effects live in actions, not in calculations or in LiveView handlers.

For dice rolling:
```elixir
# Pure — no side effects, easily testable
def roll(sides), do: :rand.uniform(sides)
def apply_modifier(roll, modifier), do: roll + modifier

# Effectful — persists the result (lives in an Ash action, not inline)
def record_roll(character_id, result, modifier) do
  InitiativeRoll
  |> Ash.Changeset.for_create(:create, %{
    character_id: character_id,
    raw_result: result,
    total: result + modifier
  })
  |> Ash.create!()
end
```

### 4.5 State machines

A combat round progresses through states: `waiting_for_players → rolling → active → complete`. This is a **finite state machine (FSM)** — a classic CS model consisting of states, transitions, and guards.

In Elixir, state machines are often implemented with `gen_statem` (OTP's FSM behaviour) or with simple pattern matching on a state field. For this assignment, a simple `:status` attribute on `CombatRound` with explicit transition actions in Ash is sufficient.

The discipline state machines enforce: **you cannot transition to an invalid state**. An `active` round cannot become `rolling` again. This prevents a class of bugs where the system ends up in an impossible state because multiple concurrent events race to update the same record.

---

## Part 2: Reading

**Primary (required):**
- [Ash Framework: Custom Actions](https://ash-hq.org/docs/guides/ash/latest/topics/actions#custom-actions) — Understand `run/2` and when to use manual actions.
- [Ash Framework: Calculations](https://ash-hq.org/docs/guides/ash/latest/topics/calculations) — Derived attributes.
- [Phoenix LiveView: `handle_event/3`](https://hexdocs.pm/phoenix_live_view/Phoenix.LiveView.html#c:handle_event/3) — Handling user interactions (the dice roll button).
- [Elixir: `:rand` module](https://www.erlang.org/doc/man/rand.html) — Pseudo-random number generation in BEAM.

**Secondary (recommended):**
- Manna, Z., Pnueli, A. *The Temporal Logic of Reactive and Concurrent Systems*, Chapter 1. — Formal treatment of state machines and temporal properties. Dense but foundational.
- [OTP Design Principles: gen_statem](https://www.erlang.org/doc/design_principles/statem.html) — Erlang's state machine behaviour.
- D&D 5e Basic Rules, "Combat" chapter — Know your domain.

---

## Part 3: Assignment

### Goal
A combat-ready initiative system. Players can roll for initiative; the system orders them and tracks round progression.

### Acceptance criteria

- [ ] `CombatRound` resource with `status` (`:waiting | :rolling | :active | :complete`), `group_id`, `scene_description`
- [ ] `InitiativeRoll` resource with `character_id`, `round_id`, `raw_result`, `dex_modifier`, `total`
- [ ] Rolling initiative is a **custom Ash action**, not inline LiveView logic
- [ ] Turn order is computed correctly (sorted by `total` descending; ties broken by `dex_modifier`)
- [ ] Round `status` transitions are enforced — you cannot roll twice in the same round
- [ ] `InitiativeLive` LiveView shows current turn order updating in real time via PubSub

### Business logic constraint

The dice roll must happen server-side. The client sends a "roll initiative" event; the server rolls, persists, and broadcasts the result.

### Fun challenge 🎲

Add an animated dice to the LiveView — when a player rolls, show a CSS animation of a spinning d20 before revealing the result. It is a requirement, not optional. The animation should take approximately 1.5 seconds and then snap to the rolled number. This is your first encounter with managing temporary UI state in LiveView (`assign(socket, :rolling, true)`).

---

---

# Assignment 5 — "The Silence Before Action"

## Part 1: Lecture

### 5.1 Barrier synchronisation

A **barrier** is a synchronisation primitive where a group of concurrent processes all must reach a certain point before any of them can proceed. Named after physical barriers: no one passes until everyone has arrived.

Barriers appear throughout distributed systems:
- **MapReduce:** the reduce phase cannot begin until all map tasks complete
- **Distributed consensus:** a proposal is accepted only when a quorum of nodes agree
- **Batch processing:** a report is generated only when all data for the period has been received
- **Your game:** a round cannot be resolved until all players have declared their action

The challenge with barriers in distributed systems is **partial failure**: what happens if one process never arrives? You need a timeout or an override mechanism — otherwise the system deadlocks.

### 5.2 The simultaneous declaration problem

In the dungeon master game, all players should declare their actions for a round simultaneously (no one can wait to see what others do). This is not just a game mechanic — it prevents a class of strategic behaviour (waiting for others to commit) and simplifies the LLM resolution prompt (all actions are available at once).

Implementing simultaneous declaration requires:
1. A way to record that a player has declared (persisted in DB)
2. A way to detect when all players have declared (aggregate check)
3. A trigger that fires when the condition is met (either automatic or admin-initiated)
4. A locking mechanism to prevent double-declaration

This is a classic problem in **distributed coordination**. Even with a single database, multiple concurrent requests (from multiple browser tabs or users) can create race conditions when checking "have all players declared?"

### 5.3 Race conditions in aggregate checks

Consider the check: "if count of declarations for this round equals count of players in this group, resolve the round."

Now consider two players submitting their declarations at almost exactly the same time:

```
T1: Player A writes declaration. Count = 1. 1 ≠ 2. No resolution.
T2: Player B writes declaration. Count = 2. 2 = 2. Trigger resolution.
T3: Player A's request also reads count = 2. Triggers resolution again.
```

This is a **TOCTOU (Time-of-Check to Time-of-Use)** race condition. The check and the action are not atomic.

Solutions:
- **Database-level locking:** use `SELECT ... FOR UPDATE` to serialise the check-and-act. SQLite uses a simpler model — WAL mode with serialised writers — which prevents this naturally for single-file workloads.
- **Idempotent resolution:** the resolution action checks again inside a transaction and no-ops if resolution has already begun. You will implement this in Assignment 9.
- **Admin override:** a simpler escape valve — the DM can manually force progression if a player disconnects.

### 5.4 Elixir's message-passing model as a coordination tool

In Elixir, processes communicate by message passing, not shared memory. This means you cannot have a shared counter that all processes increment — you need a **coordinator process** that owns the state.

The pattern is: create a `GenServer` process that tracks declaration state. Players send messages to this process. The process updates its state atomically (single-process, no races) and broadcasts when the barrier is reached.

For this course, you will use the database as the coordination point (simpler, persistent across restarts) rather than an in-memory GenServer. Both are valid; the database approach trades latency for durability and simplicity.

### 5.5 The Ash Reactor: sagas and workflows

`Ash.Reactor` is Ash's workflow engine, implementing the **saga pattern** from distributed systems. A saga is a sequence of steps where each step can succeed or fail, and each step has a compensating action if it needs to be rolled back.

You do not need Reactor for this assignment, but understanding the concept is important for later. The problem Reactor solves: "I need to create a `CombatRound`, send a PubSub notification, and update a `Scene` — if any step fails, I need to undo the previous steps." Without sagas, partial failures leave the system in inconsistent states.

---

## Part 2: Reading

**Primary (required):**
- [Ash Framework: Actions — Generic Actions](https://ash-hq.org/docs/guides/ash/latest/topics/actions#generic-actions) — For the "check if all declared" logic.
- [Ash Framework: Aggregates](https://ash-hq.org/docs/guides/ash/latest/topics/aggregates) — Counting declarations within Ash.
- [Elixir: GenServer](https://hexdocs.pm/elixir/GenServer.html) — Read the full guide even if you use DB coordination. Understanding GenServer is essential for the course.
- [LiveView: Forms and Events](https://hexdocs.pm/phoenix_live_view/form-bindings.html) — Players submit their action declarations via forms.

**Secondary (recommended):**
- Lamport, L. "Time, Clocks, and the Ordering of Events in a Distributed System." *Communications of the ACM*, 1978. — Foundational paper on distributed coordination. The question "who declared first?" is a Lamport clock question.
- Garcia-Molina, H., Salem, K. "Sagas." *ACM SIGMOD*, 1987. — The original saga paper. Directly relevant to Ash.Reactor.
- [Kleppmann, Martin. *Designing Data-Intensive Applications*, Chapter 7: "Transactions."](https://dataintensive.net/) — The best modern treatment of ACID, isolation levels, and race conditions.

---

## Part 3: Assignment

### Goal
Players declare their actions simultaneously. The round waits for all declarations before proceeding — or the DM overrides.

### Acceptance criteria

- [ ] `ActionDeclaration` resource with `character_id`, `round_id`, `action_text`, `declared_at`
- [ ] A player can only declare once per round — a second declaration returns an error
- [ ] A LiveView shows, per player: "declared" or "waiting" status (updates in real time)
- [ ] Round automatically transitions to `ready_to_resolve` when all active players have declared
- [ ] DM has an "override — resolve now" button that works even if not all players have declared
- [ ] The barrier check is performed server-side in an Ash action, not in LiveView logic

### Key design constraint

The check "have all players declared?" must happen **inside the Ash action that creates the `ActionDeclaration`**, not in the LiveView handler. This prevents the TOCTOU race condition described above.

### Fun challenge 🎲

Open 3 browser tabs as 3 different players. Watch the "waiting" indicators for each player. Submit declarations from each tab one by one and watch the others update in real time. On the last declaration, watch the round state flip to `ready_to_resolve`. Then open a fourth tab as the DM and use the override button — observe that it works even with only 1 of 3 declarations submitted.

---

---

# Assignment 6 — "The Dungeon Master Speaks"

## Part 1: Lecture

### 6.1 System boundaries and the ports-and-adapters architecture

A **system boundary** separates your application from the external world — databases, third-party APIs, file systems, time. The critical discipline is: **your core domain logic must not depend directly on external systems**. Instead, you define interfaces (ports) that describe what you need, and adapters that implement those interfaces for specific external systems.

This architecture (also called "Hexagonal Architecture" by Alistair Cockburn, or "Clean Architecture" by Robert Martin) has a practical consequence: you can swap out the LLM provider, change the API, or replace it with a mock in tests — without changing your domain logic.

For the `DungeonMasterClient`:
```
Domain layer:
  GameRound.resolve(round, characters, declarations) -> narrative_result

Adapter (port):
  DungeonMasterClient.narrate(prompt) -> {:ok, narrative} | {:error, reason}

External system:
  Anthropic / OpenAI / Ollama API
```

The domain layer calls the port. The adapter calls the external system. The domain never imports an HTTP library.

### 6.2 Why the LLM must never write to the database directly

This is a hard architectural constraint, not a preference. The reasons are:

1. **Trust boundary:** an LLM is a probabilistic text generator. Its output is unstructured and unvalidated. Allowing it to write directly to your database means your data integrity is only as good as the LLM's adherence to a JSON schema — which is not guaranteed.
2. **Auditability:** every database write should be traceable to a specific Ash action with a specific actor. LLM writes bypass this audit trail.
3. **Validation:** Ash changesets validate data before it reaches the database. An LLM writing directly bypasses all validation, constraints, and policies.
4. **Testability:** if the LLM can write anything, your tests must mock the LLM perfectly to test persistence. Instead, your Ash actions should accept structured data that you derive from the LLM output.

The correct flow:
```
LLM returns text → your code parses/validates it → Ash action writes it
```
Never: `LLM writes to DB directly`.

### 6.3 Prompt engineering as a system design problem

Prompt engineering is often treated as a craft of clever wording. In a production system, it is an **interface design problem**: the prompt is the API contract between your system and the LLM. Like any API, it should be:
- **Typed:** specify the exact format of the output (JSON schema, XML tags, etc.)
- **Versioned:** changes to the prompt can break downstream parsing
- **Tested:** you should have test cases for edge cases in LLM output
- **Isolated:** the prompt construction logic lives in one module, not scattered

For the DM prompt, the context you send matters enormously:
- Scene description (where are we?)
- Character list with classes, levels, and relevant abilities
- Action declarations (what did each character attempt?)
- Previous narrative (what happened last round? — you will add this in Assignment 7)

The more structured and consistent your input, the more reliable and consistent the LLM output.

### 6.4 Error handling: the {:ok, result} | {:error, reason} pattern

Elixir uses tagged tuples for expected failures instead of exceptions. This is not just style — it is a type-level distinction between **expected failures** (LLM timeout, API rate limit, malformed response) and **unexpected failures** (programmer error, bug in your code).

```elixir
case DungeonMasterClient.narrate(prompt) do
  {:ok, narrative} -> # happy path
  {:error, :timeout} -> # expected: retry or degrade gracefully
  {:error, :rate_limited} -> # expected: backoff
  {:error, :malformed_response} -> # expected: log and return generic narrative
end
```

Exceptions (`raise`, `!` functions) are for bugs — things that should never happen in production. Using them for API failures mixes these categories and makes error handling harder.

### 6.5 Fallback and graceful degradation

What happens when the LLM is unavailable? Your system should **degrade gracefully** — return a simplified but correct result rather than fail entirely. For a dungeon master, a fallback might be:
- A template narrative: "The party attempted their actions. The result will be narrated shortly."
- A retry with exponential backoff
- A queued job to retry when the service recovers (you will explore this in Assignment 9)

The design question is: **what is the minimum viable behavior when this external dependency fails?** Answering this before you build forces you to think about resilience upfront.

---

## Part 2: Reading

**Primary (required):**
- [Req documentation](https://hexdocs.pm/req/readme.html) — The recommended Elixir HTTP client. Learn `Req.post!/2` and error handling.
- [Anthropic API documentation](https://docs.anthropic.com/en/api/messages) — The messages endpoint you will call.
- [Ash Framework: Generic Actions](https://ash-hq.org/docs/guides/ash/latest/topics/actions#generic-actions) — For the `resolve_round` action that orchestrates the LLM call.
- [Jason documentation](https://hexdocs.pm/jason/Jason.html) — JSON encoding/decoding for LLM prompts and responses.

**Secondary (recommended):**
- Cockburn, A. "Hexagonal Architecture." 2005. [alistair.cockburn.us/hexagonal-architecture](https://alistair.cockburn.us/hexagonal-architecture/) — The original ports-and-adapters paper.
- Martin, R.C. *Clean Architecture*, Chapter 5: "Object-Oriented Programming" and Chapter 22: "The Clean Architecture." — Dependency inversion applied to system design.
- [Building LLM-Powered Applications — Patterns and Pitfalls](https://eugeneyan.com/writing/llm-patterns/) — Practical patterns for LLM integration in production systems.

---

## Part 3: Assignment

### Goal
The LLM resolves a round, producing a narrative result that is persisted and displayed to players.

### Acceptance criteria

- [ ] `DungeonMasterClient` module exists in `lib/my_app/ai/` — it has no Ash dependency
- [ ] `DungeonMasterClient.narrate/1` takes a structured prompt map and returns `{:ok, text} | {:error, reason}`
- [ ] A `resolve_round` Ash generic action on `CombatRound` orchestrates: fetch declarations → build prompt → call client → persist result
- [ ] The LLM output is stored in a `narrative` field on `CombatRound` or a separate `RoundResult` resource
- [ ] The LLM never writes to the database — all writes go through Ash actions
- [ ] Players see the narrative appear on their screen in real time via PubSub when the round resolves
- [ ] Failures from the LLM client are handled gracefully — a failed API call returns a fallback message, not a 500 error

### Prompt structure to implement

Your prompt to the LLM should include:
```
You are the dungeon master for a D&D campaign. Resolve the following round of combat.

Scene: {scene_description}

Characters:
{for each character: name, class, level, current HP}

Actions declared this round:
{for each declaration: character name — action text}

Narrate the result of this round in 2-4 sentences. Be dramatic. Address each character's action.
```

### Fun challenge 🎲

Run a full round for the first time: enter your character in the lobby, roll initiative, declare an action, and watch the DM narrate the result. This is the first time your character has a story. Write down what the LLM narrated — keep it for your final retrospective.

---

---

# Assignment 7 — "Memory of the World"

## Part 1: Lecture

### 7.1 State vs. event-sourced systems

There are two fundamental strategies for persisting system history:

**State-based persistence** (what most systems do): you store the current state of each entity. When something changes, you overwrite the old state. History is implicit — you can only know what happened if you designed audit logging explicitly.

**Event-sourced persistence**: you store every event that has ever occurred. The current state is derived by replaying events. History is explicit — you can reconstruct any past state. The downside: more complex, higher storage cost, replaying events is O(n) in history length.

Most applications use state-based persistence with an **event log** as a companion: the primary data is mutable state (fast to read, easy to query), and an append-only log records what happened (auditable, replayable, the foundation of analytics).

For your dungeon master, this translates to:
- `Scene` — current state (mutable, represents "where we are now")
- `GameLogEntry` — append-only log (every round result, every significant event)

This is not full event sourcing, but it gives you the key benefit: a scrollable history of the campaign.

### 7.2 Append-only log patterns

An append-only log has these properties:
- **No updates, no deletes** — ever. Entries are immutable.
- **Ordered** — entries have a sequence number or timestamp
- **Typed** — each entry has an `event_type` that describes what happened
- **Payload** — structured data describing the event (often stored as JSON)

In Ash, you enforce append-only by: defining only a `:create` action (no `:update` or `:destroy`), and using policies to prevent all modifications.

```elixir
actions do
  create :log do
    accept [:event_type, :payload, :round_id, :group_id]
  end
  # No :update or :destroy — intentional
  defaults [:read]
end

policies do
  policy action_type(:destroy), do: forbid_always()
  policy action_type(:update),  do: forbid_always()
end
```

### 7.3 NPC tracking across scenes

Non-player characters (NPCs) present an interesting design challenge: they persist across rounds and scenes, they have state (HP, disposition, location), and they may appear in multiple scenes.

This is an entity with an identity. The key question: **when does an NPC "change" vs. when do we create a new event about them?**

Recommended model:
- `NPC` resource — current state (name, description, HP, disposition, scene_id)
- NPC changes are written via Ash update actions
- Each significant NPC event is also written to `GameLogEntry`

This gives you both queryable current state and a historical log.

### 7.4 SQLite as a lightweight event store

An event store is a specialised database optimised for append-only writes and sequential reads. Systems like EventStoreDB exist for this purpose. For your use case, SQLite with WAL mode is entirely adequate because:

- WAL mode makes appends fast (no table locking for readers during writes)
- You have a small number of concurrent writers (it's a game, not a bank)
- SQLite's file format is durable and portable
- You can read the log file directly for debugging

The canonical performance configuration for SQLite as an event log:
```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA temp_store = MEMORY;
PRAGMA mmap_size = 134217728; -- 128MB memory-mapped I/O
```

### 7.5 Querying history: pagination and cursors

Event logs grow without bound. Displaying "the last 20 events" requires pagination. There are two strategies:

**Offset pagination:** `SELECT ... LIMIT 20 OFFSET 40`. Simple, but unreliable: if new events are inserted between page loads, events shift and you may see duplicates or skip entries.

**Cursor pagination:** `SELECT ... WHERE id > :last_seen_id LIMIT 20`. Stable: cursors point to a specific row, new inserts don't affect past pages. Preferable for append-only logs.

Ash supports both via `Ash.Query.limit/2`, `Ash.Query.offset/2`, and `Ash.Query.filter/2`. Implement cursor-based pagination for the game log.

---

## Part 2: Reading

**Primary (required):**
- [Ash Framework: Relationships](https://ash-hq.org/docs/guides/ash/latest/topics/relationships) — `has_many` between `CombatRound` and `GameLogEntry`.
- [Ash Framework: Querying](https://ash-hq.org/docs/guides/ash/latest/topics/querying) — Sorting, filtering, limiting, and pagination.
- [AshSqlite: Data Layer Configuration](https://ash-hq.org/docs/guides/ash_sqlite/latest/topics/data-layer) — Custom SQLite pragmas.
- [Phoenix LiveView: Streams](https://hexdocs.pm/phoenix_live_view/Phoenix.LiveView.html#stream/4) — For efficiently rendering growing lists without re-rendering the entire list.

**Secondary (recommended):**
- Kleppmann, M. *Designing Data-Intensive Applications*, Chapter 11: "Stream Processing." — Event logs as the foundation of data architectures.
- [Greg Young: "CQRS and Event Sourcing"](https://cqrs.files.wordpress.com/2010/11/cqrs_documents.pdf) — The canonical introduction to event sourcing. Read sections 1–4.
- [SQLite Performance Tuning](https://phiresky.github.io/blog/2020/sqlite-performance-tuning/) — Practical performance settings for SQLite.

---

## Part 3: Assignment

### Goal
The world persists. Players can scroll back through the history of their campaign.

### Acceptance criteria

- [ ] `Scene` resource with `title`, `description`, `group_id`, `current` (boolean), `image_url` (nullable)
- [ ] `GameLogEntry` resource — append-only, with `event_type`, `payload` (JSON), `round_id`, `group_id`, `inserted_at`
- [ ] `NPC` resource with `name`, `description`, `hp`, `max_hp`, `disposition`, `scene_id`, `group_id`
- [ ] After each round resolves, a `GameLogEntry` is created automatically
- [ ] A "campaign log" LiveView displays entries in reverse-chronological order with cursor pagination
- [ ] `GameLogEntry` has no update or destroy actions — enforced by both the resource definition and a policy test
- [ ] LiveView uses `Phoenix.LiveView.stream/4` for the log list (not a full re-render on each new entry)

### Fun challenge 🎲

Play three rounds. Then open the game log and scroll through your adventure. You now have a persistent history of a game you played. Add a "summarise this session" button that sends the last N log entries to the LLM and asks for a one-paragraph session summary. This is a preview of Assignment 8 — the world is beginning to remember itself.

---

---

# Assignment 8 — "The Illusion of Life"

## Part 1: Lecture

### 8.1 Cost-aware architecture

External API calls that generate images cost money per call. Unlike database queries (cheap, fast, idempotent) or LLM narration (necessary, one per round), image generation is:
- **Expensive** — orders of magnitude more expensive than text generation
- **Slow** — seconds, not milliseconds
- **Idempotent** — the same scene should produce the same (or equivalent) image

Cost-aware architecture asks: **when is it necessary to call this API, and when can we reuse a previous result?**

The answer for your dungeon master:
- **Scene images:** generate once when the scene is first described, regenerate only if the scene description changes
- **NPC images:** generate once when the NPC is first created, never regenerate
- **Round result images:** generate at most once per round (you may choose not to implement this)

This is not premature optimisation — it is basic engineering judgment about resource usage.

### 8.2 Caching strategies

A **cache** stores the result of an expensive computation so it can be reused. For image generation:

**Application-level caching** (what you will implement): store the `image_url` on the resource itself. If `image_url` is present and the scene hasn't changed, don't regenerate.

**Cache invalidation** — one of the two hardest problems in computer science (the other being naming things and off-by-one errors). When does a scene image become stale? When the `description` field changes. You can detect this with a hash: store `image_prompt_hash = hash(description)` alongside `image_url`. If the current hash doesn't match, the image is stale.

```elixir
def scene_needs_image?(scene) do
  current_hash = :crypto.hash(:sha256, scene.description) |> Base.encode16()
  is_nil(scene.image_url) or scene.image_prompt_hash != current_hash
end
```

### 8.3 Idempotency

An operation is **idempotent** if applying it multiple times has the same effect as applying it once. `GET /scenes/42` is idempotent. `POST /generate-image` should be made idempotent by checking preconditions before calling the API.

The idempotency pattern:
1. Check if the result already exists
2. If yes, return it
3. If no, generate it, store it, return it

This check-and-generate must happen **inside a transaction** (or with appropriate locking) to prevent two concurrent requests both deciding "no image exists" and generating two images. In SQLite with WAL mode, this is handled by serialising write transactions.

### 8.4 Async image generation

Image generation is slow (2–10 seconds). Blocking the LiveView process while waiting for an image degrades the user experience. The pattern:

1. The LiveView renders immediately with a placeholder
2. A background task (Elixir `Task.async`) calls the image generation API
3. When the task completes, it sends a message to the LiveView process
4. The LiveView handles the message and updates the image

```elixir
def handle_event("generate_scene_image", _, socket) do
  scene = socket.assigns.scene
  pid = self()
  Task.async(fn ->
    url = ImageClient.generate(scene.description)
    send(pid, {:image_ready, url})
  end)
  {:noreply, assign(socket, :image_loading, true)}
end

def handle_info({:image_ready, url}, socket) do
  # persist and update assigns
  {:noreply, assign(socket, :image_loading, false, :image_url, url)}
end
```

### 8.5 Storing binary assets

You should not store image data (binary blobs) in SQLite. The reasons:
- Binary data inflates database size and makes backups unwieldy
- SQLite is not optimised for large blob storage
- HTTP caching and CDN delivery work on URLs, not DB blobs

The correct approach: store images externally (object storage, or locally on disk during development) and store the URL or file path in SQLite. For development, storing images in `priv/static/images/generated/` is acceptable. For production, you would use an object storage service.

---

## Part 2: Reading

**Primary (required):**
- [Elixir Task documentation](https://hexdocs.pm/elixir/Task.html) — Async operations in Elixir. Pay attention to `Task.async/1` and `Task.Supervisor`.
- [Phoenix LiveView: handle_info/2 with async tasks](https://hexdocs.pm/phoenix_live_view/Phoenix.LiveView.html#c:handle_info/2) — Handling task results.
- [Ash Framework: Updating resources](https://ash-hq.org/docs/guides/ash/latest/topics/actions#update-actions) — For writing `image_url` back to `Scene`.
- Stability AI / OpenAI image generation API docs — Choose your provider and read their docs.

**Secondary (recommended):**
- Vander Hoeven, B. "Caching Strategies and How to Choose the Right One." *freeCodeCamp*, 2019. — Practical overview of caching patterns.
- [Kleppmann, DDIA, Chapter 5: "Replication"](https://dataintensive.net/) — Section on "Reading Your Own Writes" is directly relevant to the write-then-read pattern after image generation.
- [SQLite BLOB documentation](https://www.sqlite.org/datatype3.html) — Understanding SQLite storage classes; confirms why BLOBs in SQLite are problematic at scale.

---

## Part 3: Assignment

### Goal
The world becomes visual. Scenes and NPCs have AI-generated images, generated lazily and cached permanently.

### Acceptance criteria

- [ ] `Scene` resource has `image_url` (nullable string) and `image_prompt_hash` (string)
- [ ] `NPC` resource has `image_url` (nullable string)
- [ ] `ImageClient` module exists in `lib/my_app/ai/` — no Ash dependency, takes a text prompt, returns `{:ok, url} | {:error, reason}`
- [ ] Scene images are generated asynchronously — the LiveView shows a loading state, then updates when ready
- [ ] Scene images are regenerated only when the scene description changes (hash check)
- [ ] NPC images are generated once and never regenerated
- [ ] Image generation is triggered by a user action (button click or automatic on first view), not unconditionally on page load
- [ ] The ImageClient is mockable in tests — image generation must not run in the test suite by default

### Fun challenge 🎲

Generate a scene image for your current campaign scene. Then modify the scene description and trigger regeneration. Observe the hash check correctly identifying the scene as stale. Write a test that asserts the image is not regenerated when the description hasn't changed — this test must pass without calling the external API.

---

---

# Assignment 9 — "Time, Failure, and Reality"

## Part 1: Lecture

### 9.1 The distributed systems fallacies

In 1994, Peter Deutsch documented the "Eight Fallacies of Distributed Computing" — assumptions developers make that are false in real distributed systems:

1. The network is reliable
2. Latency is zero
3. Bandwidth is infinite
4. The network is secure
5. Topology doesn't change
6. There is one administrator
7. Transport cost is zero
8. The network is homogeneous

Even in a simple web application, fallacies 1 and 2 apply: your LLM API call will time out. Your browser will disconnect mid-request. A user will double-click a button. These are not edge cases — they are normal operating conditions.

Robust systems are designed for failure as the default, not the exception.

### 9.2 Idempotency keys

An **idempotency key** is a unique identifier for a specific operation. If the same operation is submitted twice with the same key, the second submission is a no-op that returns the result of the first.

This pattern solves the double-submission problem: a user double-clicks "Resolve Round," sending two requests. Without idempotency keys, the round is resolved twice (two LLM calls, two `GameLogEntry` rows). With idempotency keys, the second request detects the key is already used and returns the existing result.

Implementation in Ash:
```elixir
# In the create/update action
attribute :idempotency_key, :uuid, allow_nil?: false

# Enforce uniqueness
identities do
  identity :unique_idempotency_key, [:idempotency_key]
end

# In the action
create :resolve_round do
  argument :idempotency_key, :uuid, allow_nil?: false
  # If a row with this key exists, return it; otherwise create
  upsert? true
  upsert_identity :unique_idempotency_key
end
```

The client generates the idempotency key (a UUID) before sending the request and stores it locally. On retry, it sends the same key. This means the client must be stateful enough to store the key — a UUID generated in the LiveView's assigns is sufficient.

### 9.3 Handling LLM timeouts and retries

LLM APIs can take 5–30 seconds to respond. During this time:
- The user may navigate away (LiveView process terminates — what happens to the in-flight task?)
- The API may time out (what is the correct response? retry immediately? delay? give up?)
- The API may return an error (transient vs. permanent failure — treat them differently)

A **retry strategy** must distinguish:
- **Transient failures** (timeout, 429 rate limit, 503 service unavailable): retry with exponential backoff
- **Permanent failures** (400 bad request, 401 unauthorized, 422 invalid input): do not retry — fix the bug

Exponential backoff: wait `min(base_delay * 2^attempt, max_delay)` between retries, with jitter (random noise to prevent thundering herd when many clients retry simultaneously).

For this course, implement a simple manual retry: if the LLM call fails, store a `status: :pending` on the round and provide a "retry" button for the DM. A production system would use a job queue (Oban), which is out of scope but worth knowing exists.

### 9.4 Race conditions in LiveView

LiveView processes handle one message at a time, so events from a single user are serialised. But race conditions still exist between:
- Multiple users sending events concurrently to different LiveView processes that both write to the same resource
- A user's LiveView process and a background `Task` writing to the same resource

The key insight: **serialisation guarantees from LiveView do not extend to the database**. Two LiveView processes writing to the same `CombatRound` concurrently can still produce race conditions at the database level. You handle these with:
- Ash optimistic locking (`lock: :optimistic` in the resource)
- Database-level unique constraints (idempotency keys)
- Conditional updates (update only if status = expected_status)

### 9.5 Testing failure modes

The most valuable tests in a resilient system are not "does the happy path work" but "does it fail gracefully?"

Techniques for testing failure scenarios in Elixir:
- **`Process.sleep/1`** — simulate a slow external service by adding a delay in your mock
- **Mock modules with `Mox`** — define a behaviour for your `DungeonMasterClient`, create a test mock that returns `{:error, :timeout}`, inject it via application config
- **ExUnit's `assert_raise`** — verify that expected errors are raised and handled
- **Concurrent test processes** — spawn multiple processes that race to perform the same action, assert only one wins

```elixir
# Testing the double-click scenario
test "resolving a round twice returns the same result" do
  round = create_round_with_declarations()
  key = Ecto.UUID.generate()

  result1 = CombatRound.resolve!(round.id, idempotency_key: key)
  result2 = CombatRound.resolve!(round.id, idempotency_key: key)

  assert result1.id == result2.id
  assert result1.narrative == result2.narrative
end
```

---

## Part 2: Reading

**Primary (required):**
- [Mox documentation](https://hexdocs.pm/mox/Mox.html) — The standard Elixir mocking library. You will use it to mock the LLM and image clients.
- [Elixir Behaviours](https://elixir-lang.org/getting-started/typespecs-and-behaviours.html#behaviours) — Required for Mox-based mocking.
- [Ash Framework: Identities](https://ash-hq.org/docs/guides/ash/latest/topics/identities) — For implementing idempotency keys as unique identities.
- [ExUnit documentation](https://hexdocs.pm/ex_unit/ExUnit.html) — Concurrency in tests, `async: true`.

**Secondary (recommended):**
- Deutsch, P. "The Eight Fallacies of Distributed Computing." Sun Microsystems, 1994. — Short, essential reading.
- Nygard, M. *Release It!*, Chapters 4–5: "Stability Patterns." — Timeouts, circuit breakers, bulkheads. The engineering patterns underlying everything in this assignment.
- [Kleppmann, DDIA, Chapter 8: "The Trouble with Distributed Systems."](https://dataintensive.net/) — Faults, unreliable networks, unreliable clocks. The CS foundation for this assignment.
- [Oban documentation](https://hexdocs.pm/oban/Oban.html) — The production job queue you are not using (but should know about). Read the README.

---

## Part 3: Assignment

### Goal
The system handles real-world messiness: double-clicks, LLM timeouts, race conditions, and retries — without corrupting state.

### Acceptance criteria

- [ ] Round resolution uses an idempotency key — submitting twice returns the same result without calling the LLM twice
- [ ] `DungeonMasterClient` has a defined `behaviour` and is injected via application config (enabling Mox in tests)
- [ ] `ImageClient` has a defined `behaviour` and is injected via application config
- [ ] A test exists for the double-click scenario (same idempotency key, two calls, one LLM invocation)
- [ ] A test exists for LLM timeout — system returns a graceful fallback, does not raise a 500
- [ ] A test exists for a concurrent race condition — two processes attempt to resolve the same round, only one succeeds
- [ ] The DM UI shows a "retry" button when a round's LLM call has failed
- [ ] All tests pass without network calls — LLM and image APIs are fully mocked

### Defining the behaviour

```elixir
defmodule MyApp.AI.DungeonMasterBehaviour do
  @callback narrate(map()) :: {:ok, String.t()} | {:error, atom()}
end

defmodule MyApp.AI.DungeonMasterClient do
  @behaviour MyApp.AI.DungeonMasterBehaviour
  # real implementation
end

# In config/test.exs
config :my_app, :dungeon_master_client, MyApp.AI.MockDungeonMaster
# In config/config.exs
config :my_app, :dungeon_master_client, MyApp.AI.DungeonMasterClient
```

### Fun challenge 🎲

Simulate a slow LLM in your development environment: add `Process.sleep(8_000)` to the real client. Open the lobby, trigger round resolution, and watch the loading state hold for 8 seconds. Then simulate a double-click: click "resolve" twice in quick succession. Observe that only one LLM call fires. Then simulate a timeout: add `Process.sleep(30_000)` and set the HTTP timeout to 5 seconds — observe the graceful fallback. These experiments are the assignment.

---

---

# Assignment 10 — "The Final Session"

## Part 1: Lecture

### 10.1 System composition and emergent complexity

Each of the previous nine assignments solved a specific, bounded problem. Assignment 10 asks you to compose them into a complete system and observe the **emergent complexity** — the difficulty that arises not from any individual component, but from their interactions.

This is a fundamental phenomenon in systems engineering: components that work correctly in isolation can fail when combined. A classic example is the "two generals problem" (Lamport, 1978): two armies must coordinate an attack, but their messengers can be captured. Even with perfect individual strategies, coordination under unreliable communication is provably impossible without additional assumptions.

In your system, emergent failure modes might include:
- A PubSub broadcast that fires before a database write is committed — clients see state that then "disappears" on refresh
- An idempotency key generated before a LiveView process crashes — the key is lost, the next attempt uses a new key, the double-execution protection breaks
- A round resolving while a player is declaring an action — their declaration arrives after the round has closed

### 10.2 Where architecture breaks: the seams

When a system under load fails, it fails at the **seams** — the boundaries between components. In your system, the seams are:
- LiveView ↔ Ash (event handlers calling actions — do they handle all error returns?)
- Ash ↔ SQLite (do migrations handle all expected schema states? what if a migration partially ran?)
- Ash ↔ DungeonMasterClient (is the boundary truly clean? does any LLM logic leak into Ash?)
- PubSub ↔ LiveView (can a broadcast arrive before the subscriber is ready? what happens to that message?)

Reviewing your code specifically at these seams — tracing a request from browser event to database write and back — reveals most of the latent bugs.

### 10.3 End-to-end testing strategy

Unit tests verify individual functions. Integration tests verify that components work together. **End-to-end (E2E) tests** verify that the entire system behaves correctly from the user's perspective — from button click to database write to rendered HTML.

In Phoenix, E2E tests use `Phoenix.ConnTest` and `Phoenix.LiveViewTest`. The challenge is test isolation: each test should start from a clean state, and tests should not interfere with each other (especially important for PubSub-based tests where broadcasts can bleed between test processes).

```elixir
test "full game loop: lobby → roll → declare → resolve", %{conn: conn} do
  # Create group and players
  group = create_group()
  player = create_player(group)
  character = create_character(player, group)

  # Navigate to lobby
  {:ok, view, _html} = live(conn, ~p"/groups/#{group.id}/lobby")
  assert has_element?(view, "[data-player-id='#{player.id}']")

  # Start combat round
  view |> element("button", "Start Round") |> render_click()
  assert has_element?(view, ".initiative-roller")

  # Roll initiative
  view |> element("button", "Roll Initiative") |> render_click()
  assert has_element?(view, "[data-initiative]")

  # Declare action
  view |> form("#declaration-form", declaration: %{action_text: "I cast fireball"})
       |> render_submit()
  assert has_element?(view, ".declared-badge")

  # Resolve (all declared)
  assert has_element?(view, ".narrative")
end
```

### 10.4 The retrospective: what you would design differently

The most valuable learning in this course does not come from building the system — it comes from looking back at what you built and asking: **where did my initial design not hold up?**

Common retrospective findings in projects like this:
- "I put too much logic in LiveView event handlers and it became untestable."
- "My PubSub topics were too coarse — I was broadcasting too much data to too many subscribers."
- "My Ash policies had gaps that I only discovered when writing tests."
- "The idempotency key approach worked for the round resolution but I didn't apply it to image generation, and I generated duplicate images."
- "I modelled `CombatRound` as a flat record and it became a blob of status fields. A proper state machine would have been cleaner."

Write this retrospective as a 500-word document. It is part of the submission. The quality of your retrospective demonstrates the depth of your understanding more than the code itself.

### 10.5 The real subject of this course

You have built a system that allows multiple humans to interact with shared state in real time, with eventual consistency guarantees on some operations, strict consistency on others, resilience to external service failure, and protection against data leakage between tenants.

The tools — Elixir, Phoenix, Ash, SQLite — are mature choices, but they are not the point. The point is that you have encountered and reasoned about:
- Concurrency and race conditions
- System boundaries and dependency inversion
- Failure modes and graceful degradation
- Distributed coordination (barriers, idempotency)
- Append-only logs vs. mutable state
- Cost-aware architecture

These problems exist in every non-trivial system. The next system you build — regardless of language or framework — will present the same problems in different clothes. The ability to name them, reason about them, and design for them is what distinguishes a software engineer from a framework user.

---

## Part 2: Reading

**Primary (required):**
- [Phoenix.LiveViewTest documentation](https://hexdocs.pm/phoenix_live_view/Phoenix.LiveViewTest.html) — The full testing guide.
- [Ash Framework: Testing](https://ash-hq.org/docs/guides/ash/latest/topics/testing) — Testing Ash resources and actions.
- [ExUnit: async tests and concurrency](https://hexdocs.pm/ex_unit/ExUnit.Case.html#module-async-cases) — Running tests concurrently without interference.

**Secondary (required — read before writing your retrospective):**
- Kleppmann, M. *Designing Data-Intensive Applications*, Chapter 12: "The Future of Data Systems." — Synthesis chapter; relevant to your retrospective.
- Gamma, E. et al. *Design Patterns*, Introduction. — "What is a Design Pattern?" Understand the vocabulary for naming what you built.
- Brooks, F.P. "No Silver Bullet: Essence and Accident in Software Engineering." *IEEE Computer*, 1987. — Why complexity in systems is irreducible. The perfect closing reading for this course.

---

## Part 3: Assignment

### Goal
A complete, playable dungeon master game. A real session with real players.

### Acceptance criteria

- [ ] Full game loop works end-to-end: create group → join lobby → roll initiative → declare actions → DM resolves → narrative displays → log updated → next round begins
- [ ] At least one end-to-end `LiveViewTest` covers the full loop
- [ ] All unit tests and integration tests pass with `mix test`
- [ ] No LLM or image API calls in the test suite — all external services mocked via Mox
- [ ] A `GameLogEntry` is created for every resolved round
- [ ] The campaign log is scrollable and shows all history
- [ ] A retrospective document (500 words minimum) is submitted alongside the code, addressing:
  - Two design decisions you would make differently
  - One architectural assumption that broke under real use
  - What "correct under concurrency" means, in your own words, as demonstrated by your system

### Final deliverable

Play one real session of at least 3 rounds with at least 2 players (classmates, friends, or multiple browser tabs with intentional play). Keep the game log. Submit:
1. Your code repository
2. A screenshot or transcript of the game log from your session
3. Your retrospective

### Fun challenge 🎲

Share the deployed application with someone who has never seen it. Watch them play without explaining anything — observe where they are confused, where the UI fails them, where the game is actually fun. Write one paragraph in your retrospective about what you observed. This is usability testing, and it reveals more about your system than any automated test.

---

---

## Course reference: technology map

| Concept | Where you used it | Assignment |
|---|---|---|
| Domain modeling, Ash.Resource | Player, Character, Group | 1 |
| Ash actions (vs. CRUD) | All resources | 1, 4, 5, 6 |
| Ash.Policy, ABAC | Group-scoped access control | 2 |
| Multi-tenancy (row-level) | All group-scoped resources | 2 |
| Phoenix LiveView | Lobby, initiative, declarations, log | 3, 4, 5, 7 |
| Phoenix.PubSub | Real-time updates across all views | 3, 4, 5, 6 |
| Phoenix.Presence | Lobby player tracking | 3 |
| Ash.Calculation | Initiative modifier, derived fields | 4 |
| State machines | CombatRound status transitions | 4, 5 |
| Barrier synchronisation | Simultaneous declaration | 5 |
| Ash aggregates | Count of declarations | 5 |
| Ports-and-adapters | DungeonMasterClient, ImageClient | 6, 8 |
| Ash generic actions | resolve_round, generate_image | 6, 8 |
| Append-only log | GameLogEntry | 7 |
| Event log patterns | Campaign history, NPC tracking | 7 |
| Async tasks (Task.async) | Image generation | 8 |
| Cache invalidation | Scene image hash check | 8 |
| Idempotency keys | Round resolution | 9 |
| Elixir behaviours + Mox | Testable external clients | 9 |
| Failure modes and retries | LLM timeout handling | 9 |
| End-to-end testing | Full game loop | 10 |
| System retrospective | Architecture reflection | 10 |
| SQLite WAL mode | All persistence | 1–10 |

---

*This course was designed on the premise that the best way to learn distributed systems is to build one that matters to you. Your dungeon master is not a toy project — it is a real system with real concurrency challenges, real failure modes, and real users. The fact that it is also a game is what makes it worth building.*