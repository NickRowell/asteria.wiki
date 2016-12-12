The MeteorCapture project aims to develop a piece of software for meteor videography and analysis. This will process the video feed from a sky-pointing camera in real time to identify and record meteor events. These will be automatically processed to extract astrometric and photometric measurements from the meteor data relevant to the single observing site. These will then be combined with similar measurements from other sites in order to triangulate the meteor trajectory and obtain orbit and landfall estimates.

Many auxiliary processes will be included, for example to maintain an up-to-date geometric and photometric calibration of the camera. The user will be presented with a high level GUI showing the current video signal and various diagnostics. An internet connection will be used to enable remote monitoring and control of the system.

# Major Components

This section brainstorms ideas for the major components of the system.

# Camera frontend

## Video Signal Capture

The system will be developed using a Watec camera and an Osprey video card. It's likely that [Video4Linux](https://en.wikipedia.org/wiki/Video4Linux) will be used to interface with the camera and handle the video signal.


## Real time image processing

OpenCV may come in handy for performing the image processing. Care will need to be taken to determine what is the most efficient way to process the images from the video feed, i.e. on the GPU or CPU, in RAM or CPU cache or something.

## Image format

For each frame, the system will need to know the precise start and end of the exposure. For interlaced scan images (such as those taken by the Watec cameras) this may be tricky.

## Detection mask

Need to enable the user to mask parts of the image that contain obstructions

## Hot pixels

Some process to detect and track hot pixels would be useful, so they can be masked off in the analysis.

## Event triggering algorithm

How will meteor events be detected? What algorithm will be applied to the images to identify these events?

## Object centroiding

The image centroiding algorithm is an important part of the astrometric reduction for extracting the most data from the noisy images. Simple centre-of-flux may not be sophisticated enough. Might need to do some PSF fitting.

## Other image preprocessing

Flatfielding? Bias/dark frame subtraction?

## Timekeeping

Accurate timekeeping is important for reference star matching, identifying events in common between different observing sites, and for transforming to the Solar system reference frame. Some tool is required to keep the system clock calibrated.

# Camera Calibration

## Intrinsic parameters [focal length, principal point, radial distortion]

The initial camera model will be that of a pinhole camera with radial distortion. Other types of model (e.g. fisheye) can be included with relative ease: the idea is that this is modular and can be swapped out in order to support different types of camera.

The intrinsic parameters can be constrained using observations of reference stars, provided a reasonable initial guess. The system will use an internal catalogue of bright stars (Tycho-2 + Hipparcos?).

## Extrinsic parameters [location, orientation]

The orientation of the camera can be constrained using observations of reference stars, provided a reasonable initial guess. The location in the Earth-centred reference frame cannot be constrained from single site observations, and must be supplied by the user.

Note that when merging observations from several sites and solving for the triangulation of the meteor trajectory, it could be possible to additionally solve for the precise relative locations of the different cameras, perhaps giving more accurate location than can be obtained from GPS etc. It might also be worth doing simultaneous solutions for multiple meteor events to provide better constraint on the camera locations in the network.

## Photometric calibration



## Calibration process

It's likely that a running calibration will be used to allow for gradual evolution in the calibration, i.e. every ten minutes or so a selection of images will be used to solve for the camera calibration parameters, which will be merged with a running solution in a Kalman-filter-like process so that individual noisy or unconstrained solutions can be filtered and the current 'best guess' solution is always available.

# Output data format

What kind of model do we fit to the meteor trail? Something more sophisticated than the 'plane-intersection' method certainly. Essentially we need to parameterize the direction to the meteor as a function of time.
Do we write an XML/AVI file to enable interfacing with UFOCapture etc?

# Model of 3D meteor path

Ballistic with aerodynamic drag? Fragmentation? Uncertainty? Asymptotic trajectory gives orbit.

# Coordinate systems

Accurate and clear definition of the different reference systems involved is important.

## Earth centred reference frame

Origin at the centre of the Earth; rotates with the Earth (so non-inertial). Accurate timekeeping is required in order to transform between the rotation Earth frame and the Solar System Barycentric Frame.

## Solar System Barycentric Coordinate Frame

Origin at the Solar system barycentre. Orientated to align with the ICRF (?)

## Earth ephemeris

Use the JPL development ephemeris, possibly with CSPICE interface to obtain Earth positions at certain times.

# Backend procedures

## Data sharing between cameras

One system is designated the 'master' and receives the results from the others to perform the trajectory analysis. How to identify multiple trails belonging to the same meteor?
Detection time offsets. In real time, or at end of night when observations complete?

## Landing site estimation

Need wind data somehow. Also terrain map etc, maybe by interfacing with Google maps...? Is a 3D topographic map available?

# Visualisations

Integration with Google Maps.
Integration with Ordnance Survey, e.g. to provide map grid reference of landing site.

# Improvements over existing software

 - instant realtime analysis
 - improved camera calibration
 - improved triangulation based on better centroiding and trajectory model

