# Smart Cities: Closest Available Parking to Your Destination (Los Angeles)

**Author:** Emilio Bermudez Gomez
**Course:** Programming, Arkansas State University Campus Querétaro (Prof. Hugo Flores)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EmilioBermudez/Smart-Cities-Nearest-Available-Parking-Recommender/blob/main/Programming_Proyect.ipynb)

## What is this project?

A system that recommends the **closest available parking space to the driver's destination** (not to the driver's current position) in downtown Los Angeles, using real data from LADOT's parking sensors.

The motivation is to reduce the time drivers spend circling for parking, which should help reduce traffic and emissions. This effect was **not measured** in this project.

### Goal

Given a destination (latitude and longitude), the system:

1. Finds the closest parking space that is **available right now** (live sensor data).
2. Shows its **rate** and **time limit**, and respects how long the driver plans to stay.
3. Warns when the destination area is **usually crowded** at that hour (based on a historical profile) and offers a **backup space** in a less crowded block.
4. Re-checks the recommendation every cycle and only changes it if the current space is taken or a new one is more than 50 m closer.
5. Draws everything on an interactive map.

## How it works

| Step | What it does |
|---|---|
| Data | Joins two LADOT datasets on `spaceid`: the live occupancy readings and the space inventory (location, rate, time limit). |
| Distance | Straight-line distance on a flat-plane approximation (see limitations). |
| Recommender | Closest `VACANT` space to the destination. `OCCUPIED` and `UNKNOWN` count as unavailable. |
| Refresh rule | Switch if the current space is no longer available, or if a new one is more than 50 m closer. |
| Historical profile | A tracker (GitHub Actions, every ~15 min) saved the occupancy of each block. From 13 Oct to 12 Nov 2026 (935 readings) I built the average occupancy per block, hour and day type (weekday/weekend). |
| Peak-hour logic | The area is "crowded" if the closest block is at 85% or more, or if at least half of the blocks within 500 m are. The backup is the closest free space within 800 m in a block usually below 60%. |
| Map | `folium` map: destination (red), recommended space (green), backup (orange), nearby free spaces (blue). |

The tracker lives in its own repository: <https://github.com/EmilioBermudez/Parking-tracker>

## How to use it

1. Click the **Open in Colab** badge at the top of this page, or open `Programming_Proyect.ipynb` from Colab (*File → Open notebook → GitHub*).
2. **Map background (optional):** it needs a free CARTO API key. Create one at CARTO, then in Colab open *Secrets* (key icon), add a secret named `CARTO_KEY` with your key, and enable notebook access. Without the key everything works except the map background.
3. Run the cells **in order** (Runtime → Run all). The notebook downloads the live data from LADOT. The historical profile is built from the tracker data (Week 8) or read from `perfil_bloques.csv` in this repository.
4. Go to the last section, **"Demo: try it yourself"**. A form lets you choose a place from a list, the day type and hour (or use the current time in Los Angeles), and how long you plan to stay. Press **Recommend** to see the area summary, the recommendation in text and the map.

You can also call the functions directly:

```python
# Recommendation in text
mostrar_completo(34.0430, -118.2673, disponibles, perfil,
                 minutos_estancia=120, tipo_dia="weekday", hora=18)

# Recommendation on a map
crear_mapa_completo("Crypto.com Arena", (34.0430, -118.2673), disponibles, perfil,
                    minutos_estancia=120, tipo_dia="weekday", hora=18)
```

`tipo_dia` is `"weekday"` or `"weekend"` and `hora` is 0-23 in Los Angeles time. Without them, the system uses the current day type and hour in Los Angeles.

### Example output (Crypto.com Arena, weekday 18h, 2-hour stay)

```
Recommended space: CB1605 on 801 OLYMPIC BLVD
Distance to destination: 346 m
Rate: $1.50 - $5.00 (varies by time of day)
Time limit: 4 hours
NOTE: This area is usually crowded at this time (6 of 8 nearby blocks are above 85%). Spaces may fill up before you arrive.

BACKUP (usually less crowded):
Recommended space: CB99 on 800 FIGUEROA ST
Distance to destination: 625 m
Rate: $1.50 (flat rate)
Time limit: 2 hours
```

The available spaces change in real time, so the exact spaces you see will differ.

## Python libraries used

### 1. pandas
**What for:** loading, cleaning and joining the data, and building the historical profile.
**How:** `read_json` to download the LADOT data; `drop_duplicates` and `merge` to clean the inventory and join it with the occupancy readings by `spaceid`; `apply` to compute the distance from every space to the destination; `groupby` to build the occupancy profile per block, hour and day type; `to_excel` to export the analysis.

### 2. folium
**What for:** drawing the recommendation on an interactive map.
**How:** `folium.Map` for the base map, `Marker` and `CircleMarker` for the destination and the spaces, `Popup` to show rate, time limit and distance when clicking a space, `Circle` for the 800 m backup search area, and `fit_bounds` to zoom so everything is visible.

### 3. math
**What for:** the distance between the destination and each parking space.
**How:** `radians`, `cos` and `sqrt` to convert coordinates to meters with a flat-plane approximation, which is accurate enough over a few hundred meters and much simpler than the Haversine formula.

The project also uses `time` (waiting between refresh cycles), `datetime` and `zoneinfo` (current time in Los Angeles) and `re` (reading time limits such as "2HR"), all from the standard library. The demo form in the last section uses `ipywidgets`.

## Repository contents

| File | Description |
|---|---|
| `Programming_Proyect.ipynb` | The full project, week by week. |
| `perfil_bloques.csv` | Average occupancy per block, hour and day type (13 Oct – 12 Nov 2026, blocks with at least 4 sensors). |
| `requirements.txt` | Python libraries used by the notebook. |
| `Timeline.pdf` | Final project timeline. |

## Data sources

- LADOT live parking occupancy (Socrata ID `e7h6-4a3e`) and metered parking inventory (Socrata ID `s49e-q6j2`), from the City of Los Angeles open data portal.
- Historical profile: my own tracker, described above.

## Limitations

- **Straight-line distance.** The distance to the destination is in a straight line, not the walking route. A routing service would be more accurate, but I had limited access to one.
- **Sensor coverage.** Only about 3,900 of the ~35,000 metered spaces have a live sensor. Where there are no sensors nearby (for example The Grove), the system says so instead of guessing.
- **The `eventtime` field is the last state change, not a heartbeat.** A sensor stuck on `VACANT` cannot be told apart from a truly free space, so the system cannot filter readings by age.
- **The crowding warning is a historical average**, not a prediction. It says an area is usually crowded at that hour, not that it is full today.
- **One month of history.** The profile uses 935 readings from 13 Oct to 12 Nov 2026. After that date the tracker saved too few readings per day, so they were left out. The readings were not evenly spaced.
- **Rates that vary by time of day** are shown as a price range, because I did not determine which price applies at the exact hour.
- **Thresholds** (85% crowded, 60% for the backup, 500 m / 800 m radii, 50 m refresh rule) are my own choices based on the data. I did not measure whether they are optimal.
