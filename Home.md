![QuNex](Images/QuNex_Logo_pantheonsite.png)

# QuNex documentation

## Background

The **Qu**antitative **N**euroimaging **E**nvironment & Toolbo**x** ([QuNex](https://qunex.yale.edu)) integrates several packages that support a flexible and extensible framework for data organization, preprocessing,
quality assurance, and various analyses across neuroimaging modalities. The QuNex suite is flexible and can be updated by adding specific functions and units of code to support new command calls developed around its component tools.

QuNex suite is developed and maintained by the:

* [Mind and Brain Lab, University of Ljubljana](https://mblab.si),
* [Cho Lab, Yale University](https://medicine.yale.edu/lab/cho/).

---

## Registration

QuNex is free and open source, to get access to it visit [Official QuNex Registration page](https://qunex.yale.edu/registration/).

---

## Forum and issue reporting

You can find our official QuNex forum at [https://forum.qunex.yale.edu/](https://forum.qunex.yale.edu/). Feel free to open up a discussion about anything QuNex related there. The forum is also the official QuNex issue reporting platform. If you are struggling with running a command and cannot find the help in the documentation open a post on the forum. To maintain an effective issue resolving workflow and make sure your problems will be solved in a timely manner we prepared [simple guide](https://forum.qunex.yale.edu/t/qu-nex-issue-reporting-guide-the-dcl-protocol/27).

---

## [QuNex quick start](Overview-QuickStart)

Quick start on deploying the QuNex suite starting from raw data to launching HCP pipelines.

---

## [General overview](Overview)

QuNex overview describes general functionality and specifications.

* [The QuNex container/deployment](Overview-QuNexContainer)

* [QuNex general usage overview](Overview-GeneralUse)

* [Visual schematic of QuNex steps](Overview-VisualSchematic)

* [File formats overview](Overview-FileFormats)

* [Organization of files and folders within a QuNex study](Overview-FilesFoldersOrganization)

* [Logging and log files](Overview-Logging)

---

## [Tutorials](Tutorials)

Tutorials provide end-to-end instucrtions about how to start with a real-world dataset and then fully pre-process or analyze it.

* [HCP minimal preprocessing of HCP style DICOM data](Overview-QuickStart)

* [HCP minimal preprocessing and denoising of HCP unprocessed data](Tutorial-HCP)

---

## [User guides](UsageDocs)

User guides provides in-depth description of QuNex usage, detailing specific functions, workflows and use cases.

### Executing QuNex commands

* [Running commands against a container using the qunex_container](UsageDocs-Running-Containerized-QuNex-with-qunex_container)

* [Running QuNex recipes (chaining multiple commands in a sequence)](UsageDocs-RunningQuNexRecipes)

* [Running commands over multiple sessions](UsageDocs-RunningMultipleSessions)

* [Parallel execution and Scheduling of QuNex commands](UsageDocs-Scheduling)

* [Using QuNex extensions](UsageDocs-QuNex-extensions)

### Onboarding data into QuNex

* [De-identifying DICOM files](UsageDocs-DICOMDeidentification)

* [Onboarding new data into QuNex](UsageDocs-OnboardingNewData)

### Preparing mapping and batch files

* [Preparing a study-level mapping file for QuNex workflows](UsageDocs-HCPMappingDocumentation)

* [Preparing study-level batch file and parameters for QuNex workflows](UsageDocs-GeneratingBatchFiles)

* [On specification of processing parameters](UsageDocs-ProcessingParameters)

### Running HCP pipelines and performing QC

* [Preparing and running the HCP pipeline](UsageDocs-HCPPreprocessing)

* [Running quality control (QC) across modalities](UsageDocs-MultiModalQC)

* [Study level quality control summary](UsageDocs-StudyQCSummary)

* [Running quality assurance (QA)](UsageDocs-QualityAssurance)

### BOLD preprocessing & analyses

* [BOLD task-evoked and resting-state functional connectivity preprocessing](UsageDocs-BOLDPreprocessing)

* [BOLD movement scrubbing](UsageDocs-MovementScrubbing)

* [Running 1st and 2nd level BOLD task activation analyses](UsageDocs-BOLDTaskActivation)

* [Running BOLD functional connectivity analyses](UsageDocs-BOLDFunctionalConnectivity)

* [Group-level statistics and mapping of results](UsageDocs-GroupLevelStats)

* [Identifying empirical ROI and extracting peak information](UsageDocs-ROIanalyses)

### Diffusion analyses

* [Diffusion kurtosis imaging (DKI)](UsageDocs-DKI)

* [Fixel-based analysis with FSL WHIM](UsageDocs-FSLWHIM)

### Data visualization & output mapping

* [Visualizing data via CIFTI templates](UsageDocs-CIFTIVisualizationTemplate)

* [Mapping processed data in and out of QuNex](UsageDocs-MappingDataInAndOutQuNex)

### Non human primate (NHP) pipelines

* [Post-mortem macaque tractography](UsageDocs-PostMortemMacaque)

---

## QuNex deployment in XNAT

Overview of interacting with the XNAT environment and executing QuNex container using the XNAT container service.

* [QuNex-XNAT introduction and container setup](XNAT)

* [Launching the QuNex container in XNAT](XNAT-Container_launch)

* [XNAT management for advanced users and administrators](XNAT-Management)
