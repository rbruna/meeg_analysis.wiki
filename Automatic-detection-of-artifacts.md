## Other features

### Channel renaming

As indicated above, FieldTrip is able to identify channels pertaining to several generic groups, as "EOG" or "MEG". To do this, the code uses the labels of the channels, and compares them against a database. In occasions, the names of the channels in the data are not informative (for example, "X1" for "External channel #1") and FieldTrip will fail at detecting its nature.

To avoid this, it is possible to rename some channels of the data in this step, and the change will be stored together with the rest of metadata. The code allows for the renaming of three groups of channels:
* The channels listed in `config.physio.EOG` will be renamed as electrooculogram channels, using the generic name "EOG###" with "###" the number of order of the channel in this list.
* The channels listed in `config.physio.EKG` will be renamed as electrocardiogram channels, using the generic name "EKG###" with "###" the number of order of the channel in this list.
* The channels listed in `config.physio.EMG` will be renamed as electromyogram channels, using the generic name "EMG###" with "###" the number of order of the channel in this list.


### Special modes

By default, the artifact extraction uses the database generated in the previous step. However, there are other two modes of working:
1. The default mode is to load the database generated in the previous step, and look for the data files indicated there under the root path defined in `config.path.raw`.
1. A second mode looks for all files in the folder `config.path.raw` and uses the [https://mathworks.com/help/matlab/ref/regexp.html regular expression] defined in `config.path.regexp` to extract the participant and task ID from the file name.
1. A third mode looks for all files in the folder `config.path.raw` matching the pattern defined in `config.path.patt` and uses the file name as participant ID and "task" as the generic task ID.

Although all three modes can be used, we recommend using the `times` file, as it provide a much better control of the data.