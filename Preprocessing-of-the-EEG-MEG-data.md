For the purposes of this pipeline, the pre-processing of the data consists on the detection, characterization and labeling of noise, artifacts, and broken channels. Nevertheless, the pre-processing section also includes the segmentation of the data into artifact-clean epochs, either segmented from external events or not.

The pre-procesing pipeline includes 8 "steps" explained below.

# General considerations

The database for the pre-processing consists on a series of files, namely the _[[metadata|The-metadata-file]]_ files, which stores both the metadata of the EEG or MEG file itself (sampling rate, number of channels and their labels, etc.) and the information of the different pre-processing steps undergone by the data (the definition of bad channels and artifacts, the definition and labeling of the independent components, etc.).

Throughout this pre-processing pipeline, most of the manual steps are performed through the [[data browser|The-data-browser]]. This code is an extension of FieldTrip's own data browser, and allows for the visualization of the data, the identification of broken channels and artifacts, and the visualization and labeling of the independent components. A complete definition of the features in the data browser can be found in the [[corresponding page|The-data-browser]].


# Creation of the database (s0)

The first step is to define the location of the EEG or MEG data, and to label these data correctly. This is done by means of the "times" file, located (by default) in the `meta/` folder (this is, file `meta/times` with no extension).

This file is a space- or tabulator-separated values file with the following structure:

```
Participant-ID   Task-ID   Stage-ID   Location-of-the-dataset   Beginning-time   Ending-time
```

Where the beginning (end) time is the time, in seconds, where the current task starts (ends) in the defined file. If the task starts (ends) in the beginning (ending) of the file, this field should be replaced by `NaN`.

For example, if we have one task starting at the beginning of the file and ending after 5 minutes, the corresponding entry in the times file would be:

```
participant-1   task-1   stage-1   participant-1_task-1.fif   NaN   NaN
```

If a task covers more than one file, several entries can be added for it, one per file, and the code will concatenate them. For example, if one participant (participant-1) has only one file, and another (participant-2) has two files, the corresponding entries would be:

```
participant-1   task-1   stage-1   participant-1_task-1.fif          NaN   NaN
participant-2   task-1   stage-1   participant-2_task-1_file-1.fif   NaN   NaN
participant-2   task-1   stage-1   participant-2_task-1_file-2.fif   NaN   NaN
```

In the same line, if a task is split in two parts in the file, with an in-between segment that needs to be avoided (for example, an acquisition setup with two resting states acquisitions separated by a task), several entries can also be added, with the adequate start and end values. For example, if the file for one participant (participant-2) contains 300 seconds of a task (task-1) starting in the beginning, then 300 seconds of another task, and after it the task is the same again (task-1), the corresponding entries would be:

```
participant-1   task-1   stage-1   participant-1_task-1.fif   NaN   NaN
participant-2   task-1   stage-1   participant-2_task-1.fif   NaN   300
participant-2   task-1   stage-1   participant-2_task-1.fif   600   NaN
```

After this, executing the script `s0_createMetaFile.m` will generate the project database, and store it (by default) in the `meta/` folder (this is, file `meta/times.mat`).

# Automatic detection of artifacts (s1)
_Main article: [[Automatic detection of artifacts]]_

