# Preparing a floorplan

AMR-Hub includes a floorplan extractor that converts a **labelled DXF** into
the room, wall, and door geometry used by the simulation. The extractor works
with local Cartesian coordinates; it does not require a geographic coordinate
reference system. Its output uses metres.

> **Keep sensitive data in the TRE.** Hospital floorplans can be sensitive.
> Process them in the appropriate Trusted Research Environment, and do not
> commit real floorplans, patient data, secrets, or large files to this
> repository.

## What you need

- A DXF containing room boundary linework and room labels on identifiable
  layers.
- A YAML extraction configuration describing those layers, the source
  coordinate units, and any floor-specific filtering or corrections.
- The AMR-Hub repository and its Python development dependencies.

The extractor currently reads DXF files. For DWG files, the repository's
[CADFlow workflow](https://github.com/UCL-ARC/amr-hub/tree/main/docker/cadflow)
includes a DWG-to-DXF conversion stage, then processes the DXF into GeoPackage.
That GeoPackage is not the simulation YAML; use the DXF from the conversion
stage as input to the floorplan extractor described here.

## 1. Prepare the DXF

Before extraction, identify the CAD layers containing:

- room boundary linework;
- room labels and the text field containing each label;
- door symbols, if the plan contains them.

The extractor polygonises the room boundary linework and attaches labels to
the resulting room polygons. A label should identify one room unambiguously.
Door symbols may contain arcs, frames, or leaf geometry; the extractor projects
them onto room boundaries to produce canonical door openings.

## 2. Configure extraction

Create a YAML configuration file. The `spatial_units` and `polygons` sections
are required; other sections are optional. For example:

```yaml
spatial_units:
  source_unit: millimetres
  units_per_metre: 1000.0

polygons:
  polygon_layer_name: "ROOM_BOUNDARIES"
  label_layer_name: "ROOM_LABELS"
  polygon_label_column: "Text"
  polygon_label_target: "room_numbers"
  floor_filter: "E02"
  excluded_room_numbers: []

doors:
  layer_name: "Internal doors"
  entity_col: "EntityHandle"
  out_col: "doors"
  predicate: "intersects"

shared_walls:
  enabled: true
  min_gap: 50.0
  max_gap: 250.0
  angle_tolerance_degrees: 2.0
  min_overlap_ratio: 0.5
  min_overlap_length: 150.0
  canonical_line: "midline"
```

Change the layer names and label column to match the DXF. Set
`units_per_metre` to the conversion factor from the DXF's coordinate units to
metres (for example, `1000.0` for millimetres or `1.0` for metres). The
extractor does not infer units from coordinate values: unitless configurations
are rejected.

Polygon splits, additions, and merges can be configured when the source
geometry needs explicit corrections. The optional `open_boundaries` section
describes room pairs that share an opening but have no physical wall. Refer to
the [full extraction guide](https://github.com/UCL-ARC/amr-hub/blob/main/python-code/docs/floorplan_extraction.md)
for all configuration options and examples.

## 3. Run the extractor

From the repository's `python-code` directory, install the development
dependencies if needed, then run:

```sh
uv sync --group dev
uv run python ../examples/floorplan_extraction.py \
  --dxf path/to/floorplan.dxf \
  --config path/to/config.yaml \
  --output path/to/output.yaml \
  --diagnostic path/to/output_diagnostic.png \
  --building-name "Example Hospital" \
  --building-address "Example address" \
  --floor-level 0
```

The command writes the simulation geometry YAML and a diagnostic PNG. Output
directories are created when needed. The building name, address, and floor
level options set the model identity in the output.

## 4. Review the results

Inspect the diagnostic image before using the output. Check that:

- room polygons and labels match the source plan;
- adjacent room boundaries are aligned as expected;
- physical door openings are placed on the correct boundaries;
- configured open boundaries appear in the intended locations.

The extractor reports rooms that need review, such as unlabelled or ambiguously
labelled geometry, and records door/shared-wall diagnostics. Resolve warnings
and geometry issues in the source DXF or extraction configuration, then rerun
and review the output.

## Output format

The generated YAML uses schema version 1 and records that coordinates are in
metres, along with the source-unit conversion provenance. A simplified example
is:

```yaml
schema_version: 1
coordinate_unit: m
coordinate_provenance:
  source_unit: millimetres
  units_per_metre: 1000.0
building:
  name: Example Hospital
  address: Example address
  floors:
    - level: 0
      rooms:
        - name: ROOM_A
          walls:
            - [0.0, 0.0, 4.0, 0.0]
          doors:
            - [4.0, 1.0, 4.0, 2.0]
```

Coordinates are line segments in the form `[x1, y1, x2, y2]`. Walls and doors
are represented by centrelines; physical wall thickness is applied by the
simulation. Door segments lie on room boundaries and are removed from the
physical wall segments. Shared doors are repeated in each connected room so
the simulation can determine room connectivity. When configured, open
boundaries are also emitted separately as `openings`.

Use the resulting YAML as the building geometry input for a simulation
configuration. See the [simulation documentation](https://amr-hub.readthedocs.io/)
and the [floorplan extraction guide](https://github.com/UCL-ARC/amr-hub/blob/main/python-code/docs/floorplan_extraction.md)
for the detailed schema and integration instructions.
