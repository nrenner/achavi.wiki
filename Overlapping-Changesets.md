## Changesets metadata dump DB setup

Some random notes:

* http://planet.openstreetmap.org/planet/changesets-latest.osm.bz2
* https://github.com/ToeBee/ChangesetMD

* Peek into file  

        bzcat changesets-latest.osm.bz2 | head

### Only import changesets also available in Overpass attic

* Start of Attic Data  
 * http://overpass-api.de/api/augmented_diff?id=4  
 -> 1. changeset: 13078698 (timestamp="2012-09-12T06:59:59Z")
 * [date:"2012-06-02T13:24:35Z"]; (https://github.com/drolbr/Overpass-API/issues/199)

* fake starting point for incremental import  
    ```
     INSERT into osm_changeset
     (id, user_id, created_at, min_lat, max_lat, min_lon, max_lon, closed_at, open, num_changes, user_name, tags)
     values (13078698,null,null,null,null,null,null,null,null,null,null,null)
    ```
* incremental import  

        python changesetmd.py -d <dbname> -u <dbuser> -i -f changesets-latest.osm.bz2

* pk + indices need to be created manually (see ChangesetMD code) when no initial create (-c) import

### bbox geometry column

```
ALTER TABLE osm_changeset ADD COLUMN bbox geometry;
update osm_changeset set bbox = ST_MakeEnvelope(min_lon, min_lat, max_lon, max_lat, 4326);
CREATE INDEX bbox_idx ON osm_changeset USING GIST ( bbox );
```