Once the database has been created, we can start the pre-processing itself. The first step is to identify the artifacts present in the data, firstly by automatic means using [FieldTrip's automatic detection algorithm](https://www.fieldtriptoolbox.org/tutorial/automatic_artifact_rejection/).

The code allows for the automatic detection of 3 different types of artifacts, each detected separately and stored with the corresponding label:
1. Blinks and eye movements, using the channels defined in `config.channel.eog`. FieldTrip is able to automatically detect many electrooculogram channels when using the generic definition "EOG".<br/>The search for this kind of artifacts can be disable by setting `config.lookfor.eog` to `false`.
1. SQUID jumps, using the channels defined in `config.channel.jump`. Generic channel descriptions as "MEG" or "EEG" can be used here, and FieldTrip will recognize most of them.<br/>The search for this kind of artifacts can be disable by setting `config.lookfor.jump` to `false`.
1. Muscular artifacts, using the channels defined in `config.channel.muscle`. Generic channel descriptions as "MEG" or "EEG" can be used here, and FieldTrip will recognize most of them.<br/>The search for this kind of artifacts can be disable by setting `config.lookfor.muscle` to `false`.

Executing the script `s1_artifactExtraction.m` will 1) load all the data files for each combination of participant, task, and stage ID; 2) extract the metadata from these files; 3) look for the requested artifacts; and 4) store all this information as a _[[metadata|The-metadata-file]]_ file in (by default) the `meta/trl/` folder, with the name `participant-ID_task-IDstage-ID.mat`.

This script also allows for some extended options, like channel renaming, that listed in the [[main article|Automatic-detection-of-artifacts]].


# Manual revision of artifacts (s2)
_Main article: [[Manual revision of artifacts]]_

The automatic detection of artifacts is useful, but it relies on a very fine tuning of the parameters. Even with this fine tuning, it usually gives false positives (i.e., marking as an artifact a fragment where no artifact is present) or negatives (i.e., not noticing a real artifact in the data). Therefore, human intervention is usually needed and desired. In this pipeline, the manual revision of artifacts is used in steps 2 and 4a.

Executing the script `s2_artifactReview.m` allows for the revision of the artifacts currently defined, either in the previous step (s1) or in previous executions of this script (this is, can be applied iteratively until an optimal result is achieved). The script loads the _[[metadata|The-metadata-file]]_ file generated in the previous step and the corresponding data, and shows the time series together with the artifacts using [[a modified version of FieldTrip's data browser|The-data-browser]].

The data browser shows the artifacts as shadowed areas in different colors, namely: 1) light red for blinks and ocular movements (labeled as "eog"); 2) purplish-blue for SQUID or electrode jumps (labeled as "jump"); 3) green for electromyographic artifacts (labeled as "muscle"); and 4) grey for a wildcard marker (labeled as "visual") to add artifacts or mark segments as invalid without assigning one of the previous labels. The modification of the artifacts definitions will be "remembered" in the _[[metadata|The-metadata-file]]_ files when the data browser is closed.

Additionally, the data browser allows for the labeling of "bad channels", this is, channels where the recorded activity is not related to electrophysiological data, but to a bad connection or an amplifier-related problem. The channels marks as "bad" here are stored together with the metadata, and "remembered" in the _[[metadata|The-metadata-file]]_ files when the data browser is closed.

A complete definition of the features in the data browser can be found in [[the corresponding page|The-data-browser]].


# Extraction of the independent components (s3)
_Main article: [[Extraction of the independent components]]_

