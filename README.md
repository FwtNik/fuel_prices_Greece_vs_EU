# Fuel Prices: Greece vs the EU (Euro95, 2016–2025)

How expensive is petrol in Greece compared with the rest of the EU, how much of the price is tax, and how affordable is it for people who earn Greek wages?

This project compares **Euro95 (unleaded petrol)** prices in Greece with the EU average from 2016 to 2025, and looks at affordability through minimum wages and price level indices.

## Dashboards and presentation

- **Tableau (interactive):** [EU Fuel Prices & Taxes – Petrol Super Euro95](https://public.tableau.com/app/profile/foteini.nikolaidou/viz/EUFuelPricesTaxes-PetrolSuperEuro95/Dashboard12)
- **Power BI report (PDF):** [Fuel_Affordability_Analysis_Greece_vs_EU.pdf](Fuel_Affordability_Analysis_Greece_vs_EU.pdf)
- **Presentation (PDF):** [Fuel_and_Affordability_Greece_vs_EU_Presentation.pdf](Fuel_and_Affordability_Greece_vs_EU_Presentation.pdf)

## Key findings (2016–2025 averages)

| Metric | Greece | EU |
|---|---|---|
| Euro95 price per litre | €1.68 | €1.52 |
| Tax per litre | €1.03 | €0.87 |
| Tax share of the price | 62.2% | 58.2% |
| Litres a monthly minimum wage buys | 830 L | 1,410 L |
| Litres bought, adjusted for price levels (PLI) | 960 L | 1,396 L |

- Greece has the **3rd most expensive Euro95** in the EU.
- The price **before tax is about the same** as the EU average. The gap comes from **taxes**.
- A Greek minimum wage buys about **40% fewer litres** than the EU average. Adjusting for Greece's lower price level (average PLI 84) narrows the gap but does not close it.

## Data sources

- **European Commission – Weekly Oil Bulletin:** weekly consumer prices of petroleum products, with and without taxes
- **Eurostat:** monthly minimum wages (`earn_mw_cur`), price level indices (`prc_ppp_ind`)

## Workflow

1. **Power Query:** cleaning and reshaping the raw files (long format)
2. **SQL:** joining prices with affordability data and calculating the metrics
3. **Tableau and Power BI:** dashboards and report

## Author

Foteini Nikolaidou, Data Analyst
