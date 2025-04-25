The _sketch_ files, stored in `data/sketch/`, are an extended version of the _[[metadata|The metadata file]]_ file, with some information about the data segmentation performed in step 5, as well as a summary (therefore the name of the file) of the segmented data **for a specific group of channels**. These files are generated in [[step 5|Segmentation of the data]] using the up-to-date information in the _[[metadata|The metadata file]]_ file, are modified through [[step 6|Manual revision of the segmented data]], and the content of the file is used in [[step 7|Final creation of the epoched data]] to generate the _[[segments|The segments file]]_ file.

The name of the sketch file contains information about the participant ID, the task ID, the stage ID, and the channel group, such as `participant-ID_task-IDstage-ID_channel.mat`. As in the case of the _[[metadata|The metadata file]]_ file, this naming convention guarantees the identification of the right data while avoiding collisions between files.

The contents of the file strongly resembles those of the _[[metadata|The metadata file]]_ file:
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
  * `SOBI`: Structure containing the mixing and unmixing matrices for for the specific channel type in the file, along with the component labels.
  * `history`: Cell array containing the past versions of the "compinfo" structure.
* `trialinfo`: Structure with information about the segmented epochs, containing the following information:
  * `trialdef`: A FieldTrip trial definition table, with as many rows as epochs, and at least three columns (beginning sample for the epoch, ending sample for the epoch, and offset of the first sample respect to the zero-sample, in samples). Extra columns are epoch identifiers, for example condition, type of stimulous, response, etc.
  * `trialfile`: An array with as many entries as epochs, indicating the identifier of the file from which the epoch was obtained. If only one raw data file was provided, its value is always 1.
  * `trialpad`: Length of the real data padding appended to each side of the epoch, in seconds. This data is not guaranteed to be artifact-free, and must be removed after filtering.
* `freqdata`: FieldTrip frequency data structure with a summary of the per-channel and per-epoch Fourier transform of the data.
* `cleaninfo`: Information about the epochs (bad/good epoch) and independent components (clean/EOG-related/EKG-related/noisy component).