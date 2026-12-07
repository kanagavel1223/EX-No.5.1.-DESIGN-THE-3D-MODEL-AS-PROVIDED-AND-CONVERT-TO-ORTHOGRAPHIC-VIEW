# Experiment 5.1: 3D Modeling and Orthographic Projection

## Aim

To design a 3D mechanical component based on the given engineering drawing and convert it into a 2D orthographic projection sheet with proper views and dimensions.

## Requirements

- Autodesk Fusion 360
- Windows 11

## Procedure

### 1. Base Flange Extrusion

Open **Extrude** (**SOLID → CREATE → Extrude**) and select one profile. Set **Start** to *Profile Plane*, **Direction** to *One Side*, **Extent Type** to *Distance* at **15 mm**, and **Operation** to *New Body*.

![Base flange extrusion set to 15 mm](screenshots/page-01-01.png)

### 2. Raised Central Boss

Create a sketch and use **Extrude** to build the raised central boss on top of the 15 mm base.

### 3. Layout Sketch, Dimensions, and Constraints

Enter **SKETCH** mode and add lines, circles, geometric constraints, and dimensions (**Ø20.00**, **45.00**, and **25**).

### 4. Side Cut on Central Boss

Select **Sketch4** (one profile) and run **Extrude** with **Start: Profile Plane**, **Direction: One Side**, **Extent Type: Distance** at **25 mm**, and **Operation: Cut**.

![Layout sketch and side cut screenshots](screenshots/page-02-01.png)

![Layout sketch and side cut screenshots](screenshots/page-02-02.png)

### 5. Two Boss Holes

Select **Sketch5** (two profiles, **Min Distance: 88.00 mm**) and run **Extrude** with **Start: Profile Plane**, **Direction: One Side**, **Extent Type: Distance** at **-30.00 mm**, and **Operation: Cut**.

### 6. Four Counterbore / Spotface Seats

Select **Sketch6** (four profiles) and run **Extrude** with **Start: Profile Plane**, **Direction: One Side**, **Extent Type: Distance** at **2.00 mm** (**-2.00 on canvas**), and **Operation: Cut**.

![Boss holes and counterbore seat screenshots](screenshots/page-03-01.png)

![Boss holes and counterbore seat screenshots](screenshots/page-03-02.png)

### 7. Four Deep Fastener Holes

Select the four hole profiles and run **Extrude** with **Start: Profile Plane**, **Direction: One Side**, **Extent Type: Distance** at **-20.00 mm** (**20.00 mm in panel**), and **Operation: Cut**.

![Counterbore seats and deep fastener hole screenshots](screenshots/page-04-01.png)

![Counterbore seats and deep fastener hole screenshots](screenshots/page-04-02.png)

### 8. Central Bore Cut

Select the central circular profile (one profile) and run **Extrude** with **Start: Profile Plane**, **Direction: One Side**, **Extent Type: Distance** at **-85.00 mm**, and **Operation: Cut**.

### 9. Symmetric Support Gusset / Rib

Select the triangular rib profile (one profile) and run **Extrude** with **Start: Profile Plane**, **Direction: Symmetric**, **Extent Type: Distance** at **4 mm** (**4.00 on canvas**), and **Operation: Join**.

### 10. Fillet Top Boss Faces

Open **Fillet** (**SOLID → MODIFY → Fillet**), select two faces, and set **Radius: 2 mm** (**2.00 mm**), **Radius Type: Constant**, **Tangent Chain: checked**, **Tangency Weight: 1.00**, and **Corner Type: Rolling Ball**.

![Central bore, support rib, and boss fillet screenshots](screenshots/page-05-01.png)

![Central bore, support rib, and boss fillet screenshots](screenshots/page-05-02.png)

### 11. Timeline and Feature Check

Verify the model features and timeline sequence (**Sketch1–Sketch8**).

![Timeline and feature check screenshots](screenshots/page-06-01.png)

![Timeline and feature check screenshots](screenshots/page-06-02.png)

### 12. Inner Circular Body Extrusion

Select one circular profile and run **Extrude** with **Start: Profile Plane**, **Direction: One Side**, **Extent Type: Distance** at **15 mm**, and **Operation: New Body**.

### 13. Offset Construction Plane

Open **Offset Plane** (**CONSTRUCT → Offset Plane**), select the **XY plane** (one selected), and set **Method: Offset**, **Extent: Distance**, and **Distance: 30 mm**.

![Inner circular body and offset plane screenshots](screenshots/page-07-01.png)

![Inner circular body and offset plane screenshots](screenshots/page-07-02.png)

### 14. First Inner Radial Web

Select one inner profile and run **Extrude** with **Start: Profile Plane**, **Direction: One Side**, **Extent Type: Distance** at **5 mm** (**-5.00 on canvas**), and **Operation: Join**.

### 15. Three Radial Bore Ribs

Select three radial profiles and run **Extrude** with **Start: Profile Plane**, **Direction: One Side**, **Extent Type: Distance** at **-5 mm** (**-5.00 on canvas**), and **Operation: Join**.

![Radial web and bore rib screenshots](screenshots/page-08-01.png)

![Radial web and bore rib screenshots](screenshots/page-08-02.png)

### 16. Edge Filleting

Open **Fillet** (**SOLID → MODIFY → Fillet**), select four edges, and set **Radius: 2 mm** (**2.00 mm**), **Radius Type: Constant**, **Tangent Chain: checked**, **Tangency Weight: 1.00**, and **Corner Type: Rolling Ball**.

![Final 3D model screenshots](screenshots/page-09-01.png)

![Final 3D model screenshots](screenshots/page-09-02.png)

## Output

The completed dimensioned 2D orthographic projection sheet:

![Dimensioned orthographic projection drawing](screenshots/page-10-01.png)

## Result

Thus, the 3D solid model of the given mechanical component was created and successfully converted into a dimensioned 2D orthographic projection drawing.
