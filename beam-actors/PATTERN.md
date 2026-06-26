# Pattern: BEAM Actors (gleam_otp)

## When to use

Ongoing process state: pub/sub, subscription registries, long-poll worker loops.

**Default to pure functions.** Add actors only when you need a mailbox and registered subscribers.

The UI (JavaScript target) has no OTP — actors live on the Erlang server only.

---

## Supervisor tree (typical)

**File:** `src/server.gleam`

```
static_supervisor (RestForOne)
├── pog supervised pool
├── events actor (pub/sub registry)
└── mist supervised web listener
```

RestForOne: if the web listener crashes, the pool and events actor restart with it. Do not spawn unsupervised long-running processes.

```gleam
import gleam/otp/supervision
import gleam/erlang/process

let events_name = process.new_name("myapp.events")

supervision.supervisor(fn() {
  supervision.new(supervision.RestForOne)
  |> supervision.add(pog.supervised(pool_name, db_config))
  |> supervision.add(events.supervised(events_name))
  |> supervision.add(mist.supervised(mist_config))
  |> supervision.start
})
```

---

## Example: topic pub/sub actor

**File:** `src/events.gleam`

### Messages and state

```gleam
import gleam/dict
import gleam/erlang/process
import gleam/list
import gleam/otp/actor

pub type Message {
  Subscribe(topic: String, subscriber: process.Subject(String))
  Unsubscribe(topic: String, subscriber: process.Subject(String))
  Publish(topic: String, payload: String)
}

type State {
  State(subscribers: dict.Dict(String, List(process.Subject(String))))
}
```

### Start as supervised worker

```gleam
import gleam/otp/supervision
import gleam/result

pub fn supervised(name: process.Name(Message)) -> supervision.ChildSpecification(Nil) {
  supervision.worker(fn() { start(name) })
}

pub fn start(name: process.Name(Message)) -> Result(actor.Started(Nil), actor.StartError) {
  actor.new(State(subscribers: dict.new()))
  |> actor.on_message(handle_message)
  |> actor.named(name)
  |> actor.start
  |> result.map(fn(s) { actor.Started(pid: s.pid, data: Nil) })
}
```

### Public API

```gleam
pub fn publish(name: process.Name(Message), topic: String, payload: String) {
  process.send(process.named_subject(name), Publish(topic:, payload:))
}

pub fn subscribe(
  name: process.Name(Message),
  topic: String,
  subscriber: process.Subject(String),
) {
  process.send(process.named_subject(name), Subscribe(topic:, subscriber:))
}

pub fn unsubscribe(
  name: process.Name(Message),
  topic: String,
  subscriber: process.Subject(String),
) {
  process.send(process.named_subject(name), Unsubscribe(topic:, subscriber:))
}
```

### Handle messages

```gleam
fn handle_message(message: Message, state: State) -> actor.Next(Message, State) {
  case message {
    Subscribe(topic, sub) ->
      actor.continue(add_subscriber(state, topic, sub))
    Unsubscribe(topic, sub) ->
      actor.continue(remove_subscriber(state, topic, sub))
    Publish(topic, payload) ->
      list.each(subscribers_for(state.subscribers, topic), fn(sub) {
        process.send(sub, payload)
      })
      actor.continue(state)
  }
}

fn add_subscriber(state, topic, sub) {
  let existing = subscribers_for(state.subscribers, topic)
  State(subscribers: dict.insert(state.subscribers, topic, [sub, ..existing]))
}

fn remove_subscriber(state, topic, sub) {
  let filtered =
    subscribers_for(state.subscribers, topic)
    |> list.filter(fn(s) { s != sub })
  State(subscribers: dict.insert(state.subscribers, topic, filtered))
}

fn subscribers_for(subscribers, topic) {
  case dict.get(subscribers, topic) {
    Ok(subs) -> subs
    Error(_) -> []
  }
}
```

---

## Context wiring

Pass the actor name through request context:

```gleam
pub type Context {
  Context(
    db: fn() -> pog.Connection,
    events_name: process.Name(events.Message),
    // ...
  )
}
```

Publish after a state change in a route handler:

```gleam
events.publish(ctx.events_name, "workspace:" <> workspace_id, json_payload)
```

Subscribe from an SSE route using Mist `server_sent_events` — the SSE connection receives messages sent to its `process.Subject`.

---

## Worker loop pattern (optional)

For background polling (job workers, sync agents):

```gleam
pub type WorkerMessage {
  Poll
  WorkFinished
}

fn handle_worker_message(msg: WorkerMessage, state) -> actor.Next(WorkerMessage, State) {
  case msg {
    Poll ->
      case fetch_next_job() {
        Ok(option.Some(job)) -> spawn_work(job)
        Ok(option.None) -> schedule_poll(state, delay_ms: 1000)
        Error(_) -> schedule_poll(state, delay_ms: 5000)
      }
    WorkFinished -> schedule_poll(state, delay_ms: 0)
  }
}
```

Prefer **Postgres-backed queues + internal HTTP API** over in-memory job state. The worker stays stateless; the server owns queue rows.

---

## When to use actor vs pure fn

| Use actor | Use pure fn |
|-----------|-------------|
| Pub/sub, subscription registry | Request/response handlers |
| Long-poll worker loop | Database queries |
| Process mailbox coordination | One-off subprocess calls |

---

## Checklist

1. Can this be a request handler + DB row? → do that first
2. Needs live push to clients? → pub/sub actor + SSE
3. Needs background polling? → supervised worker actor
4. Pass actor `Name` via `Context`, not global mutable refs

## Anti-patterns

- Hidden mutable state in route handlers
- Unsupervised `process.spawn` for critical work
- In-memory job queues without persistence
