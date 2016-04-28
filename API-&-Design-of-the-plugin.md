General: let's use TS for time series. Let's use "entity" to mean either edge or a node.

Personal comments/opinions are marked with **Name:**.

# General principles
* TSs can be associated with both nodes and edges (e.g. a TS for gene expression levels associated to nodes and a TS for a predicted regulatory effect of one gene on the other associated with edges). In principle TS can also be associated with a network, but I do not see many use cases for that.
* TSs should behave similarly to columns in entity tables - i.e. the "type" of the series is defined once for the network and individual rows have their specific data, but conforming to the given type. 
  
  _Note: The above assumes that in a typical network all TSs have defined values for most nodes. I guess this is true in practice. Further if you need specific data for each node, the plugin would have to be very flexible and complicated to help with all of the thousands of possible scenarios._
* In particular, the time points at which the data in the TS is defined are part of the "type".

**Matthias**: 
- The special case of TS with only 1 time point must be supported, i.e. code requiring more than 1 time point must handle the special case (for instance steady state as 1 time point timecourse).
- Multiple TS per network must be supported
- It would be great if we could solve the more general problem of 'DataSeries', with the 'TimeSeries' being a special case of it. I.e. their is one column (Double) in the data which is changing for the different rows (in the case of a TS this is the time). In other cases this could be a condition which is varied (for instance different experimental conditions). Some functionality is than only available for TimeSeries and not the parent class 'DataSeries'. This would than allow to step through the condition analogue to stepping through time.

**Scooter**:
- I don't think we can assume that most nodes are going to have TS data.  For example, if I'm mapping a TS expression array data set onto a pathway, there might be many nodes in the pathway that weren't part of the experiment.
- I'm liking the idea of 'DataSeries', for several reasons.  First, it's a nice generalization.  If we think of TS for a second as a independent variable (time) and one or more dependent variables (say, expression), you can imagine lots of circumstances where we could have variations on this.  Second, most storage schemes we've talked about will work with a more general DataSeries, so we avoid duplicating work.  Third, it sort of resolves (to a limited extent) the issue talked about down below of discrete TS data at least for storage.  Much of the code dealing with accessing the data would work for both continuous and discrete data and multiple data types.  As has been pointed out, the specific TS app could be limited to double, but there's the possibility for other apps to build on the core data storage API.

# Data type of individual TS elements
The plugin could either be made to handle TS with elements of any type supported by Cytoscape, or we could limit it to just double (as in the current implementation).
* **Pros of using doubles only**
  * Simple API
  * There are a lot of operations on TSs that make sense only for doubles: e.g., interpolation, moving average, averaging multiple TSs
  * TSs of doubles can be visualised straightforwardly (as a line chart), TSs of other types require completely different visualisation approach
  * TSs of discrete types would probably have a lot of repeated values in consecutive time points and would therefore be better handled by [DynNetwork](http://apps.cytoscape.org/apps/dynnetwork).
* **Cons of using doubles only**
  * Someone will certainly have use cases for other data types.

**Martin**: At present I guess a better way is to stick with doubles and if there is a need to handle discrete TS, have a different plugin handle that with visualisation and TS operations tailored to the discrete case - when handling both discrete and continous TSs in one code, a lot of methods would just start with an `if (isDiscrete())` anyway...

**Scooter**: If, as Matthias suggests, we're thinking about potentially thinking in terms of "Data Series" for a base API and Time Series as a specialization, then "Data Series" should certainly support all of the base types.  I agree that TS would only need to support double, at least for now.

# Time series storage

I see 3 basic reasonable ways to store TSs in Cytoscape:

1. A bunch of columns in the entity table
2. A a single list column in the entity table
3. A separate table where each column (except a primary key) represents a time point. The entity table then has a column that references the primary key of the separate table.

I think 1 and 2 are the preferred ways, both having strengths for different use cases, but I can envision sensible uses of 3. The important point is that there is no single best way to store the data. Therefore the plugin should be flexible in data storage.

**Matthias**: For me 3 is by far the preferred way.
- Con 1 & 2: This pollutes the entity table (many unneccessary columns and data is mixed with other attributes). The table becomes unreadable (I often have >100 time points which does not work putting them in columns)
- Con 1 & 2: It becomes very difficult to handle multiple timeseries. Most of my data are csv tables with time as rows and columns as ids. I have many of this table which I want to load for one network (many simulations), not only one table for the network. Storing just one such "experiment/simulation set of TS" as a separate table makes things much more easy and managable. One can just create a table per csv and set the reference to the respective table when it should be used. How would one store multiple TS for the same network with approach 1 & 2 ?
- Con 2: It becomes very difficult to work with the data. One has to create an internal table for the data analysis no matter what. In addition there are issues if the time points are not at the same times for different entities or unevenly spaced, ...
- Pro 3: One has one table per experiment/simulation which only contains the time series data. One can do the data analysis/visualization easily from this table(s). There is encapsulation of the TS data.

The public TS interface defines a list of _input columns_ in the entity table that define the data. For 1) it is all the columns involved, for 2) it is the single list column and for 3) it is the column containing the key. It is important that the input columns are part of the API so that you can check dependencies or prevent columns from deletion if they are part of a TS.

The TS further contains the definition (list) of time points. It is also has a method to provide the actual TS data (a list of values) given a CyRow. However, the way the input columns are transformed to yield a list of values for the TS is different across implementations. 
A nice feature of the above design is that it is possible to let plugins register their own TS implementations to define their own storage schemes for TSs if necessary (e.g. task specific database), while taking advantage of all TS support provided by the core or other plugins. 

