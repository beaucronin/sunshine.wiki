> The grids are specified in CESM by setting an overall model resolution. Once the overall model resolution is set, components will read in appropriate grids files and the coupler will read in appropriate mapping weights files. Coupler mapping weights are always generated externally in CESM. The components will send the grid data to the coupler at initialization, and the coupler will check that the component grids are consistent with each other and with the mapping weights files.

> In CESM1.2, the ocean and ice must be on the same grid, but the atmosphere and land and river runoff can each be on different grids. Each component determines its own unique grid decomposition based upon the total number of pes assigned to that component.

From [here](http://www.cesm.ucar.edu/models/cesm1.2/cesm/doc/usersguide/x32.html)

[Grid naming conventions](http://www.cesm.ucar.edu/models/cesm1.2/cesm/doc/usersguide/c513.html#grid_names)

[Supported grid resolutions](http://www.cesm.ucar.edu/models/cesm1.2/cesm/doc/modelnl/grid.html)