The process of recording electrophysiological data is greatly limited by the fact that many of the mechanisms in the body (and outside of it) produce signals indistinguishable from those of interest. In the case of EEG and MEG the information of interest comes from the brain, but other body functions (e.g., the heart beats, the muscle contractions, the movement of the eyes) or external sources of noise (e.g., the power line) are also recorded by the system. This is similar to the [cocktail party problem](https://en.wikipedia.org/wiki/Cocktail_party_effect), and the [blind source separation (BSS)](https://en.wikipedia.org/wiki/Signal_separation) is a natural way to try to solve it.

Briefly, BSS consists in finding an optimal projection of the data such that the statistically independent "sources" of the recorded data can be easily distinguished. In the pipeline presented here we use second order blind identification (SOBI) to achieve this separation. The use of SOBI arises from several tests performed in the [Center for Cognitive and Computational Neuroscience](https://meg.ucm.es) that indicates that its performance in separating the different components of interest is superior to other BSS methods. Nevertheless, your experience might be different, and the BSS algorithm can be changed without affecting the rest of the pre-processing pipeline.

Executing the script `s3_extractIC.m`performs this component analysis over the data. In order to find an optimal projection for data with different orders of magnitude (for example, EEG and MEG data, or gradiometers and magnetometers in Neuromag systems), the component analysis is performed separately for each of the channel groups defined in `config.channel.data`. Furthermore, neither the channels marked as "bad" in previous analyses nor those defined in `config.data.ignore` are taken into account for it. The result is stored along with the rest of the metadata, and can be used in the next steps.

In order to get a good estimation of the real independent components of the data, not affected by noise, the segments marked as artifacted will not be included in the SOBI algorithm. The only exception in the default configuration are the eye-related artifacts (blinks and eye movements), as these artifacts are usually easy to remove using this procedure. The labels of the artifacts **not** to be included in the analysis can be defined by modifying the value of `config.artifact`.


# Manual labeling of the independent components (s4)
_Main article: [[Manual labeling of the independent components]]_

Once the signal has been projected over independent components in the previous step, it is possible to identify some interfering signals. In particular, it is possible to easily identify the eye-related components (blinks and eye movements) and the heart-related component (given the power of the heart contraction, the EKG can be observed almost in any part of the body). Although several algorithms have been developed to automatically identify the independent components (see, for example, [ICLabel](https://github.com/sccn/ICLabel)), in this pipeline the identification is made manually.

Executing the script `s4_selectArtifactsICs.m` allows for the identification of these components. The script loads both the metadata (with the independent components added in the previous step and the labels added in previous executions of the current one) and the data, and shows it using the data browser. The information is similar to that displayed in step 2, but there are several differences: 1) instead of the channel, each time series displayed in the data browser represents one independent component; 2) the independent components are displayed separately for each channel group selected in the previous step; and 3) the topological map (map representing the contribution of each channel to the current component, with spatial meaning) appears by the side of the component label.

In addition to the data browser, a dialog window appears asking for the components to label as either EOG (eye-related components) or EKG (heart-related components), and upon accepting this dialog box, two new data browser windows will appear: the first containing the original data, and the second with a simulation of the data after removing the indicated components (both eye- and heart-related). If the result is satisfactory, the new labeling of the components will be stored, and the code will load the next file. If the result is not satisfactory, the user can go back and change the definition of the artifactual components.

A complete definition of the features in the data browser can be found in the [[corresponding page|The-data-browser]].

## Manual revision of eye-related artifacts

The eye-related artifacts are problematic in two ways: 1) the interference is usually much larger in amplitude than the signa of interest, virtually destroying the useful information; and 2) if the participants blinks or moves her/his eyes during or near the presentation of a stimulus, it is not possible to guarantee that he/she perceived it in the desired moment, invalidating the trial. The second issue is related to the task underwent by the participant, and can or cannot be solved depending on it. On the other hand, removing the eye-related signal from the mixture of signals that is the EEG or MEG recording virtually solves the first issue. Therefore, after the removal of eye-related components, some eye-related artifacts can disappear.

Executing the script `s4a_reviewBlinkArtifacts.m` allows for the redefinition of the artifacts presents in the data, but after removing the components marked as artifactual in the previous step. This is, this step is similar to the step 2 (s2), with the only difference that the eye- and heart-related components are removed from the data.

Any artifact type can be added or removed in this step (sometimes removing the heart-related artifact can remove a "peak" in the data previously identifies as a SQUID jump, for example). However, the main purpose of this step is to remove those segments marked as eye-related artifacts but that no longer show this interference.


# Segmentation of the data (s5)
_Main article: [[Segmentation of the data]]_

All the labeling made until this moment are stored in the _[[metadata|The-metadata-file]]_ files, and each step loads both these files and the corresponding data files, which remain untouched. Also until this moment, the data has only been labeled, indicating bad channels, bad segments (this is, artifacts), or bad (independent) components.

