# BLENDER → ROBLOX | AGENT RULES

# 0. ENTRY
BEFORE modeling/export/import:
READ docs/BLENDER_ROBLOX_AGENT_COMPACT.md
READ project instructions
CHECK Blender/Studio/MCP versions + available tools
IF docs conflict with current Roblox docs -> Roblox docs win
NO bulk export before 1 pilot asset passes Studio validation

# 1. PIPELINE
Plan
 -> modular Blender scene
 -> clean geometry + UV
 -> bake textures
 -> export FBX (default) / GLB (tested alternative) / OBJ (simple geometry)
 -> Roblox Studio Importer
 -> inspect Explorer + viewport
 -> fix errors
 -> validate
 -> batch export/import

# 2. BLENDER SCENE
Axes: Blender Z-up; Roblox Y-up
Units: project-consistent; validate with known-size cube
Scale: keep object scale consistent; apply transforms as required
Collections:
  Buildings/
  Roads/
  Props/
  Vegetation/
  Terrain/
  Collision/
Names: unique + stable (building_house_01)
Export selection only; exclude cameras/lights/references/test rigs
Keep assets modular; NEVER export whole map as one mesh

# 3. GEOMETRY
Before export:
  remove duplicates / loose / hidden / internal faces
  fix normals
  check scale / rotation / origin / pivot
  apply required modifiers; preserve editable source
  triangulate/check final topology
  split oversized meshes
  create simplified collision meshes
Reference limits (verify current docs): 20k triangles/mesh; 2048 studs/axis

# 4. MATERIALS / TEXTURES
Blender procedural nodes != Roblox materials
Complex material -> UV unwrap -> bake to image
Bake:
  Cycles
  Image Texture node exists + active target
  Diffuse bake: Color ON; Direct OFF; Indirect OFF (color-only bake)
  inspect seams / distortion / bleed
  save PNG externally
  keep texture files beside export
UV:
  UV space 0..1
  no accidental overlap
  padding between islands
  atlas for shared materials
PBR -> Roblox SurfaceAppearance:
  ColorMap      <- albedo
  NormalMap     <- tangent-space normal (OpenGL convention)
  RoughnessMap  <- grayscale roughness
  MetalnessMap  <- grayscale metalness
  EmissiveMaskContent <- grayscale emissive mask
Do not pack separate maps into one image unless Roblox's current spec explicitly requires it.
Texture size: smallest that holds up at gameplay distance.

# 5. FBX EXPORT (DEFAULT)
Blender > File > Export > FBX
  Selected Objects = ON
  Path Mode = Copy
  Embed Textures = ON
  Apply Scalings = FBX Unit Scale
  Forward/Up = set per current Roblox workflow; verify with pilot
  static asset: Bake Animation = OFF
  rig: Add Leaf Bones = OFF
Do not guess axis settings. Pilot-test orientation + scale first.
Keep external texture backups even when embedding.

# 6. ROBLOX IMPORT
Studio > File > Import
Inspect preview/warnings before import.
Modular environment defaults:
  Merge Meshes = OFF
  preserve scene positions only when needed
  Import Only as Model = based on desired hierarchy
Verify:
  scale + orientation
  Explorer hierarchy
  pivots
  materials/textures
  collisions
FBX/GLB hierarchy may differ -> inspect actual result; don't assume fixed paths.

# 7. TEXTURE FAILURE
No texture?
  -> confirm image saved
  -> confirm active Image Texture bake target
  -> FBX Path Mode=Copy + Embed Textures=ON
  -> import image via Asset Manager if needed
  -> PBR: add SurfaceAppearance + assign map asset IDs
  -> check UV + normal-map convention

# 8. STUDIO -> BLENDER (REVERSE)
Export selected Studio geometry (OBJ for simple geometry/material)
Keep OBJ + MTL + image files together
Import OBJ; check MTL paths/materials
Pivot/offset wrong? inspect coordinates before changing origin
Terrain / SurfaceAppearance / decals / native materials may not survive
Community add-ons (e.g. Roblox PBR Solution) = unverified; inspect code + test copy

# 9. COMMON ERRORS
No color      -> UV + bake + save image
Missing image -> Copy + Embed; check paths; Asset Manager fallback
Wrong scale   -> known-size cube; FBX Unit Scale
Wrong rotation-> test Forward/Up + Importer World axes
Merged parts  -> Merge Meshes OFF; export modules separately
Bad hierarchy -> inspect Explorer; adapt scripts
Missing faces -> fix normals
Texture seams -> UV padding + island review
High poly     -> simplify/split in Blender
Bad pivot     -> inspect coordinates before Set Origin

# 10. PERFORMANCE
Reuse meshes for repeated props
Modular buildings/roads/sidewalks
No giant single map mesh
Simplify collisions
Remove hidden/internal/duplicate geometry
Reuse materials/atlases where appropriate
Use LOD / RenderFidelity / Streaming only when suitable + tested
Test at gameplay camera distance + target graphics quality

# 11. BATCH RULE
For each asset record:
  name, source, export_file, dimensions, triangles,
  UV_status, texture_maps, collision, version, Studio_test
Export -> temp/
Studio validation PASS -> validated/
FAIL -> stop batch; log reproducible error; fix pipeline
Never mark PASS without visual Studio inspection.

# 12. ACCEPTANCE GATE
PASS only if:
  geometry clean
  scale + axes correct
  UV valid
  textures visible
  hierarchy + names correct
  collision tested
  visual checked in Studio

# REFERENCES
Roblox Blender: https://create.roblox.com/docs/art/blender
Importer: https://create.roblox.com/docs/studio/importer
Export requirements: https://create.roblox.com/docs/art/modeling/export-requirements
Texture specs: https://create.roblox.com/docs/art/modeling/texture-specifications
Assign textures: https://create.roblox.com/docs/art/modeling/assign-textures
SurfaceAppearance: https://create.roblox.com/docs/art/modeling/surface-appearance
Mesh specs: https://create.roblox.com/docs/art/modeling/specifications
Blender Cycles bake: https://docs.blender.org/manual/en/dev/render/cycles/baking.html
Video: https://www.youtube.com/watch?v=T-CkEYxdwIM
Video: https://www.youtube.com/watch?v=daxc17ab32w

# MAINTENANCE
Recheck current Roblox limits/options before each project.
Update this file when workflow changes.
