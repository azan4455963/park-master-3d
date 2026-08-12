# Park Master 3D

A 3D car-parking game in a single HTML file.

**Play:** open `index.html` through any web server.

- **Real vehicle physics** - cannon-es `RaycastVehicle`, a chassis with four
  raycast wheels and spring suspension
- **8 levels** - First Bay, Angled In, Parallel Park, Tight Alley, Between Walls,
  Reverse Only, The Slalom, Final Exam
- **PBR materials generated in canvas** - asphalt with oil stains, cracked
  concrete, each with a normal map derived from its own height data
- **Image-based lighting** - a procedural sky run through `PMREMGenerator`, so
  chrome and glass show real reflections
- 4K shadow maps, SSAO, bloom, ACES tone mapping
- Four cameras: chase, bonnet, reverse, top-down

**Controls** - `W` forward, `S` reverse/brake, `A`/`D` steer, `Space` handbrake,
`C` camera, `R` restart, `P` pause.
