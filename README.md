# jarvis-map-data

Map data for the iPhone app JARVIS 原付ナビ, downloaded by the app from this repository's releases. Data only -- no app code.

- `kk.pmtiles`: OpenStreetMap vector tiles (近畿〜関東). © OpenStreetMap contributors, ODbL 1.0 (https://www.openstreetmap.org/copyright).
- `terrain.pmtiles`: elevation (Terrain-RGB) from 国土地理院 基盤地図情報 数値標高モデル (出典：国土地理院).
- `car.bin*`, `buildings.bin`, `plateau.bin`, `directional-conditions.json`: the routing data (OpenStreetMap ODbL; PLATEAU buildings, 国土交通省).
- `junctions.sqlite`: junction pictures' data built from OpenStreetMap (ODbL).

`release.json` lists each file's size and sha256; `parts/` holds the files in parts under 100 MB; the workflow joins and
checks them and attaches them to the release named by `tag`.
