# osm-lodging-tiles

Per-degree lodging POI tiles cut from OpenStreetMap (Geofabrik country
extracts), published as release assets for direct consumption by the RBE_tool
browser extension's lodging layer — no Overpass round-trips.

Each `lodging_<country>_nXX_eYYY.json.gz` asset is gzipped JSON in Overpass's
response shape (`{"elements": [{type, id, lat|center, tags}]}`), covering the
one-degree cell named by its south-west corner. `lodging_manifest.json` lists
every tile with bbox, size, md5, and POI count. Tourism classes:
hotel, guest_house, hostel, apartment, motel, chalet, alpine_hut, camp_site.

**Data © OpenStreetMap contributors, ODbL 1.0**
(https://www.openstreetmap.org/copyright). This repository redistributes a
Produced Work derived from OSM data via Geofabrik extracts; anything you build
on it must carry the same attribution.

Built by `lodging.py` in the (private) road-levels-mirror repo from archived
Geofabrik originals; the release tag records the vintage.
