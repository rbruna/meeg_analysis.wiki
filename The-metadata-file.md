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