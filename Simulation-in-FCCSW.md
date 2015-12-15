**Note** this is based on PRs [#45](https://github.com/HEP-FCC/FCCSW/pull/46) and [#46](https://github.com/HEP-FCC/FCCSW/pull/46).

A more detailed [simulation documentation](http://github.com/zaborowska/documentation/blob/master/Geant_in_FCCSW.md) (work in progress) and is valid for the current master.

# With DD4hep description

Running the full Geant4 simulation with a DD4hep description works out of the box:
```
cp ~hegner/public/example_MyPythia.dat .
./run gaudirun.py config/geant_fullsim_hcal.py
```
In geant_fullsim_hcal.py the HCal standalone implementation is used. This can be combined with the Tracker description we currently have in place by replacing `TestHCal.xml` with `Detector.xml` in the `GeoSvc`.

Running this example will result in a root-file containing an HCal energy deposit collection (position + truth energy for now) (+Tracker hits).

# With GDML

Similarly we have an example that uses a GDML description:
```
cp ~hegner/public/example_MyPythia.dat .
./run gaudirun.py config/geant_fullsim_gdml.py
```
Noteworthy are the GdmlDetector tool that currently points to an example implementation.

To make this work fully, the placeholder implementations in `Sim/SimG4Common/src/GdmlDetectorConstruction.cpp` have to be completed and sensitive detectors have to be constructed correctly.

If the FCC EDM should be used for writing the results, we recommend to use the DD4hep Hit collections in the SDs for now (`DD4hep::Simulation::Geant4TrackerHit` or `DD4hep::Simulation::Geant4CalorimeterHit`). Then the conversion from `G4VHitsCollection` to EDM can be the same for both detector descriptions.