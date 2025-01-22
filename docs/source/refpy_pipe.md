# refpy_pipe module

Library of pipeline main properties

### refpy_pipe.calc_area_moment_inertia(outer_diameter, wall_thickness)

Calculate the area moment inertia

* **Parameters:**
  * **outer_diameter** (*float*) – Outer diameter of the pipe
  * **wall_thickness** (*float*) – Wall thickness of the pipe
* **Returns:**
  **area_moment_inertia** – Area moment inertia
* **Return type:**
  float

### refpy_pipe.calc_axial_stiffness(outer_diameter, wall_thickness, youngs_modulus)

Calculate the axial stiffness

* **Parameters:**
  * **outer_diameter** (*float*) – Outer diameter of the pipe
  * **wall_thickness** (*float*) – Wall thickness of the pipe
  * **youngs_modulus** (*float*) – Young’s modulus of the material
* **Returns:**
  **axial_stiffness** – Axial stiffness of the pipe
* **Return type:**
  float

### refpy_pipe.calc_bending_stiffness(outer_diameter, wall_thickness, youngs_modulus)

Calculate the bending stiffness

* **Parameters:**
  * **outer_diameter** (*float*) – Outer diameter of the pipe
  * **wall_thickness** (*float*) – Wall thickness of the pipe
  * **youngs_modulus** (*float*) – Young’s modulus
* **Returns:**
  **bending_stiffness** – Bending stiffness
* **Return type:**
  float

### refpy_pipe.calc_coating_area(outer_diameter, coating_thickness)

Calculate the coating cross-sectional area

* **Parameters:**
  * **outer_diameter** (*float*) – Outer diameter of the steel pipe
  * **coating_thickness** (*float*) – Coating wall thickness
* **Returns:**
  **coating_area** – Coating cross-sectional area
* **Return type:**
  float

### refpy_pipe.calc_eaf(outer_diameter, wall_thickness, young_modulus, poisson, expansion_coefficient, temperature_installation, pressure, temperature)

Calculate the effective axial force

* **Parameters:**
  * **outer_diameter** (*float*) – Outer diameter of the pipe
  * **wall_thickness** (*float*) – Wall thickness of the pipe
  * **young_modulus** (*float*) – Young’s modulus
  * **poisson** (*float*) – Poisson’s ratio
  * **expansion_coefficient** (*float*) – Thermal expansion coefficient
  * **temperature_installation** (*float*) – Installation temperature
  * **pressure** (*float*) – Loadcase pressure
  * **temperature** (*float*) – Loadcase temperature
* **Returns:**
  **effective_axial_force** – The effective axial force
* **Return type:**
  float

### refpy_pipe.calc_inner_area(outer_diameter, wall_thickness)

Calculate the pipe inner area

* **Parameters:**
  * **outer_diameter** (*float*) – Outer diameter of the pipe
  * **wall_thickness** (*float*) – Wall thickness of the pipe
* **Returns:**
  **inner_area** – Inner area of the pipe
* **Return type:**
  float

### refpy_pipe.calc_inner_diameter(outer_diameter, wall_thickness)

Calculate the pipe inner diameter

* **Parameters:**
  * **outer_diameter** (*float*) – Outer diameter of the pipe
  * **wall_thickness** (*float*) – Wall thickness of the pipe
* **Returns:**
  **inner_diameter** – Inner diameter of the pipe
* **Return type:**
  float

### refpy_pipe.calc_outer_area(outer_diameter)

Calculate the pipe outer area

* **Parameters:**
  **outer_diameter** (*float*) – Outer diameter of the pipe
* **Returns:**
  **outer_area** – Outer area of the pipe
* **Return type:**
  float

### refpy_pipe.calc_steel_area(outer_diameter, wall_thickness)

Calculate the steel cross-sectional area

* **Parameters:**
  * **outer_diameter** (*float*) – Outer diameter of the pipe
  * **wall_thickness** (*float*) – Wall thickness of the pipe
* **Returns:**
  **steel_area** – Steel cross-sectional area
* **Return type:**
  float

### refpy_pipe.calc_total_outer_area(outer_diameter, coating_thickness)

Calculate the outer area of steel and coating

* **Parameters:**
  * **outer_diameter** (*float*) – Outer diameter of the steel pipe
  * **coating_thickness** (*float*) – Coating wall thickness
* **Returns:**
  **total_outer_area** – Outer area of steel and coating
* **Return type:**
  float

### refpy_pipe.calc_total_outer_diameter(outer_diameter, coating_thickness)

Calculate the total outer diameter of steel and coating

* **Parameters:**
  * **outer_diameter** (*float*) – Outer diameter of the steel pipe
  * **coating_thickness** (*float*) – Coating wall thickness
* **Returns:**
  **total_outer_diameter** – Total outer diameter of steel and coating
* **Return type:**
  float
