# S&G Energy Command Centre

**Smart EV charging for housing societies, without upgrading the electricity connection.**

S&G Energy Command Centre is a web simulator built by **S&G Labs** for our Startup and Innovation project (BEE-754) at JSS Academy of Technical Education, Noida. It shows how a housing society can let many electric vehicles charge overnight while total demand stays under the society's sanctioned load.

🔗 **Live demo:** `https://YOUR-USERNAME.github.io/sg-energy-command-centre/` *(replace YOUR-USERNAME after you turn on GitHub Pages; see [Publish the website](#publish-the-website-github-pages))*

![S&G Energy Command Centre home screen](docs/screenshots/hero.jpg)

---

## The problem

Residents who own or want an EV have no safe, managed place to charge at their own parking, and societies fear the extra electrical load.

- **22 of 34** households in our survey said there is no charge point near their parking: the top problem.
- **23 of 34** would charge overnight, while the building's own peak is **6–11 PM** (RWA member, Sector 12, Noida).
- If many chargers run at full power at the same time, the society can exceed its sanctioned load and trip the main breaker.

## What the simulator does

It simulates one night of charging in a society, from 6 PM to 7 AM in 5-minute steps, **with and without** S&G smart control.

| Feature | What you can do |
|---|---|
| **Live simulator** | Six ready scenarios, or set your own sanctioned load, evening peak, number of e-cars and e-scooters, charger power and daily driving |
| **Live power flow** | Watch power move from the grid through the society meter to the building and the chargers; overload turns red |
| **Energy analytics** | Compare the load curve with S&G, without control, or both, against the limit line |
| **EV parking garage** | Click any vehicle to see battery %, power, estimated full time, and try what-if events (priority, critically low battery, leaving early, extra arrivals) |
| **Smart intelligence** | Automatic insights and a comparison of all six scenarios |
| **Financials** | Monthly energy, earnings and costs, smart vs uncontrolled |
| **Future forecast** | See what happens as the society grows from today's EVs over 1, 3 or 5 years |
| **One-click RWA report** | Generate a PDF report an RWA can share before a residents' vote |
| **Find public chargers** | Open Google Maps with public EV chargers near any sector |
| **Get started** | Choose a service and send a request on WhatsApp or by email |

| Compare view | Power flow (overload without control) |
|---|---|
| ![Compare view](docs/screenshots/compare.jpg) | ![Power flow](docs/screenshots/power-flow.jpg) |

| EV parking garage | Future forecast |
|---|---|
| ![EV garage](docs/screenshots/garage.jpg) | ![Forecast](docs/screenshots/forecast.jpg) |

## How S&G smart control works (every 5 minutes)

1. **Measure:** read the building's load and every charger.
2. **Find spare power:** sanctioned load − building load − safety margin.
3. **Queue:** priority vehicles first, then first come first served or lowest charge first. Each car needs at least **1.38 kW** (6 A, the lowest current a charger can signal under IEC 61851); if that won't fit, it waits.
4. **Share:** spare power is shared equally, up to each charger's maximum. Total load never crosses the limit.

## Results (simulation)

| Test | Set-up | Without control | With S&G control |
|---|---|---|---|
| T1 Report example | 60 kW supply, 50 kW evening peak, 8 e-cars on 7.4 kW | 64.8 kW peak, 75 min over the limit (trip) | 58 kW peak, never over, 8 of 8 full |
| T2 Cars that fit | Same society, adding e-cars until one is not full by 7 AM | 6 e-cars | **32 e-cars** |
| T3 Larger society | 150 kW supply, 20 e-cars and 10 e-scooters | 161.6 kW peak, 240 min over | 145 kW peak, 30 of 30 full |
| T4 Scooter-heavy | 60 kW supply, 2 e-cars on 3.3 kW, 20 e-scooters | 58.1 kW peak, 10 min over | 58 kW peak, 22 of 22 full |

> These are **simulation results, not measurements** from real chargers.

## Research behind it

- Anonymous Google Form survey in two rounds: **34 household forms** from housing societies across Delhi-NCR (17–25 Nov 2026).
- 10 interviews with society staff and RWA members, 20 short resident chats, and a recorded interview with the RWA member in Sector 12, Noida, who handles electrical matters.
- Only **1 of 15** round-2 respondents rejected slower charging at peak times if the vehicle is full by morning.
- EV tariff used: UPERC FY 2026-27, ₹6.20/kWh (LT, multistoried buildings).

No names, flat numbers or phone numbers of respondents are included in this repository.

## Assumptions and limitations

- Vehicles plug in evenly between 6 PM and the last plug-in time; real arrivals bunch together, so the "without control" result is a best case.
- Building load ramps to its peak by 6:30 PM, holds until 10:30 PM, falls by 11:30 PM and rises from 5 AM.
- E-car energy 0.14 kWh/km; e-scooter chargers are on/off at 0.8 kW and use 0.03 kWh/km. Battery sizes for the display: e-car 30 kWh, e-scooter 3 kWh.
- Emergency protection lowers the limit by a further 20% of the sanctioned load.
- **This is a simulation only. It does not control any real electrical equipment.** A real installation needs RWA approval, a licensed electrical contractor, certified networked (OCPP) chargers and DISCOM approval.

## Run it on your computer

No installation or build step is needed. It is a single HTML file.

1. Download or clone this repository.
2. Double-click `index.html` to open it in Chrome, Edge or Firefox.

An internet connection is needed for the fonts and the PDF report library (pdf-lib, loaded from unpkg).

## Publish the website (GitHub Pages)

1. In this repository on GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **main** and folder **/ (root)**, then click **Save**.
4. Wait 1–2 minutes. Your site will be live at `https://YOUR-USERNAME.github.io/sg-energy-command-centre/`.
5. Paste that link into the "Live demo" line at the top of this README and in the repository's **About** box.

## Set the team contact for "Get started"

![Get started section](docs/screenshots/get-started.jpg)

Requests from the **Get started** form go to your team on WhatsApp or by email. Open `index.html`, search for `SG_CONTACT`, and fill in:

```js
const SG_CONTACT={whatsapp:"919876543210",email:"team@example.com"};
```

- `whatsapp`: country code + number, digits only (for India, start with 91).
- `email`: the team's email address.

While these are empty, WhatsApp asks the visitor to choose a contact and the email opens without an address.

## Project structure

```
sg-energy-command-centre/
├── index.html                          # the complete website (HTML, CSS and JavaScript in one file)
├── README.md
├── LICENSE
├── .nojekyll                           # tells GitHub Pages to serve the files as they are
├── .gitignore
└── docs/
    ├── SG_Labs_EV_Charging_Presentation.pptx
    └── screenshots/                    # images used in this README
```

## Built with

Plain HTML, CSS and JavaScript (no framework), SVG for the charts and power flow, [pdf-lib](https://pdf-lib.js.org/) for the RWA PDF report, and Google Fonts (Inter, Inter Tight).

## Team: S&G Labs

| Name | University Roll No. |
|---|---|
| Om Sharma | 2300910210039 |
| Dhananjay Gaur | 2300910210022 |
| Rahul Singh | 2300910210046 |

**Faculty guide:** Dr. Pooja Prakash
**Department of Electrical and Electronics Engineering, JSS Academy of Technical Education, Noida**
Startup and Innovation (BEE-754), 2026

## References

1. Ministry of Power, *Guidelines for Installation and Operation of EV Charging Infrastructure-2024* (17 Sep 2024).
2. UPERC tariff order FY 2026-27, EV charging rates.
3. AEEE–Kazam residential charging data.
4. IEC 61851-1, Electric vehicle conductive charging system: general requirements.
5. Open Charge Alliance, Open Charge Point Protocol (OCPP).

## License

Released under the [MIT License](LICENSE).
