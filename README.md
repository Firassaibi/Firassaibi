# Firas Saibi

I'm a Data and AI student. My projects include a Bitcoin network explorer, an emergency room dashboard and coursework in graph algorithms, object-oriented design and relational databases.

## One hour on the Bitcoin network

What gets lost when you draw only the largest payments? For **23 September 2017 at 06:00**, my explorer reads **17,017 payment edges** connecting **10,475 nodes** in an ORBITAAL snapshot. It draws the 1,000 largest edges while computing statistics over the full hour. The example runs locally from a single 317 KiB Parquet file.

[Run the Bitcoin explorer](https://github.com/Firassaibi/bitcoin-data-analysis/blob/75bcf7f330bb277483b632ef47a36750813749eb/Readme.md#run-the-hourly-explorer) · [Inspect the graph code](https://github.com/Firassaibi/bitcoin-data-analysis/blob/75bcf7f330bb277483b632ef47a36750813749eb/core/section3/route_section3.py#L117-L145) · [Read the daily analysis](https://github.com/Firassaibi/bitcoin-data-analysis/blob/75bcf7f330bb277483b632ef47a36750813749eb/Firas.ipynb)

![Cumulative net flow among the top 100 node IDs by daily net flow](https://raw.githubusercontent.com/Firassaibi/bitcoin-data-analysis/main/static/assets/images/section2/image2.png)

*The notebook explores a second snapshot from 20 October 2019. This curve shows how the day's net inflows are distributed among the 100 node IDs with the highest net flow.*

## Other projects

| Project | An example you can inspect |
| --- | --- |
| [Emergency room dashboard](https://github.com/Firassaibi/Power-Bi---Hospital-Emergency-Room-Dashboard/blob/23538e2a20b97809baa70bb7f248bc6ff410911b/README.md) · Power BI | The consolidated view shows **2,923 admissions among 5,802 patients** in the selected period. [View the aggregate dashboard](https://github.com/Firassaibi/Power-Bi---Hospital-Emergency-Room-Dashboard/blob/23538e2a20b97809baa70bb7f248bc6ff410911b/dashboard-preview.png). |
| [Distance to a shape](https://github.com/Firassaibi/Th-orie-de-Graphe-Dijkstra--Application-/blob/a1155f7712f7d929c1a7bb5babd0ea75a634c746/README.md) · C++ | A multi-source Dijkstra search projects pixel `(0, 0)` onto `(3, 3)` in a 9 × 9 image. Joint work with El-Kaim Hamidouni. |
| [Two-player chess](https://github.com/Firassaibi/Chess-Game-POO/blob/eb1364e150284399e5ea990a6fc10ce2b53d065d/README.md) · Java Swing | Select an opening pawn to see its two destinations. The model defines reachable squares and the controller processes the clicks. |
| [Municipal public services](https://github.com/Firassaibi/Site-Web-Service-Public-Base-de-donn-e/blob/c1ade864e74ca78b72f8ebd03526a29012b6b99a/README.md) · PHP and MySQL | Follow the entity–relationship diagram into the seed database. The reporting page starts with **18 regions and 0 municipalities** before the regional import. |

[pcf-helloworld](https://github.com/Firassaibi/pcf-helloworld) currently contains a README only.
