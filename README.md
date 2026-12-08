# Cuba — OpenStreetMap places and cities

The named places and the cities of **Cuba** (CU), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 51,270 places in 5 part(s) of this repository
- 8,988 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **33 cities**, **243 towns** and 8,712 smaller settlements, 8,988 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Artemisa | city | 22.8128 | -82.7631 |
| Banes | city | 20.9618 | -75.7229 |
| Baracoa | city | 20.3478 | -74.4969 |
| Bayamo | city | 20.3734 | -76.6494 |
| Caibarién | city | 22.5243 | -79.4719 |
| Camagüey | city | 21.3792 | -77.9184 |
| Ciego de Ávila | city | 21.8421 | -78.7600 |
| Cienfuegos | city | 22.1460 | -80.4531 |
| Colón | city | 22.7162 | -80.9052 |
| Contramaestre | city | 20.2996 | -76.2441 |
| Cárdenas | city | 23.0373 | -81.2027 |
| Florida | city | 21.5269 | -78.2258 |
| Guantánamo | city | 20.1432 | -75.2035 |
| Güines | city | 22.8371 | -82.0285 |
| Holguín | city | 20.8870 | -76.2592 |
| La Habana | city | 23.1353 | -82.3590 |
| Las Tunas | city | 20.9569 | -76.9537 |
| Manzanillo | city | 20.3454 | -77.1201 |
| Matanzas | city | 23.0469 | -81.5783 |
| Moa | city | 20.6560 | -74.9430 |
| Morón | city | 22.1067 | -78.6270 |
| Nueva Gerona | city | 21.8847 | -82.8038 |
| Nuevitas | city | 21.5465 | -77.2636 |
| Palma Soriano | city | 20.2127 | -75.9974 |
| Pinar del Río | city | 22.4167 | -83.7002 |
| Puerto Padre | city | 21.1975 | -76.6018 |
| Sagua La Grande | city | 22.8060 | -80.0720 |
| San José de las Lajas | city | 22.9614 | -82.1518 |
| Sancti Spíritus | city | 21.9276 | -79.4432 |
| Santa Clara | city | 22.4066 | -79.9651 |
| Santiago de Cuba | city | 20.0214 | -75.8295 |
| Trinidad | city | 21.8052 | -79.9845 |
| Varadero | city | 23.1496 | -81.2600 |
| Abreus | town | 22.2777 | -80.5699 |
| Agramonte | town | 22.6761 | -81.1160 |
| Aguacate | town | 22.9891 | -81.8246 |
| Aguada de Pasajeros | town | 22.3833 | -80.8482 |
| Alacranes | town | 22.7687 | -81.5686 |
| Alonso Rojas | town | 22.3241 | -83.4272 |
| Alquízar | town | 22.8048 | -82.5837 |
| Alto Songo | town | 20.1696 | -75.7053 |
| Amancio | town | 20.8276 | -77.5787 |
| Amarillas | town | 22.4768 | -80.9120 |
| Bahía Honda | town | 22.9034 | -83.1618 |
| Baire | town | 20.3100 | -76.3379 |
| Banes | town | 20.9613 | -75.7111 |
| Banes | town | 20.9627 | -75.7309 |
| Baraguá | town | 21.6923 | -78.6327 |
| Bartle | town | 21.0518 | -77.1237 |
| Bartolomé Masó | town | 20.1677 | -76.9449 |
| Batabanó | town | 22.7178 | -82.2880 |
| Bauta | town | 22.9802 | -82.5495 |
| Bejucal | town | 22.9285 | -82.3884 |
| Boca de Camarioca | town | 23.1103 | -81.3653 |
| Bolivia | town | 22.0849 | -78.3412 |
| Bolondrón | town | 22.7623 | -81.4467 |
| Boyeros | town | 23.0002 | -82.3881 |
| Buenaventura | town | 20.8631 | -76.6385 |
| Buey Arriba | town | 20.1729 | -76.7580 |
| Báez | town | 22.2169 | -79.7562 |

The other 216 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
