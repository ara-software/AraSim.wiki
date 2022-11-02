The goal of this page is to try and describe the various coordinate systems used in AraSim.

As a general rule, distances are measured in units of meters and angles are measured in radians. Coordinate systems are almost always right handed, meaning:
* The azimuthal angle `phi` = 0 &deg; = \hat{x}; `phi` = 90 &deg; = \hat{y}; `phi` = 180 &deg; = \hat{-x}; `phi` = 270 &deg; = \hat{-y}
* The zenith angle `theta` = 0 &deg; = \hat{z}; `theta` = 180 &deg; = \hat{-z}


## Vertex and Antenna Positions

In an effort to be general, all *position* objects in AraSim tend to be given in an Earth-centered coordinate system.
For this reason, the z coordinates of most position objects tend to have large values of ~6.371E6 m, corresponding to an earth radius.

(At least) The following objects are in the Earth coordinate system:
* The neutrino vertex position, e.g. `eventPtr->Nu_Interaction[0].posnu`
* The station, string, and antenna positions, e.g. `detectorPtr->stations[i].strings[ii].antennas[iii]`

This Earth-centered coordinate system is right handed, with the \hat{+z} axis pointing toward the South Pole.

Additionally, for computational "simplicity," the center of the simulated ARA detector is not placed at (x,y,z) = (0,0,6.371E6), but rather at (10000, 10000, 6.371E6). Meaning the center of the detector is displaced by 10 km. This shift is controlled by the `core_x` and `core_y` variables in the settings file.

So, for example, if you care about the vertex location *relative to the detector center*, you as the user must make the correction to put the vertex in detector centered coordinates, instead of Earth centered coordinates. It's a simple translation (see the example below in the collapsed section), but a frequent source of confusion. 

<details>
  <summary>Example of getting the vertex in detector-centered coordinates </summary>

  ```cpp
  // first, get the position of the detector center of gravity (COG)
  double detCenter[3];
  int numAntennas=0;
  for(int i=0; i<4; i++){
    for(int j=0; j<4; j++){
      numAntennas++;
      detCenter[0]+=detector->stations[0].strings[i].antennas[j].GetX();
      detCenter[1]+=detector->stations[0].strings[i].antennas[j].GetY();
      detCenter[2]+=detector->stations[0].strings[i].antennas[j].GetZ();
    }
  }
  detCenter[0]/=numAntennas;
  detCenter[1]/=numAntennas;
  detCenter[2]/=numAntennas;

  // now, we can assemble the difference
  Position diff;
  diff.SetXYZ(detCenter[0] - eventPtr->Nu_Interaction[0].posnu.GetX(),
              detCenter[1] - eventPtr->Nu_Interaction[0].posnu.GetY(),
              detCenter[2] - eventPtr->Nu_Interaction[0].posnu.GetZ()
              )

  // now we have the difference vector, and can do things with it, e.g.
  std::cout<<"Theta is "<<diff.Theta()<<std::endl;
  ```
</details>

## Neutrino Properties

The most common neutrino property of interest in the neutrino direction. This is provided by the `nnu` variable.
You can access this variable by doing `eventPtr->Nu_Interaction[0].nnu`.

The `nnu` variable specifies *where the neutrino is going*. *Not* where the neutrino came from. It is a right-handed coordinate system with the same directional conventions, meaning theta = 0 &deg; = \hat{+z}. This means that if a neutrino has theta = 0 &deg;, it is *traveling* straight up; meaning it *came from* straight down.

Another property of interest is the neutrino position. How to extract the neutrino position can be seen in the section above (Vertex and Antenna Positions). 

It is also possible to set the vertex position using the `PickExact `function in Primaries.cc. This is controlled in the setup file by using `INTERACTION_MODE=2`. To set a specific position, use the `POSNU_R` (distance from the center of the station), `POSNU_THETA` (zenith angle, measured from 0 to pi), and `POSNU_PHI` (azimuth angle, from 0 to 2*pi).