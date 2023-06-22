## Potential improvements

- [mmd-osm/Overpass-API: Performance optimized Overpass API fork](https://github.com/mmd-osm/Overpass-API)
  - `(changed!{changeset id})` filter
    - [Overpass-API#322 Optimize runtime and memory footprint of augmented diff queries](https://github.com/drolbr/Overpass-API/issues/322#issuecomment-450193697)
  - would at least fix client-side fallback query timeouts
  - could maybe also replace S3 JSON storage with client-side live queries, as it seems to support all large bbox and time span changesets, e.g.
    - https://dev.overpass-api.de/achavi/?changeset=134140877 - 4 s (10 deg², 215 seconds, 8674 changes)
    - https://dev.overpass-api.de/achavi/?changeset=45656403 - 38 s (35026 deg², 9 hours, 42451 changes)
- for long changesets with multiple uploads (for live adiff query per changeset):
  - cluster edit timestamps into multiple time ranges (uploads) as key-value store -> multiple queries for clusters
  - or, for changesets > 1 hour (potentially auto-close after timeout): query duration minus 1h first and see if changes_count matches 

## Potential alternatives

### Augmented diffs

- [azavea/onramp: Generate OSM augmented diffs from OSM change files without Overpass](https://github.com/azavea/onramp)
  - [OSMExpress#17 augmented diff example program](https://github.com/protomaps/OSMExpress/issues/17)
- [azavea/augdiff-pipeline: Generate Augmented Diffs of OpenStreetMap from minutely replication files.](https://github.com/azavea/augdiff-pipeline)
  - [osmesa#52 Augmented Diff Generation (comment)](https://github.com/azavea/osmesa/issues/52#issuecomment-376883115)
  - replaced by onramp?

### Databases

These are some loose links and ideas I collected over time. All would need to be evaluated if they support, or how much effort it would be to add:
- topological schema
- full history
- metadata
- minutely updates
- resolving object versions of a changeset and previous state with full history

--

- own OSM API DB schema with full history
  - cgimap?
    - [changeset download](https://wiki.openstreetmap.org/wiki/API_v0.6#Download:_GET_/api/0.6/changeset/#id/download) + [multi fetch with versions](https://wiki.openstreetmap.org/wiki/API_v0.6#Multi_fetch:_GET_/api/0.6/[nodes|ways|relations]?#parameters)
    - [way/:id/full/history - openstreetmap-website#130](https://github.com/openstreetmap/openstreetmap-website/issues/130#issuecomment-537616760) + version?
  - potential optimizations
    - gather all data in DB like in [Komzpa/fastmap](https://github.com/Komzpa/fastmap), [mmd-osm/History.sql](https://gist.github.com/mmd-osm/fff7f5620def9affd5477da6aeb419b9) ([openstreetmap-website#130](https://github.com/openstreetmap/openstreetmap-website/issues/130#issuecomment-536323119))
  - potential importers
    - osm2pgsql flex? (minutely updates!)
      - [Include object metadata using imposm? - Help and support - OpenStreetMap Community](https://community.openstreetmap.org/t/include-object-metadata-using-imposm/8813)
    - [osmium-export - pg format (PostgreSQL COPY text)](https://docs.osmcode.org/osmium/latest/osmium-export.html)
    - [osmcode/osm-postgresql-experiments](https://github.com/osmcode/osm-postgresql-experiments)
    - [MaZderMind/osm-history-renderer](https://github.com/MaZderMind/osm-history-renderer)
- Amazon Athena
  - [Querying OpenStreetMap with Amazon Athena | AWS Big Data Blog](https://aws.amazon.com/de/blogs/big-data/querying-openstreetmap-with-amazon-athena/)
  - Tables: planet, planet_history (all versions of all elements), changesets
  - https://github.com/mojodna/osm2orc#schema
- [hotosm/underpass](https://github.com/hotosm/underpass)
  - https://hotosm.github.io/underpass/pages.html
  - https://galaxy.hotosm.org/
- [GIScience/oshdb: OpenStreetMap History Analysis](https://github.com/GIScience/oshdb)
  - [oshdb#38 [WIP] Updater](https://github.com/GIScience/oshdb/issues/38)
  - [oshdb#380 [oshdb-filter] allow filtering by changeset id and (optionally) contributor id](https://github.com/GIScience/oshdb/pull/380)
- [osmlab/atlas](https://github.com/osmlab/atlas) - OSM in memory
  - https://github.com/osmlab/atlas/tree/dev/src/main/java/org/openstreetmap/atlas/geography/atlas/raw/creation#README.md
- [protomaps/OSMExpress: Fast database file format for OpenStreetMap](https://github.com/protomaps/OSMExpress)
- [igor-suhorukov/openstreetmap_h3](https://github.com/igor-suhorukov/openstreetmap_h3)
  - > OSM planet dump high performance data loader. Transform OpenStreetMap World/Region PBF dump into partitioned by H3 regions PostGIS pgsnapshot (lossless) OSM schema representation and/or into ArrowIPC/Parquet dumps
  - [How to put the whole world into a regular laptop: PostgreSQL and OpenStreetMap / Хабр](https://habr.com/ru/post/717408/)
  - [«Divide and Conquer» for OpenStreetMap world inside PostgreSQL / Хабр](https://habr.com/ru/post/717834/)
- [osmlab/osm-wayback: Embedding OSM object histories from planet-history into GeoJSON objects for historical OSM-QA-Tiles with libosmium and RocksDB](https://github.com/osmlab/osm-wayback)
  - [jenningsanderson/Historical-QA-Tile: OSM Full History OSM-QA Tiles?](https://github.com/jenningsanderson/Historical-QA-Tile)
  - [Blog von Jennings Anderson | Watching the Map Grow: State of the Map US Presentation | OpenStreetMap](http://www.openstreetmap.org/user/Jennings%20Anderson/diary/42831)
- [neo4j/neo4j: Graphs for Everyone](https://github.com/neo4j/neo4j)
  - [neo4j-contrib/osm: OSM Data Model for Neo4j](https://github.com/neo4j-contrib/osm)
- ...
