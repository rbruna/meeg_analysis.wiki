The data browser is the main way to interact with the bad channels and artifacts definitions. It is based on the [data browser](https://www.fieldtriptoolbox.org/faq/how_can_i_use_the_databrowser/) included in 2016's FieldTrip, with some additions that were not available at the time, and some optimized coding (at the cost of some lost of functionality). It might be the case that many of the modifications are available (or probably improved) in current version of FieldTrip's code.

The code provides, first of all, a visualization tool for the EEG and MEG time series, with different colors for different channels (in this pipeline the default behavior is display different data types in different colors, to easily distinguish EEG, MEG and physiological data). It also displays the markers (i.e., _triggers_) present in the data for he inclusion of contextual information or synchronization of task-related data. In the case of independent component data, the data browser also includes a layout indicating the contribution of each channel to each component. Last, it also allows for viewing (and modifying) the location and duration of the artifacts defined for the data.

Each of the features is detailed in the following sections.

# Visualization of channel data


# Visualization of component data


# Visualization and modification of artifacts


# Visualization of markers in the data