# Commercial aircraft: range vs. passenger capacity

Which commercial aircraft fly the farthest, and which carry the most passengers? This repository has the data, the analysis and the chart for 11 Airbus and Boeing models.

![Range vs. passenger capacity](images/range_vs_capacity.png)

The data are the manufacturers' own published figures, not airline operating data.

## Data

[`data/aircraft_models.csv`](data/aircraft_models.csv) has one row per model:

| Column | Meaning |
|---|---|
| `max_range_km` | Maximum range in km. Airbus publishes km and nautical miles, and the file uses its published km figure. Boeing publishes nautical miles; the file stores the conversion (1 nmi = 1.852 km), rounded to the nearest 10 km. |
| `pax_typical_min`, `pax_typical_max` | Typical passenger range. |
| `mtow_t` | Maximum takeoff weight, in tonnes. |
| `seating_basis` | The layout the passenger figures refer to. |
| `source` | The document each row comes from. |

The passenger figures are not all on the same basis: Airbus A319neo to A321neo use a typical two-class layout, the A350 a typical three-class layout, and Boeing gives two-class ranges. The analysis notebook explains this in detail.

## Method

1. Load the file and check the columns, types and missing values.
2. Check the nautical-mile to kilometre conversion for three Boeing models.
3. Take the midpoint of each model's typical passenger range.
4. Compute the median of each axis and classify each model as long or short range, and high or low capacity.
5. Plot range against passenger midpoint, with the typical range as a vertical bar and the median lines dashed.

## Key findings

- The six models at or above both medians are all widebodies: the Boeing 777-300ER, 787-8, 787-9 and 787-10, and the Airbus A350-900 and A350-1000.
- The five models below both medians are narrowbodies: the Airbus A319neo, A320neo and A321neo, and the Boeing 737-8 and 737-9.
- No model combines short range with high capacity.
- The A350-1000 has the longest range in the set (16,700 km).

## Limitations

- Only 11 models. The 737-7, 737-10, A220, A330, A321XLR and regional jets are not included.
- Ranges are the manufacturers' maximums and depend on payload and conditions.
- Passenger figures are typical layouts, not the seating of any particular airline.
- With 11 points, the medians are a rough split, not a statistical boundary.

## How to run

Requires Python 3.12 or newer.

```bash
git clone https://github.com/adriaanlopz/commercial-aircraft-range-vs-capacity.git
cd commercial-aircraft-range-vs-capacity
python -m venv .venv
.venv\Scripts\activate        # Windows (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
```

Then open `analysis.ipynb`, select the `.venv` kernel and run all cells. The chart is saved to `images/range_vs_capacity.png`.

## Sources

- Airbus, *A320 Family Facts and Figures*, November 2025.
- Airbus, *A350 Family Facts and Figures*, November 2025.
- Boeing product pages: [737 MAX](https://www.boeing.com/commercial/737max), [787](https://www.boeing.com/commercial/787) and [777](https://www.boeing.com/commercial/777).

## Next steps

- Add the 737-7, 737-10, A220 and A330 to the comparison.
- Add cruise speed for each model from the manufacturers' documents, so it can be compared as a fourth variable.
- Compare the fleets of several airlines by aircraft type.

## License

MIT. See [LICENSE](LICENSE).
