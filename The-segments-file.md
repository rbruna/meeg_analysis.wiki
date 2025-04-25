The _segments_ file, stored in `data/segments/` and/or `data/segments_split/`, is the final output of the pre-processing pipeline. This file is generated when executing step 7, and contains the clean data (after artifact rejection and bad component removal) along with any metadata that will be useful in future analyses.

The file itself is built around the `trialdata` field, a FieldTrip data structure, together with the [[metadata|The metadata file]] generated during the pre-processing steps, and some extra metadata related to the data segmentation.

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
* `trialinfo`: Structure with information about the segmented epochs, containing the following information:
  * `trialdef`: A FieldTrip trial definition table, with as many rows as epochs, and at least three columns (beginning sample for the epoch, ending sample for the epoch, and offset of the first sample respect to the zero-sample, in samples). Extra columns are epoch identifiers, for example condition, type of stimulous, response, etc.
  * `trialfile`: An array with as many entries as epochs, indicating the identifier of the file from which the epoch was obtained. If only one raw data file was provided, its value is always 1.
  * `trialpad`: Length of the real data padding appended to each side of the epoch, in seconds. This data is not guaranteed to be artifact-free, and must be removed after filtering.
* `trialdata`: A FieldTrip data structure containing the epoched (segmented) data.

The data also contains some extra information about the pre-processing, but these fields are not required for the analysis codes to work. These field are:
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
  * `SOBI`: Structure containing the mixing and unmixing matrices for each data type, along with the component labels.
  * `history`: Cell array containing the past versions of the "compinfo" structure.
