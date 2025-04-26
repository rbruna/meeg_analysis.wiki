The _sketch_ files, stored in `data/sketch/`, are an extended version of the _[[metadata|The metadata file]]_ file, with some information about the data segmentation performed in step 5, as well as a summary (therefore the name of the file) of the segmented data **for a specific group of channels**. These files are generated in [[step 5|Preprocessing-of-the-EEG-MEG-data#segmentation-of-the-data-s5]] using the up-to-date information in the _[[metadata|The metadata file]]_ file, are modified through [[step 6|Preprocessing-of-the-EEG-MEG-data#manual-revision-of-the-segmented-data-s6]], and the content of the file is used in [[step 7|Preprocessing-of-the-EEG-MEG-data#final-creation-of-the-epoched-data-s7]] to generate the _[[segments|The segments file]]_ file.

The name of the sketch file contains information about the participant ID, the task ID, the stage ID, and the channel group, such as `participant-ID_task-IDstage-ID_channel.mat`. As in the case of the _[[metadata|The metadata file]]_ file, this naming convention guarantees the identification of the right data while avoiding collisions between files.

The file contains several enties:
* `subject`: String containing the participant ID.
* `task`: String containing the task ID.
* `stage`: String containing the stage (session) ID.
* `fileinfo`: Array of structures, with one entry per data file, containing the file metadata.
* `chaninfo`: Structure for the channel metadata, containing information about the channels.
* `artinfo`: Structure for the artifact definition, containing information about the defined artifacts.
* `compinfo`: Structure for the independent components, containing information about the independent components.
* `trialinfo`: Structure with information about the segmented epochs.
* `erfdata`: FieldTrip frequency data structure with a summary of the per-channel and per-epoch Fourier transform of the data.
* `freqdata`: FieldTrip timlock data structure with a summary of the per-channel and per-epoch data.
* `cleaninfo`: Information about the epochs (bad/good epoch) and independent components (clean/EOG-related/EKG-related/noisy component).

The first entries in the file (`subject`, `task`, `stage`, `fileinfo`, `chaninfo`, `artinfo`, and `compinfo`) are taken directly from the up-to-date _[[metadata|The metadata file]]_ file, and are described there. The other four entries contain information about the segmentation, (a summary of) the data itself, and information about good and bad epochs and components.

# Segmentation information

The `trialinfo` entry in the file contains the epoch definition generated in [[step 5|Preprocessing-of-the-EEG-MEG-data#segmentation-of-the-data-s5]], either stimulus-related epochs (for task data) or continuous epochs avoiding artifacts (for task-free data). This entry is an structure with three fields:
* `trialdef`: A FieldTrip trial definition matrix, with as many rows as epochs, and at least three columns.
* `trialfile`: An array with as many entries as epochs, indicating the identifier of the file from which the epoch was obtained. If only one raw data file was provided, its value is always 1.
* `trialpad`: Length of the real data padding appended to each side of the epoch, in seconds. This data is not guaranteed to be artifact-free, and must be removed after filtering.

The `trialdef` field merits special attention. This matrix contains one row per epoch, and the first three entries in the row (the first three columns of the matrix) contain information about how to generate the epoch:
* The first column contains the beginning of the epoch, measured in samples since the beginning of the file.
* The second column contains the end of the epoch, measured, again, in samples.
* The third column contains the offset of the first sample of the epoch respect to the zero-time. It is only relevant in task-related data, where a zero-time can be defined, and in these cases is _usually negative (the first sample is, usually, before the zero time).

In addition to those three columns, the trial definition can contain as many columns as desired, describing extra information that is epoch specific. This is common in task data, as is useful to store information as the type of stimulus, the participant response, or the reaction time, but rarely used in task-free data.

# Summary of the data

The entries `erfdata` and `frequedata` contain the per-epoch data in the raw file, but only in the frequency band defined in [[step 5|Preprocessing-of-the-EEG-MEG-data#segmentation-of-the-data-s5]]. The `freqdata` entry contains spectra information, and is always present. The `erfdata` entry, on the other hand, contains time information, which is only informative for time-locked data, and therefore is only present in task data.

## Time-locked summary of the data


## Spectral summary of the data


# Epochs and components labeling information

The `cleaninfo` entry in the sketch file contains information about the good and bad epochs, as well as information labeling the different components. The information in this entry is generated in [[step 5|Preprocessing-of-the-EEG-MEG-data#segmentation-of-the-data-s5]] from the _[[metadata|The metadata file]]_ file, and updated in [[step 6|Preprocessing-of-the-EEG-MEG-data#manual-revision-of-the-segmented-data-s6]].