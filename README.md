# Peer-to-Peer Energy Trading Simulator

A simulator written in Rust that models neighbours trading surplus solar energy with each other instead of only with the grid. I built it for my Computer Science dissertation.

It replays a year of half-hourly household electricity use and solar generation data, clears a local energy market in every period, and charts how the results compare with buying from and selling to the grid alone.

![Compounding price total for buyers](charts/compounding-price-total-bid.svg)

## How it works

In each half-hour period:

1. Every house works out its net energy. A surplus becomes a sell order and a shortfall becomes a buy order.
2. The market sets a single price. It starts midway between the grid's buy and sell prices, rises as supply and demand become less balanced, and always stays below the grid's buy price.
3. Orders are matched at that price. If one side has more volume than the other, the available trades are shared out in proportion to each order's size.
4. Anything left unmatched is traded with the grid.

At the end, the simulator generates charts of compounding costs and of average grid demand by hour and by month.

## Running it

You need a recent stable version of [Rust](https://www.rust-lang.org/tools/install) (1.85 or later). The repository includes its datasets, so it is a large download of roughly 200 MB.

```bash
cargo run --release
```

Run it from the repository root. A debug build (`cargo run`) also prints every house and trade in each period.

## Configuration

Settings live in `resources/config.json`:

| Setting | Meaning |
| --- | --- |
| `start_period`, `end_period` | The time range to simulate |
| `grid` | Grid prices, either `fixed` or a `variable` schedule |
| `num_of_consumers` | Houses that only use energy |
| `num_of_prosumers` | Houses that also generate solar energy |
| `random_selection` | Whether to pick households from the data at random |

## Code layout

- `src/sim.rs`: the main simulation loop
- `src/trading/`: the market, order book and grid pricing
- `src/model/`: the houses
- `src/config/`: loading the settings and datasets
- `src/charts/`: chart generation

## Licence

[GPL-3.0](LICENSE)
