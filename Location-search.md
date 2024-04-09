We need a location search engine to find the right OpenStreetMap elements (node, way or relation).

https://wiki.openstreetmap.org/wiki/Geocoding

## Nominatim (OSM)

### Links

- https://wiki.openstreetmap.org/wiki/Nominatim
- https://nominatim.openstreetmap.org/ui/search.html

### Queries

#### Examples

```
https://nominatim.openstreetmap.org/search?addressdetails=1&limit=10&format=json
https://nominatim.openstreetmap.org/search?q=monoprix grenoble&addressdetails=1&limit=10&format=json
```

#### Data

```
{
    "place_id": 75882733,
    "licence": "Data © OpenStreetMap contributors, ODbL 1.0. http://osm.org/copyright",
    "osm_type": "way",
    "osm_id": 32520537,
    "lat": "45.1904063",
    "lon": "5.728646372820163",
    "class": "shop",
    "type": "supermarket",
    "place_rank": 30,
    "importance": 9.99999999995449e-06,
    "addresstype": "shop",
    "name": "Monoprix",
    "display_name": "Monoprix, Rue de la République, Hyper Centre, Secteur 2, Grenoble, Isère, Auvergne-Rhône-Alpes, France métropolitaine, 38000, France",
    "address": {
        "shop": "Monoprix",
        "road": "Rue de la République",
        "residential": "Hyper Centre",
        "suburb": "Secteur 2",
        "city": "Grenoble",
        "municipality": "Grenoble",
        "county": "Isère",
        "ISO3166-2-lvl6": "FR-38",
        "state": "Auvergne-Rhône-Alpes",
        "ISO3166-2-lvl4": "FR-ARA",
        "region": "France métropolitaine",
        "postcode": "38000",
        "country": "France",
        "country_code": "fr"
    },
    "boundingbox": [
        "45.1902033",
        "45.1906146",
        "5.7282055",
        "5.7288708"
    ]
}
```

### Feedback

Good
- easy to set up, no authentication
- the most well known geocoder

Bad
- not very precise, only searches on the element names
- usage policy is quite limited if the number of users grow

## Photon (Komoot)

### Links

- https://photon.komoot.io

### Queries

#### Examples

```
photon.komoot.io/api/?q=monoprix grenoble
photon.komoot.io/api/?q=monoprix grenoble&lang=fr
```

#### Data

```
{
    "geometry": {
        "coordinates": [
            5.7153387,
            45.1805534
        ],
        "type": "Point"
    },
    "type": "Feature",
    "properties": {
        "osm_id": 652825274,
        "country": "France",
        "city": "Grenoble",
        "countrycode": "FR",
        "postcode": "38000",
        "county": "Isère",
        "type": "house",
        "osm_type": "N",
        "osm_key": "shop",
        "street": "Boulevard Joseph Vallier",
        "district": "Eaux-Claires",
        "osm_value": "supermarket",
        "name": "Monoprix",
        "state": "Auvergne-Rhône-Alpes"
    }
}
```

### Feedback

Good
- fast
- always up to date with OSM data