The idea behind the current step is to segment the continuous data into epochs, either consecutive (for task-free data) or depending on markers (for task data), in such a way that the artifacted segments are avoided, and the bad (independent) components removed. This segmentation process is different for task and task-free data, so either of two separated scripts (`s5a_extractSketch_task.m` and `s5b_extractSketch_resting.m`) can be used.

In either case, the result of this segmentation step is not real usable data, as artifacted segments or bad components can leak through the previous steps. These codes generate a _[[sketch|The-sketch-file]]_ file per each channel group (defined for the extraction of independent components) and stored in (by default) `data/sketch/` with the name `participant-ID_task-IDstage-ID_channel-group.mat`. This file contains a summary of the information of each epoch, but with a much lower weight (and definition) than the real unprocessed data (thus the name). A complete definition of the contents of this file can be found in [[the corresponding page|The-sketch-file]].

## Segmentation of task data

The script `s5a_extractSketch_task.m` generates sketches of the epoched data according to a trial definition. This trial definition can be either 1) generated on the fly, using a trial definition function (similar to [those used in FieldTrip](https://www.fieldtriptoolbox.org/example/making_your_own_trialfun_for_conditional_trial_definition/)) provided using the field `config.trialfun`; or 2) provided by a _[[behavioral|The-behavioral-file]]_ file containing the trial definition for each participant, task, and stage, stored in (by default) `meta/beh/`, and named `participant-ID_task-IDstage-ID.mat`.

The script generates two separated summaries of the data:
* A time series, per channel and epoch, containing a summary of the evoked response, and filtered in the band defined in `config.erfband`.
* A spectrum, per channel and epoch, for the band defined in `config.freqband`. As the epochs in task data can be too short to extract an informative spectrum, the segments are extended, if required, to a minimum length defined in `config.segment`.

The _[[sketch|The-sketch-file]]_ file generated by this file contains **all** the epochs defined by the trial definition, but those contaminated by artifacts as marked as "noisy" epochs. An epoch is considered as contaminated (and, therefore, noisy) when an artifact occurs in some ''critical window'' relative to the zero time of the epoch. These windows can be defined using the `config.crittoi` variable, as a two-column matrix where each row represents a critical window, the first column indicates the beginning of the window, and the second column the end of the window, both in seconds relative to the epoch zero-time.

## Segmentation of task-free (resting-state) data

The script `s5b_extractSketch_resting.m` segments a continuous recording into overlapping or non-overlapping epochs of the desired length, and avoiding the artifacted segments. The length of the segment is provided in the variable `config.segment`, and the amount of overlapping in the variable `config.overlap`, both defined in seconds.

To avoid the artifacts, the data is segmented from the beginning of the data of interest in the file (defined in the "times" file, see above) in epochs of the requested length, with the requested overlap, until an artifact is found. The epoch containing the artifact is discarded, and the code jumps to the end of the artifact. The data is, then, segmented from this point onwards in epochs of the requested length, with the requested overlap, until another artifact is found. The result is, therefore, an optimal segmentation of the artifact-free data.

The script generates one summary of the data: a spectrum, per channel and epoch, for the band defined in `config.freqband`. No time series are generated by this script.


# Manual revision of the segmented data (s6)
_Main article: [[Manual revision of the segmented data]]_

The _[[sketch|The-sketch-file]]_ files generated on the previous step contains a summary of the data, in the form of spectral data and, in task-related data, also evoked responses. In this step we can further study this data to identify and remove artifacts or noisy components. This is possible by using a graphical interface where data is shown in different ways, and either epochs or components can be labeled as "good" or "bad". Here we only show a conceptual view of the step, but a detailed description is provided in the [[main article|Manual-revision-of-the-segmented-data]].

The _[[sketch|The-sketch-file]]_ file stores information (spectrum or time series) separately for each channel and epoch. When dealing with resting state data, only artifact-free epochs are stored, and when dealing with task-related data all epochs are stored and artifacted epochs are labeled as such (see previous step for more information on this). However, "strange" epochs can appear, where the properties of the data (mainly the spectral activity) is different from the rest of epochs. This usually means that the epoch is artifacted, even when there is no visible artifact (or it was missed) in the data. This step shows both the individual and average per-epoch spectra, and allows to re-label epochs on the fly, and see how this change affects the average spectrum.

The _[[sketch|The-sketch-file]]_ file also contains the mixing and unmixing matrices for the independent components. This mean that the components can be extracted and modified on the fly. In a [[previous step|Preprocessing-of-the-EEG-MEG-data#manual-labeling-of-the-independent-components-s4]], the components have been labeled according to their time series, where it is relatively easy to identify eye- and heart-related components. However, other components can be easily identified when studying their spectrum, as is the case of narrow band noises (e.g., the power line noise, or the vibrations of the magnetically shielded room in MEG) or other heart-related components. This step shows the individual spectrum for each component, keeping the labels introduced in [[previous steps|Preprocessing-of-the-EEG-MEG-data#manual-labeling-of-the-independent-components-s4]], and allows to re-label the components. In addition to eye- (no identificable by their spectrum) and heart-related components (identificable, as their spectrum has a characteristic comb-like shape), the components can also be labeled into a more general "noisy" category. Different labels will be dealt with in different ways in the next step, so it is important to label each component correctly.

Contrary to the rest of scripts, the changes are not save automatically, but it can be manually triggered by clicking the "Save" icon (the usual icon, a floppy disk) in the interface. These changes are stored in the `sketch` file, and will be there for the next iteration or following steps.


# Final creation of the epoched data (s7)
_Main article: [[Final creation of the epoched data]]_

The final stage in the pre-processing section is saving the clean epochs for analysis. Data was already segmented in a [[previous step|Preprocessing-of-the-EEG-MEG-data#Segmentation of the data-s5]], but one further step was made to get cleaner data. Contrary to the most of the pre-processing of steps, this final step reads the metadata from the _[[sketch|The-sketch-file]]_ file, instead of the _[[metadata|The-metadata-file]]_ file. This is because the _[[sketch|The-sketch-file]]_ file contains, originally, the same metadata, but the changes included in the [[previous step|Preprocessing-of-the-EEG-MEG-data#Manual-revision-of-the-segmented-data-s6]] only update the former.

The script `s7_saveSegments.m` loads the updated metadata from the _[[sketch|The-sketch-file]]_ file together with the original data files, segments the data (keeping only the clean epochs), and removes or fixes the bad (independent) components. Both the segmentation and the removal of components are based on the prior labeling, but this script includes several options.

Firstly, the epochs are those [[previously defined|Preprocessing-of-the-EEG-MEG-data#Segmentation of the data-s5]] and labeled as clean, and are stored together with real data padding. The length of this padding is provided in the variable `config.padding`, and its function is to add information about the context of the epoch, mainly to avoid [[edge artifacts|Edge effect]].

Secondly, the independent components are treated differently according to their label. The default settings are as follow:
* Eye-related components are not completely removed, by high-pass filtered. As both eye movements and blinks are slow artifacts, removing the low frequency (below 10 Hz) information of the component removes these artifacts while keeping useful information in higher frequencies.
* Heart-related are selectively removed using [[KALIMA]]. This behavior can be disabled, and these components can then be completely suppressed.
* General noise components are removed completely.

The output of this script is the _[[segments|The-segments-file]]_ file, stored in (by default) `data/segments-split/`. As the _[[sketch|The-sketch-file]]_ files are generated and processed separately per channel group, and this script loads those files, the _[[segments|The-segments-file]]_ files generated by it are also separated per channel group, and have the name `participant-ID_task-IDstage-ID_channel-group.mat`. This behavior will be modified in the future to automatically merge the scripts, but in the meanwhile, the script `s7a_mergeSegments.m` can be used to merge all the channel groups in one single file per participant, task, and stage, stored in (by default) `data/segments/` with the name `participant-ID_task-IDstage-ID.mat`.