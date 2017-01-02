The MeteorCapture project aims to develop a piece of software for meteor videography and analysis. This will process the video feed from a sky-pointing camera in real time to identify and record meteor events. These will be automatically processed to extract astrometric and photometric measurements from the meteor data relevant to the single observing site. These will then be combined with similar measurements from other sites in order to triangulate the meteor trajectory and obtain orbit and landfall estimates.

Many auxiliary processes will be included, for example to maintain an up-to-date geometric and photometric calibration of the camera. The user will be presented with a high level GUI showing the current video signal and various diagnostics. An internet connection will be used to enable remote monitoring and control of the system.

# Major Components

This section brainstorms ideas for the major components of the system.

## Timekeeping

Accurate timekeeping is important for reference star matching, identifying events in common between different observing sites, and for transforming to the Solar system reference frame. Some tool is required to keep the system clock calibrated.


## Data sharing between cameras

One system is designated the 'master' and receives the results from the others to perform the trajectory analysis. How to identify multiple trails belonging to the same meteor?
Detection time offsets. In real time, or at end of night when observations complete?

# Improvements over existing software

 - instant realtime analysis
 - improved camera calibration
 - improved triangulation based on better centroiding and trajectory model