**Scooter**:  If we're thinking of TS on top of DS, then many of the storage details are hidden at the DS layer.  We could use CyTables, but we certainly don't have to.  We can handle the session serialization separately.  About the only real advantage using CyTables has is that if they are associated with an entity, they will be serialized in the XGMML output.  I'm not sure that's a major advantage.  I would store the data using an internal data structure -- still tabular, of course, but with a header that includes all of the information about the dependent variables and their associated independent variables, or sets of independent variables that go together.  This would be *much* more efficient to work with from a computational point of view, and easier to hook up to various kinds of backends.  We could certainly implement something in the API that looks like CyTable (could even implement CyTable if we wanted to), but believe me, there is lots in the CyTable implementation that works really well for associating them with entities that we might not want to deal with.  So, I can think of an API that looks something like:

    public List<DataTable> getAllDataTables(); // Add CyNetwork as an argument?
    public DataSeries getDataSeries(DataTable dataTable, CyIdentifiable entity);
    public int getDependentCount(DataSeries data);
    public List<?> getIndependentData(DataSeries data);
    public List<?> getDependentData(DataSeries data, int series);
    public double[][] getDoubleMatrix(DataSeries data); // Throws error for discrete data

The idea is that there are two layers: a DataTable which has a bunch of metadata and the actual data series for each entity.  There should be 0 or 1 independent data vectors and 1 or more dependent vectors.  That way, we can easily support things like scatterplot data.

## Distraction: Computed TSs

Getting a bit ahead of ourselves, the scheme lets you have a TS that is computed - e.g. the input columns represent a coefficients of a polynomial that you then evaluate at all the time points. Now this maybe a little clunky in some scenarios, because when the TS is computed why would you have a fixed list of time points? But in some cases, the computation depends heavily on the timepoints chosen (e.g. TS computed by numerically integrating a formula with the Euler method. **Martin:** I actually have a use case for this! ) so fixing the time points seems sensible and would simplify the API.

OTOH, computed TSs could be a different beast than data-based TSs and not have any fixed time points. This would slightly simplify the API at the cost of some repetitions in code and give you some nice "algebra" as in 

    DataTS + InterpolationMethod = ComputedTS
    ComputedTS + TimePoints = DataTS

Once again, the actual implementations of computed TSs could be provided by additional plugins.

Last but not least, Computed TSs could also perform operations on multiple TSs (e.g. average) which would automatically update with changes to input data. In most cases you would probably want to actually store the computed result separately, but I see some interesting uses for automatically updating TSs.

Storage-wise, if TS definitions are stored in a separate table, plugins have enough flexibility to store anything they need to define their TS implementations (add columns for plugin-specific data etc.).

## Sets of TSs

The representation above however does not handle well sets of time series (e.g. repeated measurements of gene expression profiles). 

**Martin:** I however do not think, there is a good way to support this without making the whole model ugly and ultra complicated. I guess that in Biology you usually have only few repeated measurements (if any) so adding separate TS for each measurement seems manageable. 
**Matthias:** I think the data storage of a TS via a separate Table (see above 3.) supports multiple repeats very nice out of the box. For every repeated measurement/simulation one separate TS table can be added. One master (active TS) table reference exists. Switching the measurement/repeat is than just changing the reference the the active table. I mainly have simulation data which has many repeats and many time points, so an efficient way of switching between the TS is a crucial factor.


# Type safety
Should we enforce - at compile time - that a TS that is associated with edges cannot be used with nodes and vice versa?
* **Pros**
  * Type safety 
* **Cons**
  * Would require messy use of generics everywhere including things like `<? extends TimeSeries<? extends CyIdentifiable>>`
  * I may want to have a TS shared by both edges and nodes.
  * I would probably need runtime checks for TS correctnes (e.g. existence of input columns) anyway.
  * Since TSs need to operate on CyRow anyway and there is IMHO no direct way to get a CyIdentifiable or at least the class of the associated CyIdentifiable from the CyRow or vice versa, type safety would force part of the API calls to include **both** CyIdentifiable/Class and CyRow where CyRow would suffice without type safety.

**Martin:** I love type safety very much, but the cost seems quite high...

# Current time
For visualisation purposes (to map to visual properties) there should be a notion of "current time" so that a value of the TSs at current time can be fed to VizMap. I see two possibilites:

1. Current time is kept in the network table (all TSs have the same current time)
2. Current time is a property of the TS (each TS can have a different current time)

The current time and TSs can then be made available as a formula for the equations package. We could also have an implicit hidden column for each TS showing the current time.

# Visualization
Important things for visualization
- actual data points have to be shown (with some interpolation line if wanted), i.e. some 'o-' style
- it must be possible to see the numerical values, i.e. the table with TS data & the TS graphs at the same time. This is not working if the visualization is in the Table Panel (-> move to Results Panel).
- multiple curves must be displayed, i.e. if selecting multiple nodes/edges with time course data multiple curves have to be shown

# Performance
Large TS have to be supported efficiently. Applications are for instance
- affimetrix genome-scale time course measurement mapped on genome-scale metabolic networks (10 000 nodes, 48 time points)
- dynamical FBA simulation in genome scale networks (~4000 nodes, 500 time points)

Any thoughts?
