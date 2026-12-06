# Finland Turku Yritykset PRH Registry CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `fi-yritykset-lists` catalog, covering **15,881 verified records** in the full dataset.

* **Full downloadable CSV dataset (15,881 rows):** [https://specstream.ai/data/fi-yritykset-lists/yritykset-turku](https://specstream.ai/data/fi-yritykset-lists/yritykset-turku)
* **Browse all fi yritykset lists datasets:** [https://specstream.ai/data/fi-yritykset-lists](https://specstream.ai/data/fi-yritykset-lists)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai](https://specstream.ai)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search cloud --json
```

## Schema

| Column | Description |
| --- | --- |
| `Yrityksen nimi` | Structured field from the live SpecStream fi yritykset lists dataset |
| `Y tunnus` | Structured field from the live SpecStream fi yritykset lists dataset |
| `Yhtiömuoto` | Structured field from the live SpecStream fi yritykset lists dataset |
| `Toimiala` | Structured field from the live SpecStream fi yritykset lists dataset |
| `Kunta` | Structured field from the live SpecStream fi yritykset lists dataset |
| `Rekisteröintipäivä` | Structured field from the live SpecStream fi yritykset lists dataset |
| `Tila` | Structured field from the live SpecStream fi yritykset lists dataset |
| `Source` | Structured field from the live SpecStream fi yritykset lists dataset |

## License

* CLI code: MIT License
* 50 row open sample CSV: CC BY 4.0 (attribution to SpecStream at https://specstream.ai/data/fi-yritykset-lists)
