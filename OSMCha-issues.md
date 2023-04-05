# OSMCha issues related to Overpass

## Object versions in multiple diffs -> wrong comparison

- [#230 Multiple object versions in one changeset](https://github.com/mapbox/osmcha-frontend/issues/230)

## Overlapping Changesets

- [changeset-map#102 Features from other changesets](https://github.com/osmlab/changeset-map/issues/102)
- [#265 Edits seem to be grouped into changesets incorrectly](https://github.com/mapbox/osmcha-frontend/issues/265)
- [#467 diff is combining multiple changesets, skipping an object version in the diff](https://github.com/mapbox/osmcha-frontend/issues/467)
- [#492 OSMCha mixes changes of multiple changesets in one](https://github.com/mapbox/osmcha-frontend/issues/492)
- [#604 OSMCha shows features and tags not edited in the selected changeset](https://github.com/mapbox/osmcha-frontend/issues/604)

## Large bbox

### No S3 JSON for older changesets (< March 1, 2017 ?)

- [changeset-map#91 Can't display every changeset](https://github.com/osmlab/changeset-map/issues/91)

### 403 - AccessDenied

- [#416 Changesets covering a large area will not load](https://github.com/mapbox/osmcha-frontend/issues/416)
- [#480 Access denied when accessing certain changesets](https://github.com/mapbox/osmcha-frontend/issues/480)

### Empty elements

- [#529 overpass.maptime.in aborts very often now: out of memory](https://github.com/mapbox/osmcha-frontend/issues/529)
- [#548 Some changesets claim to have no changes](https://github.com/mapbox/osmcha-frontend/issues/548)
- [#629 Changes with large bounding boxes incorrectly showing no changes (due to a timeout in the underlying information source)](https://github.com/mapbox/osmcha-frontend/issues/629)
- [#650 Empty elements in S3 JSON for large bbox changesets](https://github.com/mapbox/osmcha-frontend/issues/650)
- only relation changes: no bbox in changeset -> world-wide bbox in JSON, e.g. [133929637](https://osmcha.org/changesets/133929637/?filters=%7B%22ids%22:[%7B%22label%22:%22133929637%22,%22value%22:%22133929637%22%7D],%22date__gte%22:[%7B%22label%22:%22%22,%22value%22:%22%22%7D]%7D) ([OSM](https://www.openstreetmap.org/changeset/133929637))

### + multiple uploads / long open = missing elements

- [#651 Missing changes in long open/multi-upload, large bbox changesets](https://github.com/mapbox/osmcha-frontend/issues/651)

## Error: Cannot read properties of undefined 

- [#615 "Map failed" when attempting to view specific changeset](https://github.com/mapbox/osmcha-frontend/issues/615)
- [#646 Changeset breaks OSMCha](https://github.com/mapbox/osmcha-frontend/issues/646)
