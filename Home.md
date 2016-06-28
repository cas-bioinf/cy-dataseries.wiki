This plugin is still in prototype phase, active development is underway. See [API & design page](https://github.com/martincerny/cy-dataseries/wiki/API-&-Design-of-the-plugin) for some design principles and discussions that led to the current state.

# What works
* All functionality is accessible through the Apps->DataSeries menu.
* Time series (TS) are mostly implemented
* There is a nice import dialog for importing TSs in various formats.
* Data series can be mapped to edges/nodes through a column of type int that is a foreign key for the data series. The only user friendly way to set it up (so far) is when the mapping is created - a string column can be used to find appropriate data series entries by their row names.
* TSs of a selected nodes or edges and their neighbourhood is visible in the "Data Series Visual" table panel.
* TSs and mappings are saved and loaded with the session.
* The complete time series (unprocessed) are displayed in the "Data Series" panel

# Package structure of the plugin
* cz.cas.mbu.cydataseries main public interfaces of the plugin
* cz.cas.mbu.cydataseries.dataimport public interface for importing data series and custom import methods
* cz.cas.mbu.cydataseries.internal Implementation of the plugin's services + GUI tasks
* cz.cas.mbu.cydataseries.internal.data Implementation of the various types of DSs and abstract classes to help implementation of further types
* cz.cas.mbu.cydataseries.internal.dataimport Implementation of the DS import + import providers
* cz.cas.mbu.cydataseries.internal.ui All dialogs/panels used by the plugin.

# Implementing new types of DSs
* The method is the same for implementations within the plugin and for implementations in other plugins.
* Implement the actual DS class (possibly inherit from from AbstractDataSeries or other helpers in cz.cas.mbu.cydataseries.internal.data, see TimeSeriesImpl for a minimal example)
* Implement and register a DataSeriesStorageProvider service for the class (possibly inherit from AbstractDataSeriesStorageProvider which is suitable for save/load of all tabular data series, see TimeSeriesStorageProviderImpl for a minimal example)
* Optional: To take advantage of the DS import dialog for importing the new DS type, implement and register a DataSeriesImportProvider which hides most of the heavy lifting (you just need to be able to create your DS from an array of string values). See TimeSeriesImportProviderImpl for an example.

# Issues to be resolved:
 * Mapping between DSs and entities is not bound to a network (e.g., it is assumed that all columns of the same name in all node tables will have the same mapping), this simplifies implementation but is a questionable choice.
 * It is not clear how different types of data series would feed into DataSeriesVisualPanel (maybe a provider scheme relaying on JFreeChart structures?)
 * The response of "data series visual" panel to selection is inefficient

