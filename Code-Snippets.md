### Scan and attack longinactive players
assuming longinactive players have no defence
```python
fleetcap = 10 - len(empire.get_fleet()) 
while fleetcap < 10:
    for planet in empire.get_galaxy(coordinates(randint(1,6), randint(1,499))):
        if planet.status == status.longinactive:
            empire.send_fleet(mission=mission.attack,
                              id= empire.get_id_by_planet_name('Main_Planet'),
                              where=planet.coordinates,
                              ships=[ships.large_transporter(25), ships.cruiser(1)])
            fleetcap += 1
```

### Sell your deuterium on the market by 1M at peace for 1,5M
```python
for id in empire.get_planet_ids():
    deuterium = empire.get_resources(id).deuterium
    offers = int(deuterium / 1000000)
    for offer in range(offers):
        if empire.submit_marketplace(resources(deuterium=1000000), 
                                     resources(crystal=1500000), id):
            continue
        else:
            print('Market offer failed')
empire.collect_marketplace()
```
### send expeditions
```python
for expedition in range(4):
    empire.send_fleet(mission=mission.expedition,
                      id=empire.get_id_by_planet_name('Main_Planet'),
                      where=coordinates(randint(1, 6), randint(1, 499), 16),
                      ships=[ships.explorer(100), ships.large_transporter(200)],
                      holdingtime=1)
```

### build mines routine
```python
for id in empire.get_planet_ids():
    supply = empire.get_supply(id)
    res = empire.get_resources(id)
    if supply.crystal_mine.is_possible:
        empire.build(buildings.crystal_mine, id)
    if resources.energy < 0 and not supply.solar_plant.is_possible:
        empire.build(buildings.solar_satellite(100), id)
    else:
        empire.build(buildings.solar_plant, id)
```


