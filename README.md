# ZNest | CAD Nesting for Sheet Parts

[简体中文](./README.zh-CN.md)

ZNest is a nesting plugin for ZWCAD and AutoCAD. It lays out parts on rectangular sheets and irregular remnants, with support for nesting inside holes, batch numbering, and bridging. Once all parts fit, it compares cut boundaries to preserve as much reusable material as possible in one piece.

## Nesting examples

**Mixed-part layout.** Round, rectangular, and irregular parts share one sheet. The numbers identify individual parts.

![Mixed-part layout with numbered parts](./znest-mixed-parts.png)

**Preserving a reusable remnant.** Parts are grouped on the left, leaving one continuous area on the right. The selected cut boundary determines the usable remnant.

![Sheet layout with continuous space on the right](./znest-remnant-board.png)

**Part outlines.** This example includes long, narrow parts, round parts with holes, and irregular shapes. Select the closed outer contours and inner holes in model space before nesting.

![CAD outlines of long, round, and irregular parts](./znest-part-outlines.png)

## Commands and workflow

### `ZNEST` — Automatic nesting

1. In model space, select the outer contours, closed inner holes, and any number labels that should move with the parts. Then select one closed sheet boundary. Use a closed zero-width polyline or a circle. Supported boundaries include steps, concave corners, angled edges, and arcs.
2. Set part spacing, sheet-edge clearance, rotation increment, and search time. The default spacing is 15 mm and the default edge clearance is 10 mm. To nest a smaller part inside a hole, select the larger part’s outer contour, its closed inner hole, and the smaller part’s outer contour. ZNest prompts for separate hole clearance when it detects an inner hole.
3. Once all parts fit, ZNest compares rectangular and single-step cut boundaries. On rectangular stock, it also considers straight cuts that use an existing sheet edge. It compares the largest contiguous reusable remnant first, then the cut-off area and the length of new cut lines. A partial layout can be previewed without generating cut lines.
4. Choose `Keep` to retain the previewed copies or `Cancel` to discard them. The original parts stay in place. Use `U` to undo a kept layout.

Each run uses a single closed, non-self-intersecting sheet boundary. Results depend on the geometry, clearances, and search settings.

### `ZNUMBER` — Batch numbering

Select part outlines and inner holes. ZNest numbers parts from top to bottom by row and from left to right within each row. You can keep or replace existing numeric labels. Include the labels in the nesting selection to move them with the parts while preserving their original rotation.

### `ZBRIDGE` — Horizontal or vertical bridges

Select the contours and inner holes of at least two coplanar parts. Bridges run along the drawing’s X or Y axis with a default width of 10 mm. Click a clear location to place the result, or press Enter to generate it in place. The default output is an explodable cutting block. Run `EXPLODE` once to select individual lines and arcs, or choose region output for further CAD Boolean operations.

## Download and installation

1. Open [Releases](https://github.com/pyh907/ZNest/releases) and select the ZIP for your Windows CAD version under **Assets**.
2. Extract the entire ZIP to a dedicated folder and keep the bundled files in their original locations.
3. Restart CAD, run `NETLOAD`, and select the DLL listed below. Then run `ZNEST`, `ZNUMBER`, or `ZBRIDGE`.

| CAD (64-bit) | ZIP package | DLL to load with `NETLOAD` | Runtime |
| --- | --- | --- | --- |
| ZWCAD 2022 | `ZNest-ZWCAD2022-v1.25.2.zip` | `ZNest.ZWCAD.dll` | .NET Framework 4.8 |
| ZWCAD 2024 | `ZNest-ZWCAD2024-v1.25.2.zip` | `ZNest.ZWCAD2024.dll` | .NET Framework 4.8 |
| AutoCAD 2025 | `ZNest-AutoCAD2025-v1.25.2.zip` | `ZNest.AutoCAD.dll` | .NET 8 |

Each ZIP includes a `README.md` with usage instructions and a `TEST-RESULTS.txt` file describing the build and test coverage.

## Quick start and troubleshooting

1. **Load the plugin.** Run `NETLOAD`. In the **File name** field, paste the full path to the DLL for your CAD version, then click **Open**. For ZWCAD 2022, use `ZNest.ZWCAD.dll` from the extracted 2022 package. See the table above for the 2024 and AutoCAD 2025 DLLs.
2. **Number parts independently with `ZNUMBER`.** Select the part outlines and holes. Numbering starts at the top row, runs from left to right within each row, and continues downward.
3. **Nest parts with `ZNEST`.** Select closed part outlines that can form valid CAD regions. For a rectangular sheet, draw the boundary with `RECTANG`. For a polygonal sheet made from separate segments, use `PEDIT` with `Join` and `Close` to create one closed polyline. Use the default 15 mm part spacing and 10 mm sheet-edge clearance as a starting point.
4. **Bridge contours with `ZBRIDGE`.** Select the outer contours to connect and the inner holes to retain, then press Enter and follow the prompts.

If a diagnostic message includes an entity handle, switch to the drawing that produced the message. Paste the following AutoLISP expression at the CAD command line and press Enter. Replace `13CB0` with the handle from your message. The expression selects that entity so you can inspect its geometry. If the handle does not resolve, check that you are in the original drawing and copied it correctly.

```lisp
(sssetfirst nil (ssadd (handent "13CB0")))
```
