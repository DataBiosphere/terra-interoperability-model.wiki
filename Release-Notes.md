Release notes v2.1

Added types to Activities. 

* In addition to the subclasses of Activities (e.g. SequencingActivity, AssayActivity, etc.) users can now specify a type of Activity. This is useful for mapping different kinds of activities to the same class, without explicitly specifying a subclass for them. 
* These are specified by the hasActivityType DataType property which can be either a URI or a string.

Restrictions on DataModality

* Any DataSet should have at least one DataModality assigned. 

* Any Activity, AlignmentActivity, AnalysisActivity, AssayActivity, BioSampleDissociationActivity, ExperimentActivity, HistopathologyActivity, LibraryPreparationActivity, NucleusIsolationActivity, SampleTreatmentActivity, SequencingActivity, SingleCellAssignment, SingleCellIsolationActivity, VariantCallingActivity should have at least one DataModality.

* Any File, AlignmentFile, SequenceFile, VariantCallSetFile should have at least one DataModality.

* Add DonorTreatmentActivity.


