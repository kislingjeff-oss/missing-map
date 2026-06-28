---
name: project-missing-map
description: "The Missing Map — SVG historical map of Quaker and Indigenous history in Iowa, with interactive version. Two HTML files in Jeff's Photos and Graphics folder."
metadata: 
  node_type: memory
  type: project
  originSessionId: 266384f6-efa7-4c15-8951-78122aaaebe3
---

# The Missing Map

**What:** A stylized SVG map titled "The Spiritual and Historical Geography Absent from Quaker Formation in Iowa." Produced as two files: a static version and a fully interactive version.

**Why:** Jeff is a Quaker activist with deep roots in Iowa. The map surfaces the history of Indigenous dispossession (Meskwaki, Ioway) that was absent from Quaker formation — specifically the history that Scattergood Friends School (Jeff's alma mater) and Iowa Quakers were shaped by but never taught. The central metaphor is the 12-Mile Walk of 1969: Scattergood students walked to Iowa City to protest the Vietnam War, crossing dispossessed Meskwaki land without awareness.

**How to apply:** When Jeff references "the map" or "Missing Map," these are the files. When adding new content, maintain the same SVG styling conventions and update both files in sync.

---

## File Locations

- Static: `C:\Users\jakis\My Drive\1 Projects\Photos and Graphics\Missing Map.html`
- Interactive: `C:\Users\jakis\My Drive\1 Projects\Photos and Graphics\Missing Map Interactive.html`

---

## SVG Coordinate System

viewBox="0 0 1600 1140". Iowa polygon: `points="127,60 1258,60 1258,608 255,608 127,60"`.

Key location coordinates:
- Fort Dodge: (552, 235)
- Des Moines: (649, 394)
- Bear Creek Meeting / Earlham: (539, 394)
- Tama County / Meskwaki Settlement: (831, 225)
- West Branch / Scattergood: (1180, 380)
- Iowa City / GPAS Hub: (1004, 380)
- Iowa Home / Gt. Nemaha boarding school: (52, 408)

---

## Map Elements

**Location markers** (circles, text-anchor varies by side):
- Standard node: font-size 20 bold for name, 15 for first sub-line, 13 italic for second sub-line
- Iowa City and West Branch use larger circles (r=17–18) and font-size 24

**Des Moines text** goes RIGHT (text-anchor="start", x=678) to avoid Bear Creek Meeting text on the left.

**Bear Creek Meeting** text goes LEFT (text-anchor="end", x=504).

**Paths:**
- Path of Removal (red dashed): `M 580,506 C 550,556 478,570 400,626 C 380,638 358,660 340,690` — starts BELOW the Ioway/Meskwaki label. Dates 1836–1845.
- 94-Mile Walk (gold): `M 649,394 C 622,352 588,284 554,240`
- 12-Mile Walk (blue): `M 1162,380 L 1021,380`

**Ioway / and Meskwaki label** (at head of removal path):
- "Ioway": x=580, y=470, text-anchor="middle", font-size=20, bold, red
- "and Meskwaki": x=580, y=490, text-anchor="middle", font-size=15, italic, red

**Scattergood annotation box**: x=1035, y=82, width=215, height=204. Contains school history, Hub lodging, and Paula Palmer 2019 section.

---

## Key Historical Content

- **Meskwaki**: Removed to Kansas 1842–1845 under Treaty of 1842. Bought back Tama County land starting 1856. Now a sovereign nation (~7,000 acres, ~1,400 members).
- **Ioway (Báxoje)**: Removed ~1836 to Great Nemaha Agency (NE/KS border). Quakers ran "Iowa Home" school there.
- **Grant Peace Policy 1869–1882**: Quakers administered Indigenous affairs across Great Plains, ran 30+ boarding schools.
- **94-Mile Walk, 2018**: First Nation-Farmer Climate Unity March, Des Moines to Fort Dodge, along Dakota Access Pipeline route. Jeff participated.
- **12-Mile Walk, 1969**: Scattergood students to Iowa City, anti-Vietnam War protest. Crossed Meskwaki land without awareness — the map's origin story.
- **Paula Palmer, 2019**: Brought "Toward Right Relationship with Native Peoples" ministry to Des Moines (presentations) and Scattergood (film on Quaker Indian Boarding Schools + workshops).
- **Bear Creek Meeting, Earlham**: Quaker meeting in Madison County. Prairie Awakening: annual Indigenous celebration held there.
- **GPAS Urban Resilience Hub, Iowa City**: Led by Sikowis Nobiss (Great Plains Action Society). Decolonial Repair Network (DRN) created by Sikowis Nobiss and Eric Anglada supports it. Jeff is on DRN planning committee.
- **Scattergood 2026**: Provides lodging for Hub volunteers.

---

## Interactive Version Features

- Click any marker or path → side panel with historical detail (10 locations, each with 2–4 sections)
- Hover → warm gold tint on hit targets
- Category filters: All / Indigenous History / Quaker History / Active Solidarity / Removals — pulse rings highlight matching locations
- Zoom/pan via scroll wheel, drag, pinch-to-zoom, and +/− buttons
- Prev/Next navigation between location panels
