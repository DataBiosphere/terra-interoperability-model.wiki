# Release notes v2.1

Added types to Activities. 

* In addition to the subclasses of Activities (e.g. SequencingActivity, AssayActivity, etc.) users can now specify a type of Activity. This is useful for mapping different kinds of activities to the same class, without explicitly specifying a subclass for them. 
* These are specified by the hasActivityType DataType property which can be either a URI or a string.

Restrictions on DataModality

* Any DataSet should have at least one DataModality assigned. 
* Any Activity, AlignmentActivity, AnalysisActivity, AssayActivity, BioSampleDissociationActivity, ExperimentActivity, HistopathologyActivity, LibraryPreparationActivity, NucleusIsolationActivity, SampleTreatmentActivity, SequencingActivity, SingleCellAssignment, SingleCellIsolationActivity, VariantCallingActivity should have at least one DataModality.
* Any File, AlignmentFile, SequenceFile, VariantCallSetFile should have at least one DataModality.

Add DonorTreatmentActivity.

* This Activity specifically applies to Donors, rather than BioSamples.
* hasMedication and hasDose properties added to describe Medications.
* hasTreatmentOutcome property to describe the results of the Activity.

SampleTreatmentActivity for procedures applied to BioSamples.

Changed the range on hasPlatformID from Donor/HumanDonor to SequencingActivity.

Fix properties on File to be more specific.
* hasAlignedFragments, hasDuplicateFragments, hasEstimatedLibrarySize, hasFragments for AlignmentFile
* hasVariantCall maps VariantCallSetFile to VariantCall
* hasVariantReference maps VariantCall to a string reference

Fix OBIAssay_subset to be consistent with other imports.

Remove OntologyReference class, now use `xsd:anyURI`

Model Phenotypes.
* hasPhenotype DatatypeProperty on Diagnosis
* hasPhenotypeDescription DatatypeProperty on Diagnosis
* hasPhenopacket DatatypeProperty on Diagnosis




