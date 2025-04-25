The _metadata_ files, stored in `meta/trl/`, constitute the primary database of the pre-processing section. These files are generated in the first step (s1), usually from the information in the <code>times</code> file, and contain all the metadata of interest from the original data files and the automatic and user-performed procedures.

The name of the metadata file contains information about the participant ID, the task ID, and the stage ID, such as `participant-ID_task-IDstage-ID.mat`. This serves a twofold purpose: first, it allows for the easy identification of the data inside the file, and second, it avoids collisions between files, as each combination of these three IDs must be unique inside a project.

The structure of the file is as follows:
* `subject`: String containing the participant ID.
* `task`: String containing the task ID.
* `stage`: String containing the stage (session) ID.
* `fileinfo`: Array of structures, with one entry per data file, containing the following information:
  * `dataset`: Full path (usually relative) to the current data file.
  * `index`: In the case of a task divided into several files, index of the current file.
  * `begtime`: Time, in seconds, where the useful data starts in the file. `NaN` indicates the beginning of the file itself.
  * `endtime`: Time, in seconds, where the useful data ends in the file. `NaN` indicates the end of the file itself.
  * `header`: File metadata, in FieldTrip header format.
  * `headshape`: If defined, head shape of the participant.
  * `event`: List of events in the current file.
* `chaninfo`: Structure for the channel metadata, containing the following information:
  * `bad`: List of labels for the "bad" channels.
* `artinfo`: Structure for the artifact definition, containing the following information:
  * `step`: String containing the last step where this structure was edited.
  * `date`: String containing the last time when this structure was edited.
  * `config`: FieldTrip configuration structure listing the parameters used the last time this structure was edited.
  * `artifact`: FieldTrip artifact structure with the current artifact definition.
  * `history`: Cell array containing the past versions of the "artinfo" structure.
* `compinfo`: Structure for the independent components, containing the following information:
  * `step`: String containing the last step where this structure was edited.
  * `date`: String containing the last time when this structure was edited.
  * `config`: FieldTrip configuration structure listing the parameters used the last time this structure was edited.
  * `types`: Cell array containing the dictionary of component labels.
  * `SOBI`: Structure containing the mixing and unmixing matrices for each channel type, along with the component labels.
  * `history`: Cell array containing the past versions of the "compinfo" structure.


---

The file contains several variables:
* `subject`: String containing the participant ID.
* `task`: String containing the task ID.
* `stage`: String containing the stage (session) ID.
* `fileinfo`: Array of structures, with one entry per data file, containing the file metadata.
* `chaninfo`: Structure for the channel metadata, containing information about the channels.
* `artinfo`: Structure for the artifact definition, containing information about the defined artifacts.
* `compinfo`: Structure for the independent components, containing information about the independent components.

We can split these variables into identifiers, file information, and pre-processing metadata.

# Identifiers

The three main entries in the file, namely `subject`, `task`, and `stage` (session), contain unique identifiers for the data referred by the file, and determine the file name.

These variables are defined from the information in the `times` file, and are never modified.

# File information

The entry `fileinfo` in the metadata file contains information about the raw files from which the data referred by the file is obtained. The variable is an array of structures, with as many entries as raw files, each containing the fields:
* `dataset`: Full path (usually relative) to the current raw data file.
* `index`: In the case of a task divided into several files, index of the current file.
* `begtime`: Time, in seconds, where the useful data starts in the file. `NaN` indicates the beginning of the file itself.
* `endtime`: Time, in seconds, where the useful data ends in the file. `NaN` indicates the end of the file itself.
* `header`: File metadata, in FieldTrip header format.
* `headshape`: If defined, head shape of the participant.
* `event`: List of events in the current raw data file.

The first four fields (`dataset`, `index`, `begtime`, and `endtime`) are defined in the `times` file, if provided. The field `index` is usually contiguous, this is, if a _metadata_ file contains information from 4 files, there are 4 entries in the `fileinfo` variable with values of `index` 1 to 4). However, if several raw data files are defined in the `times` file, and one of the files does not exist, the raw data file is skipped, as well as the corresponding index.

This variable is defined from the information in the `times` file and the metadata read from the raw data file, and is never modified.

# Pre-processing metadata

This group of variables contains information about the bad channels, artifacts, and bad components in the data, and ar the only variables that are modified during the pre-processing.

## Bad channel definition

The variable `chaninfo` contains information about the channels in the data. At the moment, there is only one defined field, `bad`, a cell array containing the labels of the bad channels, if any. The contents of this list can be modified during the [[manual revision of artifacts]], and is kept during the pre-processing, and in the [[sketch|The sketch file]] and [[segments|The segments file]] files.

## Artifacts definition

The entry `artinfo` is the _metadata_ file contains information about the defined artifacts, including the defined artifacts themselves and information about when the artifact were last modified, and by which step in the pre-processing pipeline.

The variable is an structure with fields:
* `step`: String containing the last step where this structure was edited.
* `date`: String containing the last time when this structure was edited.
* `config`: FieldTrip configuration structure listing the parameters used the last time this structure was edited.
* `artifact`: FieldTrip artifact structure with the current artifact definition (with entries for the different artifact types).
* `history`: Cell array containing the past versions of the `artinfo` structure.

## Independent component definition.

The entry `compinfo` is the last entry in the _metadata_ file, and contains information about the definition of the independent components (the mixing and unmixing matrices) and the labels (wether a component is a data component or an artifact component, as labeled in the [[manual labeling of the independent components]].

The variable is an structure with fields:
* `step`: String containing the last step where this structure was edited.
* `date`: String containing the last time when this structure was edited.
* `config`: FieldTrip configuration structure listing the parameters used the last time this structure was edited.
* `types`: Cell array containing the dictionary of component labels.
* `SOBI`: Structure containing the mixing and unmixing matrices for each channel type, along with the component labels.
* `history`: Cell array containing the past versions of the `compinfo` structure.

The `SOBI` field requires special attention. As the independent components are calculated separately for each channel type defined during the [[extraction of the independent components]], this file contains une field for each channel type, label as the channel type itself (usually `MEG` for MEG data, `MEGMAG` for magnetometers, `MEGGRAD` for gradiometers, and `EEG` for EEG data, but not limited to those). Each of these entries is a structure with fields:
* `topolabel`: A cell array containing the list of labels (and the order) of the channels used to build the independent components. This includes the channels of the selected channel type, excluding bad channels (those listed in `chaninfo.bad`) and ignored channels (those defined in `config.data.ignore` in `s3_extractIC.m`).
* `mixing`: The mixing matrix to transform the independent components into channel data.
* `unmixing`: The separation matrix to transform the channel data into independent components.
* `type`: An array with as many entries as components, labeling each component as clean data (0), EOG-related component (1), or EKG-related component (2).

The fields `topolabel`, `mixing`, and `unmixing` are once defined during the [[extraction of the independent components]], and the field `type` can be modified using the [[manual labeling of the independent components]].