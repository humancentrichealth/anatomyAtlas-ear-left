# Asset status — ear_left

Copyright (c) 2026 Timothy Charles Holborn. CC BY-NC-ND 4.0.

**Alleged state only. Do not claim more or less than this page.**

| Field | Value |
|---|---|
| id | `ear_left` |
| system | sensory, vestibular |
| sex | common |
| catalog_status | `working_cad` |
| alleged | **teaching_cut** |
| visual_gate | **FAIL** |
| master_vibe | `master/production/organs/ear_left.vibe` (27116 bytes) |
| working_dir | `working/ear_left/` |
| working_10d_bytes | 708032 |
| stills_present | true |
| teaching_cut | working/ear_left/  
  stamp `20261202-151349-921057-36256-9ed69a2e`  
  HMC SHA-256 `0ad8aa429a20e0fa4dcd7926f327fa9fa7e96c9e454756f7e8d07c72e0f9bf36` |
| named_parts | pinna, external canal, tympanic membrane, middle-ear cavity, cochlea schematic, semicircular canals |
| recipe | pinna YZ-silhouette loft remesh 0.30 CC1 clay r=4.6; canal extrude; TM disc loft; middle-ear outer loft minus solid cavity, remesh 0.20 CC1 clay r=2.6; cochlea spiral extrude; 3 SCC torus lofts; coronal bisect fill_cap false. compile_emf [6,6,6]. No hollow-shell union. |
| last_reviewed | 2026-12-02 |

## Welfare claim

Named pinna, canal, drum, middle-ear air space, cochlear coil and three semicircular rings so a welfare conversation can point at hearing-aid seating, otitis media, eardrum perforation, sensorineural loss, or vestibular failure.

## Evidence

Native assembly stills (front, three-quarter, turnaround) show a peach pinna on the patient-left side, a red canal tube running medially, an ivory middle-ear mass, an amber cochlear coil, and a cyan/violet/rose gimbal of three canal rings. Native cutaway front and three-quarter open the ivory mass: a pale-gold tympanic disc sits at the canal mouth, the cavity is an unfilled subtract (fill_cap false), and the spiral plus three rings remain nameable medial to it. Pinna is a lumpy oval, not helix/antihelix/concha/lobule. Canal is a solid tube and the coronal cut leaves a gap between pinna and canal stub. Not pathology-grade. Not promoted.

## Blockers

- Visual gate is FAIL until a clinician can teach pathology overlays from the cut.
- Do not promote to distribution.
- QualiaPortal `load_emf` remount hang is a kernel issue; do not coarsen CAD for it.

## Next delta

Helix/antihelix/concha/lobule and a lateral meatus opening; canal lumen through TM into the cavity; keep the six named territories.

## History

- 2026-12-02 — R9 retry produce. EXIT=0. stamp `20261202-151349-921057-36256-9ed69a2e`. HMC SHA-256 `0ad8aa429a20e0fa4dcd7926f327fa9fa7e96c9e454756f7e8d07c72e0f9bf36`. Working `.10d` 708032 bytes. Cutaway stills copied to `working/ear_left/r9-retry/`. Alleged unchanged (**named_block_in**). Visual gate **FAIL**. Not promoted.
- 2026-12-02 — Independent supervisor R9b **teaching_cut**. Pinna and canal whole on cut front/3Q; no grey gap; six named parts pointable. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — Independent supervisor R9 **named_block_in**. Pinna uncut but coronal bisect still cuts the canal midspan; grey gap / floating stub. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — R9 retry produce. EXIT=0. stamp `20261202-151151-594613-38820-03e926c9`. HMC SHA-256 `9ed3ac49c28dc6a8878bb0573d8e78d3dd477d86b090764f832b128ff09e986e`. Working `.10d` 708032 bytes. Cutaway stills copied to `working/ear_left/r9-retry/`. Alleged unchanged (**named_block_in**). Visual gate **FAIL**. Not promoted.
- 2026-12-02 — Independent supervisor **downgraded** to **named_block_in**. Six named overlays are pointable; coronal cut severs pinna from canal (floating toy). Visual gate **FAIL**. Not promoted.
- 2026-12-02 — WP-R3-EARS teaching CAD v1 produced. Native stills opened. Producer alleged teaching_cut. Visual gate **FAIL**. EXIT=0.
- 2026-12-02 — Status log created. Alleged **block_in**. Visual gate **unreviewed**. Source vibe 4051 bytes. Working `.10d` 10368 bytes.
