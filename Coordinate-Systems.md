Several coordinate reference frames will be involved in the triangulation. Accurate and clear definition of the different frames involved is important.

## Image frame

The image frame is a 2D coordinate system with axes aligned with the rows and columns of the detector.

## Camera frame

3D frame with origin at the projection centre of the camera; Z axis points along the boresight (perpendicular to the detector), and the X and Y axes lie in the image frame aligned with the 'left' and 'down' directions.

## Earth centred reference frame

Origin at the centre of the Earth; rotates with the Earth (so non-inertial). Accurate timekeeping is required in order to transform between the rotation Earth frame and the Solar System Barycentric Frame. Note that the longitude, latitude and altitude of the camera station need to be converted to Cartesian coordinates in the Earth centred reference frame.

## Solar System Barycentric Coordinate Frame

Origin at the Solar system barycentre. Orientated to align with the ICRF (?)

## Earth ephemeris

Use the JPL development ephemeris, possibly with CSPICE interface to obtain Earth positions at certain times.
