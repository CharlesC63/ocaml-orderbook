# Functional Limit Order Book in OCaml

A purely functional implementation of a limit order book (LOB) using OCaml's algebraic data types, pattern matching, and immutable data structures. Designed to demonstrate functional programming proficiency for quantitative finance applications.

## Key Features

**Functional Programming Paradigms**
- Purely immutable data structures using OCaml's `Map` module
- Algebraic data types for order representation
- Exhaustive pattern matching for order type dispatch
- Referential transparency throughout the matching engine

**Order Book Operations**
| Operation | Complexity | Description |
|-----------|------------|-------------|
| Add Order | O(log n) | Insert at price level using balanced tree |
| Cancel Order | O(log n) | Remove by ID with price index lookup |
| Match Order | O(log n × k) | Match against k price levels |
| Best Bid/Ask | O(log n) | Min/max binding on price map |

**Supported Order Types**
```ocaml
type order_type =
  | Market                      (* Immediate execution at best price *)
  | Limit of float              (* Execute at specified price or better *)
  | StopLoss of float           (* Trigger market on price breach *)
  | StopLimit of float * float  (* Trigger limit on price breach *)
```

**Time-in-Force Policies**
- GTC (Good Till Canceled)
- IOC (Immediate or Cancel)  
- FOK (Fill or Kill)
- DAY orders

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      OrderBook.t                            │
├─────────────────────────────────────────────────────────────┤
│  bids: PriceLevel.t PriceMap.t   (Sorted descending)       │
│  asks: PriceLevel.t PriceMap.t   (Sorted ascending)        │
│  order_index: (id → price × side) Hashtbl.t                │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                     PriceLevel.t                            │
├─────────────────────────────────────────────────────────────┤
│  price: float                                               │
│  orders: order list   (FIFO queue - time priority)         │
│  total_quantity: int  (Cached for O(1) depth queries)      │
└─────────────────────────────────────────────────────────────┘
```

## Usage Example

```ocaml
let open OrderBook in

(* Create empty book *)
let book = create () in

(* Submit limit orders *)
let bid = { id = 0; side = Buy; order_type = Limit 99.50; 
            quantity = 100; timestamp = 0; time_in_force = GTC } in
let (result, book) = process_order book bid in

(* Check spread *)
match spread book with
| Some s -> Printf.printf "Spread: %.4f\n" s
| None -> Printf.printf "No spread\n"

(* Submit aggressive order that crosses the book *)
let market = { id = 0; side = Sell; order_type = Market;
               quantity = 50; timestamp = 0; time_in_force = GTC } in
let (result, book) = process_order book market in

match result with
| Filled execs -> 
    List.iter (fun e -> 
      Printf.printf "Filled %d @ %.2f\n" e.fill_quantity e.fill_price
    ) execs
| PartialFill (execs, remaining) -> ...
| Queued order -> ...
| Rejected reason -> ...
```

## Matching Engine Logic

The matching engine uses pattern matching to dispatch based on order type:

```ocaml
match order.order_type with
| Market ->
    (* Match immediately against contra side *)
    let (execs, remaining, new_book) = 
      match_order book order contra_side order.quantity [] in
    ...

| Limit price ->
    (* Match what crosses, queue remainder based on TIF *)
    let (execs, remaining, new_book) = 
      match_order book order contra_side order.quantity [] in
    match order.time_in_force with
    | IOC -> (* Immediate or cancel *)
    | FOK -> (* Fill or kill *)
    | GTC | DAY -> (* Queue remaining *)
    ...
```

## Book Analytics

```ocaml
(* Bid-ask spread *)
val spread : t -> float option

(* Mid-market price *)
val mid_price : t -> float option

(* Book imbalance: (bid_qty - ask_qty) / total_qty *)
val book_imbalance : t -> int -> float

(* Depth at N levels *)
val get_depth : t -> int -> (float * int) list * (float * int) list
```

## Build & Run

```bash
# Build
dune build

# Execute
dune exec ./src/orderbook.exe

# Output
Initial book state:
=== ORDER BOOK ===
--- ASKS ---
  101.00 | 150
  100.75 | 200
  100.50 | 100
--- SPREAD ---
  Spread: 1.0000
--- BIDS ---
  99.50 | 100
  99.25 | 200
  99.00 | 150
==================
```

## Design Decisions

**Why Functional?**
- Easier reasoning about state transitions in high-frequency systems
- Natural fit for event-sourced architectures
- Parallelization-friendly (no shared mutable state)
- Aligns with Jane Street's OCaml infrastructure

**Trade-offs**
| Aspect | Choice | Rationale |
|--------|--------|-----------|
| Price levels | `Map.Make(Float)` | O(log n) ops, persistent |
| Order queue | `list` | Simple FIFO, O(n) append |
| Order index | `Hashtbl` | O(1) cancel lookup (pragmatic) |

**Production Enhancements**
- Replace list with finger tree for O(1) append
- Add order modification (price/quantity)
- Implement market data dissemination
- Add persistence layer for replay
- Integrate with FIX protocol gateway

## Why OCaml for Trading Systems?

1. **Type Safety**: Algebraic data types catch order handling bugs at compile time
2. **Pattern Matching**: Exhaustive matching ensures all order types are handled
3. **Performance**: Native compilation with predictable latency
4. **Industry Adoption**: Jane Street processes billions in daily volume using OCaml

## Author

Charles — MS Finance, Villanova University  
Portfolio project demonstrating functional programming for quantitative finance
