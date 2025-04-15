The metadata files, stored in <code>meta/trl/</code> constitute the primary database of the pre-processing section. These files are generated in the first step (s1), usually from the information in the <code>times</code> file, and contain all the metadata of interest from the original data files and the automatic and user-performed procedures.

The name of the metadata file contains information about the participant ID, the task ID, and the stage ID, such as <code>participant-ID_task-IDstage-ID.mat</code>. This serves a twofold purpose: first, it allows for the easy identification of the data inside the file, and second, it avoids collisions between files, as each combination of these three IDs must be unique inside a project.

The structure of the file is as follows:
* <code>subject</code>: String containing the participant ID.
* <code>task</code>: String containing the task ID.
* <code>stage</code>: String containing the stage ID.
* <code>fileinfo</code>: Array of structures, with one entry per data file, containing the following information:
** <code>dataset</code>: Full path (usually relative) to the current data file.
** <code>index</code>: In the case of a task divided into several files, index of the current file.
** <code>begtime</code>: Time, in seconds, where the useful data starts in the file. <code>NaN</code> indicates the beginning of the file itself.
** <code>endtime</code>: Time, in seconds, where the useful data ends in the file. <code>NaN</code> indicates the end of the file itself.
** <code>header</code>: File metadata, in FieldTrip header format.
** <code>headshape</code>: If defined, head shape of the participant.
** <code>event</code>: List of events in the current file.
* <code>chaninfo</code>: Structure for the channel metadata, containing the following information:
** <code>bad</code>: List of labels for the "bad" channels.
* <code>artinfo</code>: Structure for the artifact definition, containing the following information:
** <code>step</code>: String containing the last step where this structure was edited.
** <code>date</code>: String containing the last time when this structure was edited.
** <code>config</code>: FieldTrip configuration structure listing the parameters used the last time this structure was edited.
** <code>artifact</code>: FieldTrip artifact structure with the current artifact definition.
** <code>history</code>: Cell array containing the past versions of the "artinfo" structure.
* <code>compinfo</code>: Structure for the independent components, containing the following information:
** <code>step</code>: String containing the last step where this structure was edited.
** <code>date</code>: String containing the last time when this structure was edited.
** <code>config</code>: FieldTrip configuration structure listing the parameters used the last time this structure was edited.
** <code>types</code>: Cell array containing the dictionary of component labels.
** <code>SOBI</code>: Structure containing the mixing and unmixing matrices for each data type, along with the component labels.
** <code>history</code>: Cell array containing the past versions of the "compinfo" structure.