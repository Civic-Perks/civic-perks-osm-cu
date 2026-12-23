# Cuba — OpenStreetMap places and cities

The named places and the cities of **Cuba** (CU), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 103,022 places in 9 part(s) of this repository
- 8,988 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 12,178 transport stops and 779 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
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
| Banes | town | 20.9608 | -75.7127 |
| Banes | town | 20.9618 | -75.7288 |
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
| Báguanos | town | 20.7521 | -76.0260 |
| Cabaiguán | town | 22.0796 | -79.4996 |
| Cabañas | town | 22.9790 | -82.9225 |
| Cabezas | town | 22.8426 | -81.6793 |
| Cacocum | town | 20.7400 | -76.3257 |
| Caimanera | town | 19.9911 | -75.1507 |
| Caimito | town | 22.9516 | -82.5938 |
| Calabazar de Sagua | town | 22.6461 | -79.8966 |
| Calimete | town | 22.5357 | -80.9055 |
| Calixto | town | 20.9220 | -76.8674 |
| Camajuaní | town | 22.4682 | -79.7239 |
| Camalote | town | 21.3726 | -77.1476 |
| Campechuela | town | 20.2354 | -77.2822 |
| Campo Florido | town | 23.1191 | -82.1265 |
| Candelaria | town | 22.7410 | -82.9576 |
| Carlos Rojas | town | 22.8626 | -81.1891 |
| Cartagena | town | 22.4261 | -80.4587 |
| Cascajal | town | 22.6682 | -80.5291 |
| Cascorro | town | 21.1961 | -77.4545 |
| Casilda | town | 21.7604 | -79.9905 |
| Castillo de Jagua | town | 22.0651 | -80.4641 |
| Catalina de Güines | town | 22.9265 | -81.9797 |
| Cauto Cristo | town | 20.5563 | -76.4741 |
| Cayo Coco | town | 22.5078 | -78.3670 |
| Cayo Cruz | town | 22.2362 | -77.8218 |
| Cayo Guillermo | town | 22.5964 | -78.6617 |
| Cayo Largo del Sur | town | 21.6247 | -81.5640 |
| Cayo Mambí | town | 20.6650 | -75.2659 |
| Cayo Paredón Grande | town | 22.4753 | -78.1613 |
| Cayo Santa María | town | 22.6537 | -79.0511 |
| Ceballos | town | 21.9519 | -78.7401 |
| Chambas | town | 22.1940 | -78.9111 |
| Chivirico | town | 19.9700 | -76.4071 |
| Ciego Montero | town | 22.3414 | -80.4018 |
| Cifuentes | town | 22.6445 | -80.0465 |
| Ciro Redondo | town | 22.0141 | -78.7050 |
| Colombia | town | 20.9842 | -77.4252 |
| Comunidad Turiguanó | town | 22.2716 | -78.5453 |
| Consolación del Sur | town | 22.5040 | -83.5155 |
| Corralillo | town | 22.9819 | -80.5856 |
| Cotorro | town | 23.0446 | -82.2690 |
| Covadonga | town | 22.2695 | -80.8682 |
| Cristino Naranjo | town | 20.7498 | -76.3826 |
| Cruce de los Baños | town | 20.1536 | -76.2563 |
| Cruces | town | 22.3429 | -80.2728 |
| Cueto | town | 20.6455 | -75.9366 |
| Cumanayagua | town | 22.1494 | -80.2021 |
| Céspedes | town | 21.5766 | -78.2784 |
| Delicias | town | 21.1731 | -76.5585 |
| Dos Caminos | town | 20.1851 | -75.7885 |
| El Caney | town | 20.0562 | -75.7717 |
| El Cobre | town | 20.0479 | -75.9455 |
| El Cristo | town | 20.1142 | -75.7501 |
| El Salvador | town | 20.2190 | -75.2321 |
| Encrucijada | town | 22.6194 | -79.8667 |
| Entronque de Herradura | town | 22.5750 | -83.4556 |
| Esmeralda | town | 21.8513 | -78.1155 |
| Esperanza | town | 22.4452 | -80.0969 |
| Falla | town | 22.1713 | -78.7853 |
| Florencia | town | 22.1464 | -78.9741 |
| Fomento | town | 22.1036 | -79.7194 |
| Gaspar | town | 21.7369 | -78.5460 |
| Gibara | town | 21.1101 | -76.1273 |
| Guanabacoa | town | 23.1255 | -82.3049 |
| Guanabo | town | 23.1692 | -82.1409 |
| Guanajay | town | 22.9266 | -82.6887 |
| Guane | town | 22.2020 | -84.0829 |
| Guardalavaca | town | 21.1181 | -75.8350 |
| Guaro | town | 20.6714 | -75.7768 |
| Guasimal | town | 21.7401 | -79.4637 |
| Guatemala | town | 20.7580 | -75.6516 |
| Guayos | town | 22.0506 | -79.4611 |
| Guisa | town | 20.2555 | -76.5392 |
| Guáimaro | town | 21.0542 | -77.3491 |
| Güira de Melena | town | 22.7933 | -82.5073 |
| Herradura | town | 22.5159 | -83.4144 |
| Imías | town | 20.0699 | -74.6325 |
| Isabel Rubio | town | 22.1647 | -84.0977 |
| Jagüey Grande | town | 22.5268 | -81.1287 |
| Jamaica | town | 20.1921 | -75.1440 |
| Jaronú | town | 21.8235 | -77.9565 |
| Jaruco | town | 23.0432 | -82.0084 |
| Jatibonico | town | 21.9422 | -79.1714 |
| Jesús Menéndez | town | 21.1608 | -76.4779 |
| Jicotea | town | 21.8827 | -78.8617 |
| Jiguaní | town | 20.3701 | -76.4272 |
| Jimaguayú | town | 21.2424 | -77.8266 |
| Jobabo | town | 20.9065 | -77.2874 |
| Jovellanos | town | 22.8052 | -81.1968 |
| Juan Gualberto Gómez | town | 22.8623 | -81.5502 |
| La Coloma | town | 22.2424 | -83.5722 |
| La Fe | town | 21.7437 | -82.7557 |
| La Jagua | town | 20.9056 | -77.9171 |
| La Maya | town | 20.1684 | -75.6476 |
| La Máquina | town | 20.1911 | -74.2269 |
| La Palma | town | 22.7481 | -83.5546 |
| La Salud | town | 22.8732 | -82.4219 |
| La Sierpe | town | 21.7729 | -79.2698 |
| Lajas | town | 22.4157 | -80.2943 |
| Las Cañas | town | 22.8055 | -82.7092 |
| Limonar | town | 22.9534 | -81.4109 |
| Los Arabos | town | 22.7300 | -80.7213 |
| Los Palacios | town | 22.5854 | -83.2481 |
| Los Reynaldos | town | 20.1854 | -75.4904 |
| Lugareño | town | 21.5494 | -77.4709 |
| López Peña | town | 22.6307 | -83.1693 |
| Mabay | town | 20.3468 | -76.7770 |
| Maceo | town | 20.7487 | -76.4970 |
| Madruga | town | 22.9099 | -81.8564 |
| Majagua | town | 21.9140 | -79.0014 |
| Majibacoa | town | 20.9029 | -76.7795 |
| Manacas | town | 22.6003 | -80.3371 |
| Managua | town | 22.9732 | -82.2899 |
| Manatí | town | 21.3139 | -76.9372 |
| Mangos de Baraguá | town | 20.4633 | -75.9703 |
| Manguito | town | 22.5870 | -80.9142 |
| Manicaragua | town | 22.1502 | -79.9767 |
| Mantua | town | 22.2908 | -84.2819 |
| Manuel Lazo | town | 21.9832 | -84.2175 |
| Manuel Tames | town | 20.1784 | -75.0560 |
| Marcané | town | 20.5674 | -75.9441 |
| Mariel | town | 22.9891 | -82.7544 |
| Martí | town | 22.9451 | -80.9168 |
| Mataguá | town | 22.2371 | -79.9998 |
| Mayajigua | town | 22.2452 | -79.0724 |
| Mayarí | town | 20.6552 | -75.6763 |
| Mayarí Arriba | town | 20.4153 | -75.5334 |
| Media Luna | town | 20.1473 | -77.4358 |
| Melena del Sur | town | 22.7879 | -82.1514 |
| Mella | town | 20.3662 | -75.9091 |
| Meneses | town | 22.2561 | -79.2619 |
| Minas | town | 21.4861 | -77.6110 |
| Minas de Matahambre | town | 22.5891 | -83.9424 |
| Mir | town | 20.7815 | -76.6348 |
| Máximo Gómez | town | 22.3850 | -78.7802 |
| Máximo Gómez | town | 22.9016 | -81.0323 |
| Najasa | town | 21.0735 | -77.7462 |
| Nicaro - Levisa | town | 20.6648 | -75.5418 |
| Niceto Pérez | town | 20.1169 | -75.3281 |
| Niquero | town | 20.0477 | -77.5843 |
| Nueva Paz | town | 22.7623 | -81.7563 |
| Palenque de Yateras | town | 20.3644 | -74.9698 |
| Palmarito de Cauto | town | 20.3209 | -75.9193 |
| Palmira | town | 22.2415 | -80.3931 |
| Palos | town | 22.7950 | -81.7429 |
| Paso Quemado | town | 22.5794 | -83.3075 |
| Pedro Ballester | town | 21.9220 | -78.3197 |
| Pedro Betancourt | town | 22.7264 | -81.2926 |
| Perico | town | 22.7703 | -81.0188 |
| Pilotos | town | 22.5324 | -83.6145 |
| Pilón | town | 19.9032 | -77.3269 |
| Placetas | town | 22.3141 | -79.6534 |
| Playa Baracoa | town | 23.0496 | -82.5734 |
| Playa Guardalavaca | town | 21.1138 | -75.8435 |
| Playa Larga | town | 22.2850 | -81.2042 |
| Playa Santa Lucía | town | 21.5563 | -77.0430 |
| Primero de Enero | town | 21.9454 | -78.4294 |
| Puerto Esperanza | town | 22.7715 | -83.7315 |
| Punta Alegre | town | 22.3797 | -78.8204 |
| Punta Brava | town | 23.0173 | -82.4982 |
| Quemado de Güines | town | 22.7874 | -80.2530 |
| Quiebrahacha | town | 22.9705 | -82.8185 |
| Quivicán | town | 22.8232 | -82.3553 |
| Rafael Freyre | town | 21.0323 | -75.9958 |
| Rancho Veloz | town | 22.8804 | -80.3911 |
| Ranchuelo | town | 22.3752 | -80.1491 |
| Regla | town | 23.1269 | -82.3322 |
| Remedios | town | 22.4950 | -79.5449 |
| Rodas | town | 22.3378 | -80.5548 |
| Río Cauto | town | 20.5592 | -76.9165 |
| Sagua de Tánamo | town | 20.5838 | -75.2402 |
| San Andrés | town | 20.9769 | -76.4407 |
| San Antonio de las Vegas | town | 22.8528 | -82.2574 |
| San Antonio de los Baños | town | 22.8889 | -82.5045 |
| San Antonio del Sur | town | 20.0573 | -74.8091 |
| San Cristóbal | town | 22.7155 | -83.0453 |
| San Diego de los Baños | town | 22.6457 | -83.3711 |
| San Diego del Valle | town | 22.5486 | -80.0969 |
| San Fernando de Camarones | town | 22.2470 | -80.2956 |
| San Germán | town | 20.5983 | -76.1347 |
| San José de los Ramos | town | 22.7997 | -80.7724 |
| San Juan de los Yeras | town | 22.3329 | -80.1056 |
| San Juan y Martínez | town | 22.2819 | -83.8379 |
| San Luis | town | 20.1868 | -75.8507 |
| San Luis | town | 22.2782 | -83.7610 |
| San Nicolás | town | 22.7849 | -81.9171 |
| Sandino | town | 22.0796 | -84.2033 |
| Santa Cruz de los Pinos | town | 22.6828 | -83.1217 |
| Santa Cruz del Norte | town | 23.1534 | -81.9226 |
| Santa Cruz del Sur | town | 20.7160 | -77.9960 |
| Santa Lucía | town | 22.6667 | -83.9668 |
| Santa Marta | town | 23.1227 | -81.2906 |
| Santa Rita | town | 20.3331 | -76.4802 |
| Santiago de las Vegas | town | 22.9688 | -82.3876 |
| Santo Domingo | town | 22.5849 | -80.2417 |
| Senado | town | 21.5470 | -77.5971 |
| Sibanicú | town | 21.2349 | -77.5243 |
| Sola | town | 21.6747 | -77.6807 |
| Surgidero de Batabanó | town | 22.6863 | -82.2947 |
| Tacajó | town | 20.8470 | -75.9443 |
| Taguasco | town | 22.0024 | -79.2630 |
| Tamarindo | town | 22.1174 | -78.9092 |
| Torriente | town | 22.5890 | -81.2426 |
| Unión de Reyes | town | 22.7964 | -81.5381 |
| Vado del Yeso | town | 20.6685 | -76.8861 |
| Veguitas | town | 20.3127 | -76.9054 |
| Velasco | town | 21.0852 | -76.3487 |
| Venezuela | town | 21.7394 | -78.7956 |
| Vertientes | town | 21.2586 | -78.1499 |
| Viñales | town | 22.6165 | -83.7090 |
| Vueltas | town | 22.5162 | -79.7013 |
| Vázquez | town | 21.1400 | -76.7301 |
| Yaguajay | town | 22.3263 | -79.2356 |
| Yara | town | 20.2718 | -76.9537 |
| Zaza del Medio | town | 21.9953 | -79.3687 |
| Zulueta | town | 22.3672 | -79.5706 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
