# NGM Model Exchange v2: what Revit needs, and where it comes from

`ngm-model/2` (schema `ngm-model-2.schema.json`, example `examples/ngm-model-2.example.json`) is written by the
HUB's estimator 3D View (Export > Revit exchange). This is the audit of every input of the Revit API creation
calls against the exchange: the field that carries it, or the default used when a takeoff cannot know it. A
default is listed in the element's `assumed_fields` and summed up in one `issues[]` entry with
`code: "assumed_default"`, `element`, `field`, `count` and the first 50 `ngm_ids`. The plugin should show those.

Units: decimal feet. X right, Y up, origin at the bottom-left of the sheet's page (`meta.coordinate_system`).
Heights: `levels[].elevation_ft` plus each element's offset.

## Walls: `Wall.Create(doc, curve, wallTypeId, levelId, height, offset, flip, structural)`

| Revit input | ngm-model/2 field | Source |
|---|---|---|
| curve | `start`, `end` (one wall per straight segment) | plans |
| wallTypeId | `type` (+ `thickness_ft`, `type_in_catalog`), or the family map | catalog by thickness; proposed name when none matches (assumed: `type`) |
| levelId | `level` | levels |
| height / top constraint | `top_constraint` `{kind:"level", level, offset_ft}` or `{kind:"unconnected", height_ft}`; `height_ft` | the wall mark's height; tied to the level above when it reaches it |
| offset | `base_offset_ft` | plans (0) |
| flip | `flip` (Revit's exterior face is on the left of start to end) | from `exterior_side` |
| structural | `structural` | its words (bearing, shear, concrete, CMU) or function; else false (assumed) |
| WallLocationLine | `location_line` = `wall_centerline` | the takeoff traces centerlines (assumed) |
| Function | `function` exterior, interior, foundation, retaining, unknown | its words, else the outer-ring test; unknown is flagged |
| Room Bounding | `room_bounding` | true except foundation and retaining |
| Phase Created / Demolished | `phase_created`, `phase_demolished` (names from `phases[]`; the legacy `phase` new/demo/existing stays) | the mark's created / demolished phase; demolished is null when it stays |

## Doors and windows: `NewFamilyInstance(point, symbol, host, level, NonStructural)`

| Revit input | ngm-model/2 field | Source |
|---|---|---|
| point | `point`, `offset_along_wall_ft` | the count's point, projected on its wall; a deduction with no point is spread (assumed: `point`) |
| symbol | `family`, `type`, `family_category`, `type_params {width_ft,height_ft}` | its words (3068, 36x80); typical 3'-0" x 6'-8" / 3'-0" x 4'-0" otherwise (assumed: `type_params`) |
| host | `host_wall_index` | nearest wall within 1.5 ft; none: an `opening_not_on_wall` issue, not exported |
| level | `level` | the host's |
| Sill Height / Head Height | `sill_ft`, `head_height_ft` | its words, else typical |
| FacingFlipped | `facing_flipped` | a door: its swing side; a window: the host's outside (assumed when unknown) |
| HandFlipped | `hand_flipped` = false | never on a takeoff (assumed) |
| Mark | `mark` | a D1 or W3 tag in its words, else null |
| Phase | `phase_created`, `phase_demolished` | the mark |

## Floors and ceilings: `Floor.Create(doc, loops, typeId, levelId)` and `Ceiling.Create`

| Revit input | ngm-model/2 field | Source |
|---|---|---|
| curve loops | `boundary` + `holes` | plans |
| typeId | `type` (+ `thickness_ft`) | slab words give SOG 6", else a finish type (assumed: `type`, `thickness_ft`) |
| levelId / offset | `level`, `offset_ft` | a ceiling's offset comes from the estimate's ceiling height, else 1 ft under the level above, else 9 ft (assumed) |
| structural | `structural` | slab or concrete words |

## Roofs: `NewFootPrintRoof(footprint, level, roofType)`

| Revit input | ngm-model/2 field | Source |
|---|---|---|
| footprint | `boundary` (+ `holes`) | plans (the eave line) |
| per edge DefinesSlope / SlopeAngle / overhang | `edges[] {from, to, defines_slope, slope_deg, overhang_ft}` | a hip roof at the mark's pitch, no overhang past the drawn outline (assumed: `edges`) |
| level / base offset | `level`, `offset_ft` | the wall top of its sheet |
| roof type | `type`, `thickness_ft` | assumed |

## Rooms: `NewRoom(level, UV point)`

| Revit input | ngm-model/2 field | Source |
|---|---|---|
| level, point | `level`, `point` (inside the outline) | a floor area whose label names a room |
| Name, Number | `name`, `number` | label; numbered in export order |
| Upper Limit / Limit Offset | `upper_limit`, `limit_offset_ft` | the same level, up to its ceiling (assumed when the estimate has no ceiling height) |
| boundary, area | `boundary`, `area_sf` | plans |

## Point components (lights, devices, fixtures): `NewFamilyInstance(point, symbol, level or host)`

| Revit input | ngm-model/2 field | Source |
|---|---|---|
| point, level | `point`, `level` | plans |
| category / symbol | `revit_category`, `family_hint`, `symbol` | the count's words |
| host kind | `host_kind` ceiling, wall, floor, none; `host_wall_index` for wall devices within 2 ft | symbol; nearest wall |
| elevation / offset from level | `offset_from_level_ft` | typical mounting: receptacles 1.5 ft, switches 4 ft, lights at the ceiling (assumed) |
| rotation | `rotation_deg` | the host wall's direction; else 0 (assumed) |

## Linear items: pipes, ducts, conduits, casework, model lines

| Revit input | ngm-model/2 field | Source |
|---|---|---|
| curve | `polyline` (+ `heights_ft` on roof edges), `elevation_ft` | plans |
| category | `revit_category` (Pipes, Ducts, Conduits, Casework, Railings, Structural Foundations, Generic Models, Lines) | the run's words |
| system type | `mep.system_type` | its words (hot, cold, sanitary, vent, supply air...), else a default (assumed) |
| diameter / size | `mep.diameter_ft` or `mep.width_ft` + `mep.height_ft` | a size in its words (3/4", 4 in), else the schematic size (assumed) |

## Project and phases

| Revit input | ngm-model/2 field | Source |
|---|---|---|
| Project name, address | `project.name`, `project.address` | estimate |
| units | `project.units` = ft | fixed |
| base point / survey point | `project.base_point` | the sheet's corner (assumed) |
| true north | `project.true_north_deg` = 0 | up the sheet (assumed) |
| phases | `phases[] {id, name, sequence}` (+ `order` = sequence + 1, first draft) | the project's phases, earliest first; free names (defaults Existing, New Construction); `id` null = default not saved yet |

### Phase semantics (Revit)

- An element is created in `phase_created` and optionally demolished in `phase_demolished`, which must come
  after it in `phases[]` order. Seen from a viewed phase: before its creation or after its demolition it is
  not there; in the phase it is demolished it is drawn as demolished; otherwise existing or new.
- `show_complete` follows Revit: elements demolished in the viewed phase (or before) are NOT shown.
- The Revit API cannot create phases. The plugin maps `phases[].name` to the project's phases by name. A phase
  the project lacks is not created: the user adds it in Manage > Phases (the plugin lists the missing names).
- Legacy `phase` (new, demo, existing) is still required and kept for v1 readers; readers of phases use
  `phase_created` / `phase_demolished`.

## Updating instead of duplicating

`ngm_id` is the takeoff mark id plus its path and segment (`<mark>#<path>.<segment>`, `#p<k>` a door/window
point, `#d<k>` a spread deduction, `#<k>` a component point). The same marks give the same ids on every
export. `meta.revision` hashes the content (not the time or the user), and `meta.previous_revision` is the
revision the same device exported last for the estimate. The plugin keeps `ngm_id` on each element and updates
the matching ones.

## Concepts and families

Each element carries `concept_ids` into the top-level `concepts[]` (id, code, name, category, subcategory,
unit, description, cost_code, csi_code, from_catalog, line_ids). Which Revit family and type an element becomes
is the family map's job (`ngm-family-map-1.schema.json`, default `../definitions/family-map.default.json`).
`meta.family_map_hint` names an organisation's own map when there is one.

## To the .glb of the same view (optional, since 2026-11-30)

The 3D View also exports a `.glb`, written in the frame `ngm-page-middle/1`: metres, +Y up, x right, z down the sheet, origin at the reference sheet's page middle (the building frame before the view centres it), heights absolute. An `ngm-model/2` file exported from the same view says how to get there, so a reader that loads both (the Blender add-on of phase 2) puts them in the same place. Revit does not need it and ignores it.

- `meta.coordinate_system.glb_frame` = `"ngm-page-middle/1"`, and `glb_frame_note` repeats the rule below.
- Each `sheets[]` entry carries `to_glb_frame: { offset_ft: [ax, az], y_offset_ft?, placements? }`.

A point `(X, Y)` of a piece at height `Z` (its level's `elevation_ft` plus the piece's offset) goes to:

```
x_m = (X + ax) * 0.3048
y_m = (Z + dy) * 0.3048        dy = y_offset_ft, 0 when absent
z_m = (az - Y) * 0.3048
```

with `[ax, az]` from the `sheets[]` entry whose `sheet_key` and `level` are the piece's. A sheet whose pieces sit in more than one frame lists each in `placements` by `kind` (`demo` only in models drawn with the old demolition offset; `main` the rest), and `offset_ft` is the main one. A piece with no `sheet_key` has no entry and cannot be converted. The keys are added after `meta.revision` is hashed: they never change the revision. Exact up to the 0.0001 ft the coordinates are rounded to; the hub's test `verify-export-glb-frame.test.ts` checks every wall end against the exported GLB within 1e-6 m.
