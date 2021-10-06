The goal of this page is to try and describe the various coordinate systems used in AraSim.

## Vertex/Antenna Positions

In an effort to be general, all *position* objects in AraSim tend to be given in an Earth-centered coordinate system.
For this reason, the z coordinates of most position objects tend to have large values of ~6.371E6 m, corresponding to an earth radius.

(At least) The following objects are in the Earth coordinate system:
* The neutrino vertex position: `eventPtr->Nu_Interaction[0].posnu`
* The antenna and string positions: `detectoPtr->stations[i].strings[ii].antennas[iii]`

## Neutrino Properties