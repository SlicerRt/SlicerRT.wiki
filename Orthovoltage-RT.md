# Development of a treatment planning system for orthovoltage RT

Participants (alphabetical):
* CCSEO: Timothy Hanna, Chandra Joshi, Ingrid Lai, John Schreiner
* PerkLab: Gabor Fichtinger, Anna Ilina, Andras Lasso, Csaba Pinter

## Resources
* [EGSnrc home page](https://nrc-cnrc.github.io/EGSnrc/)
* [Data flow diagram (pptx)](https://github.com/SlicerRt/SlicerRtDoc/blob/master/technical/OrthovoltageRT_DataFlowDiagram.pptx)
* [GitHub issue for the SlicerRT development (#73)](https://github.com/SlicerRt/SlicerRT/issues/73)

## Tasks
* Add dose engine to External Beam Planning (Perk)
  * Generate input file about the beam configuration for DOSXYZnrc
  * Create input file about patient for DOSXYZnrc using ctcreate
  * Run DOSXYZnrc with the inputs, read the output dose
* Create phase space file for a typical orthovoltage beam (CCSEO)

### Future
* Verify unit head pose with beam configuration
  * Via Intel RealSense camera mounted on the unit?
* Contour lesions from surface scan

## Done
* Add dose engine to External Beam Planning (Perk)
  * Create 3ddose file reader