# Onboarding DICOM data and converting to NIfTI

Neuroimaging data is most often collected in DICOM format but then converted to, stored and processed in NIfTI image format. To efficiently process incoming data, QuNex provides a set of tools for organizing, sorting and converting raw DICOM files to NIfTI images. The tools range from commands that perform single operations to ones that provide a single step data import and processing.

To better understand the process, these are the steps in the lives of a session's DICOM files:

* __Initial data drop__

    All the incoming session's DICOM or PAR/REC files are first stored either in the study's inbox, `<study>/sessions/inbox/MR`, as a folder or a compressed package for each session, or in the session's own `inbox` folder, `<study>/sessions/<session id>/inbox`. They can be synchronized, pulled, pushed, downloaded or unpacked there. No specific naming or folder organization is expected. A number of commands can be used to accomplish this.

* __Sorting of DICOM files__

    In the next step, the session's package or `inbox` folder is read in a single pass and all the files in it and its subfolders are inspected to see if they are valid DICOM or PAR/REC files. If files have a `.gz` extension they will be gunzipped on the fly. All the valid DICOM files are then copied to the session's new `dicom` folder so that all DICOM files belonging to the same sequence will be placed in their own subfolder and named with unique names consisting of session id, sequence number, unique identifier (SOPInstanceUID or index) and `.dcm` extension. Files that hold no image data are set aside in `dicom/non-image`, and slices that do not complete a full volume (e.g. from a prematurely stopped acquisition) in `dicom/orphans`. The original files are left in place; `import_dicom` then keeps, archives or deletes the packages it processed as set by its `archive` parameter. Now DICOM files from each image are stored in a separate folder. This step is completed by `sort_dicom` command, or by `import_dicom` as part of the import.

* __Conversion to NIfTI__

    Once DICOM or PAR/REC files are sorted, they are converted to NIfTI files and placed in the `nii` folder. To accomplish this, `dcm2niix` is called for each image DICOM or PAR/REC folder created in the previous step. The resulting NIfTI files are given unique names, which can be either the index of the image recorded (e.g. 1, 2, 3 ...), or in the case of DICOM or PAR/REC files from Philips MRI systems, the actual series number. This step is completed by `dicom2niix` command, which again might be called automatically as part of other more general commands.

    For efficiency, this step is parallelized, so a number of DICOM conversions might be running at the same time utilizing multiple computer cores (through the `parelements` parameter). Also, a number of logs are generated in this step. For each image converted, there will be a corresponding `dcm2niix_[image id].log` or  `dicm2nii_[image id].log` file stored in the `dicom` folder. Next, a `DICOM-Report.txt` file will be generated and stored in the `dicom` folder with basic information on the sequences that were found and converted to NIfTI files.

    Finally, a `session.txt` file will be generated with information on the location of the data, recorded relative to the session folder (e.g. `dicom: dicom`, `raw_data: nii`), a list of all the generated NIfTI image files, and the sequence names taken from DICOM files from which they were generated.

## import_dicom - importing and data organization utility

To simplify and streamline importing of DICOM files either from one or from multiple sessions, QuNex provides [`import_dicom`](../../api/gmri/import_dicom.rst) command that identifies the relevant data and automatically completes the steps listed above. `import_dicom` is typically used in two scenarios. First, the data is downloaded from a scanner into an 'inbox' folder, by default the study's inbox `<study>/sessions/inbox/MR`, either as one folder or one compressed package of data for each recording session. Second, the raw scanning data is organized into `<study>/sessions/<session id>/inbox` folders, again either as a set of dicom files or as a compressed package with dicom files. A review of these two scenarios can be found in the Notes section of [`import_dicom`](../../api/gmri/import_dicom.rst).

Given the study folder, `import_dicom` processes the packages in the study's inbox and creates the session folders in the study's `sessions` folder:

```bash
qunex import_dicom \
    --studyfolder="<path_to_study_folder>"
```

Use `--inbox` to take the packages from another folder (`--masterinbox`, its name before QuNex 1.6.0, still works). For the second scenario, set `--inbox=none` and list the session folders to process with `--sessions`.
