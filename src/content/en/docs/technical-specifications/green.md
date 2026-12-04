---
title: Environmental responsibility
eleventyNavigation:
  key: Environmental responsibility
  parent: Technical specifications
  order: 3
---

## Organization

We all have a responsibility to do what we can, within our mission, to limit the impact of our activity on emissions
that harm our planet.

Our company has made the following practices part of its daily operations:

* **100% remote work**: our team has worked remotely for several years, which limits all transport-related emissions,
  except for trips to datacenters.
* **Minimal stock management**: we don't add large quantities of servers just to increase revenue. We plan a
  reasonable stock, based on the order rate of the last few months.
* **Appropriate advice**: we give personalized advice to our users, so that they choose the offer that best fits their
  actual needs, and therefore keep their consumption under control.

## Offsetting

_Last updated: February 26, 2026._

Each year, we aim to **offset 200%** of our greenhouse gas (GHG) emissions. Our impact is very difficult to determine
precisely, but we want to transparently describe the calculation method that we use to set the budget for this
offsetting.

### Data and assumptions

To keep the method simple, and to err on the side of offsetting more, we add margins to some data. The following table
lists these margins.

| Data | Details | 2025 value |
| --- | --- | --- |
| Number of servers | All of the power-consuming devices (servers, routers, hypervisors, and others) that we bought and added to our infrastructure during the year. | 45 |
| Apparent power (kVA) | Power subscribed from the datacenters for our whole infrastructure. Margin: the calculation uses the maximum subscribed power rather than the actual consumption. | 32 kVA |
| Power factor (cos φ) | 0.8 is the usual average value for standard installations. Margin: although most modern servers have a factor greater than 0.9 (close to the power factor [shown by our power supplies](https://store.supermicro.com/us_en/pub/media/wysiwyg/productspecs/PWS-606P-1R/PWS-606P-1R_quick_spec.pdf)), we keep this more pessimistic value. | 0.8 |
| Annual usage time | Total consumption time of the servers. Margin: the most energy-intensive assumption, that is, 100% of the time (1 year). | 8,760 hours |
| PUE | Average power usage effectiveness of [our partner datacenters](https://sustainability.equinix.com/environment/operational-sustainability/). | 1.39 |
| Emission factor | The average in France. Latest 2025 value: source [RTE-france.com](https://analysesetdonnees.rte-france.com/bilan-electrique-2025/emissions#Vuedensemble). | 19.6 gCO₂eq/kWh |
| Server manufacturing emissions | Estimated emissions caused by manufacturing a server: see [Boavizta](https://boavizta.org/blog/empreinte-de-la-fabrication-d-un-serveur). Margin: this information is very hard to find and depends on many factors. The values are always below 1, so we round up to 1. | 1 tCO₂eq |

### Calculation

```txt
# Calculation data
servers = 45               # Servers added in 2025
kVA = 32                   # Consumption in kVA
cos_phi = 0.8              # Average power factor
hours_per_year = 8760      # Number of hours in a year
pue = 1.39                 # Power usage effectiveness of the DC
emission_factor = 19.6     # Emission factor in gCO₂eq/kWh
manufacturing_emission = 1 # Emissions from manufacturing one server in tCO₂eq

# Convert kVA to kW
kW = kVA * cos_phi

# Calculate the annual consumption in kWh
annual_kWh = kW * hours_per_year

# Calculate the emissions from total consumption in tCO₂eq
consumption_emissions = (annual_kWh * emission_factor * pue) / 1000 / 1000  # Convert grams to tonnes

# Calculate the emissions from manufacturing the servers added in 2024
manufacturing_emissions = manufacturing_emission * servers

# Calculate the total emissions (consumption and manufacturing)
emissions = consumption_emissions + manufacturing_emissions
```

The results are as follows:

* Power consumption for 2025: **224,256 kWh**
* Emissions from power consumption: **6.11 tCO₂eq**
* Emissions from server manufacturing: **45 tCO₂eq**
* Total emissions: **51.11 tCO₂eq**
* Required offsetting (200%): **103 tonnes of CO₂**

We chose [Gold Standard](https://www.goldstandard.org/) for our offsetting. See our
[certificate](https://files.alwaysdata.com/certifications/2026_GOLDSTANDARD_CERTIFICATE.pdf).
