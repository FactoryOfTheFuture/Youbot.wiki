# Mapping

The mapping which is used in this project is the [SLAM gmapping](http://wiki.ros.org/gmapping), there is a alternative called [hector_slam](http://www.ros.org/browse/details.php?distro=kinetic&name=hector_mapping). 

# Localization

For localization the [AMCL](http://wiki.ros.org/amcl) package is used.

# Move Base

To drive over the generated map with the localization information from AMCL there is a package needed called [move_base](http://wiki.ros.org/move_base) which decides the route of the robot using global and local cost maps