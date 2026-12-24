# The Missing Map

**The Spiritual and Historical Geography Absent from Quaker Formation in Iowa**

An interactive map of the Indigenous and Quaker history of Iowa that Iowa Quakers were shaped by but rarely taught: the removal of the Ioway and Meskwaki peoples, Quaker-run Indian boarding schools, and the present-day work of solidarity and repair.

The map grew out of the **12-Mile Walk of 1969**. Students from Scattergood Friends School walked from West Branch to Iowa City to protest the Vietnam War. On the way they crossed land taken from the Meskwaki, and none of them knew it. The map shows the history that was missing from that walk.

## View the map

- **Online:** <https://kislingjeff-oss.github.io/missing-map/>
- **Locally:** download or clone the repository and open `index.html` in any modern browser. No install, build step, or internet connection is needed.

### How to use it

| Action | What happens |
| --- | --- |
| Click a marker, box or path | Opens a panel below the map with the history of that place |
| Prev / Next | Steps through the panels in order |
| Filter buttons | Highlight one theme: Indigenous History, Quaker History, Active Solidarity, or Removals |
| Scroll wheel, pinch, or + / − | Zoom |
| Drag | Pan |

## What's on the map

**Places**

- **Tama County / Meskwaki Settlement.** The Meskwaki were removed to Kansas in 1842–1845. Starting in 1857 they bought back land in Tama County, which is now a sovereign Meskwaki Nation.
- **Iowa Home / Great Nemaha Agency** (on the Nebraska–Kansas border). The Ioway were removed here around 1836. Quakers later ran a boarding school at the agency.
- **Scattergood Friends School, West Branch** (est. 1890). The starting point of the 12-Mile Walk. Paula Palmer led workshops here in 2019, and the school now provides lodging for volunteers at the Hub.
- **Iowa City.** Home of the Great Plains Action Society's Urban Resilience Hub, which the Decolonial Repair Network supports.
- **Bear Creek Meeting, Earlham.** A Quaker meeting in Madison County, in a community established in the 1870s. The Meeting helps with Prairie Awakening, an annual Indigenous celebration hosted by the Dallas County Conservation Board.
- **Des Moines.** Where Paula Palmer gave her 2019 "Toward Right Relationship with Native Peoples" presentations, and where the 94-Mile Walk began.
- **Fort Dodge.** Where the 94-Mile Walk ended.

**Paths**

- **Path of Removal** (red dashed line): the forced removal of the Ioway and Meskwaki, 1836–1845.
- **94-Mile Walk** (gold): the 2018 First Nation–Farmer Climate Unity March from Des Moines to Fort Dodge, along the route of the Dakota Access Pipeline.
- **12-Mile Walk** (blue): Scattergood students walking to Iowa City in 1969.
- **Earth Walk** (green): the 2013 walk on the same route, to call attention to environmental devastation.

## Repository contents

| File | Purpose |
| --- | --- |
| `index.html` | The interactive map: a single self-contained HTML file with inline SVG, CSS, and JavaScript |
| `Missing Map Interactive.html` | A copy of `index.html` with the same content |
| `project_missing_map.md` | Notes for editing the map: SVG coordinates, styling conventions, and historical sources |
| `MEMORY.md` | Index for the project notes |

## Editing the map

Everything is in `index.html`, so a text editor is all you need.

- The map SVG uses `viewBox="22 22 1280 684"`. Coordinates are in the SVG itself; those in `project_missing_map.md` are for an earlier layout.
- The legend, the contradictions compass, the Scattergood and Hub boxes, and the main text are HTML around the map. Their text size adjusts to the window.
- The text for each panel is stored in the `<script>` block, starting around line 280. Each location has a `title`, a subtitle, and one or more sections.
- When you change the map, also update `Missing Map Interactive.html`, or replace it with a copy of `index.html`, so the two files stay the same.

## Author

Jeff Kisling, a Quaker activist, Scattergood alum, and member of the Decolonial Repair Network planning committee.
