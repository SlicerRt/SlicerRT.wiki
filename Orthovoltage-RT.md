# Development of a treatment planning system for orthovoltage RT

Participants (alphabetical):
* CCSEO: Timothy Hanna, Chandra Joshi, Ingrid Lai, John Schreiner
* PerkLab: Gabor Fichtinger, Anna Ilina, Andras Lasso, Csaba Pinter

## Resources
* [GitHub issue for the development](https://github.com/SlicerRt/SlicerRT/issues/73)
* [Data flow diagram (pptx)](https://github.com/SlicerRt/SlicerRtDoc/blob/master/technical/OrthovoltageRT_DataFlowDiagram.pptx)
* [EGSnrc home page](https://nrc-cnrc.github.io/EGSnrc/)

## Tasks
* Add dose engine to External Beam Planning (Perk)
  * Create 3ddose file reader (Perk)
  * Generate input file about the beam configuration for DOSXYZnrc
  * Create input file about patient for DOSXYZnrc using ctcreate
  * Run DOSXYZnrc with the inputs, read the output dose
* Create phase space file for a typical orthovoltage beam (CCSEO)
* Verify unit head pose with beam configuration
  * Via Intel RealSense camera mounted on the unit?
* Contour lesions from surface scan

## Done
* ...