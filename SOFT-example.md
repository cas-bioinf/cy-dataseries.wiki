#Enriching network with expression time series from Gene expression omnibus

To follow this example, download the [sample data](https://github.com/martincerny/cy-dataseries/wiki/sampleData/softExample.zip). It contains a Cytoscape session with B. subtilis regulatory network (file "Arrieta-Ortiz-et-al-2015_EV5.cys") from (Arrieta-Ortiz et al. 2015, [original source](http://msb.embopress.org/content/11/11/839#DC8)) 
and expression time series collected under mild potassium acetate stress (file "B.subtilis-expression (GDS5652).soft"; taken from Ter Beek A, Wijman JG, Zakrzewska A, Orij R et al. 2015, [original source](https://www.ncbi.nlm.nih.gov/sites/GDSbrowser?acc=GDS5652)).

You can either watch a [video tutorial](https://youtu.be/mus0EPrexek), or follow the steps below.

  1. Open the session ("Arrieta-Ortiz-et-al-2015_EV5.cys").
  2. Go to `File -> Import -> Data Series -> From SOFT file` (SOFT is the file format used by Gene Expression Omnibus - see [the specification](https://www.ncbi.nlm.nih.gov/geo/info/soft.html) for more details). 
     
     [[https://github.com/martincerny/cy-dataseries/wiki/examples-img/import_ds_soft_menu.png|alt=import menu]] 
  3. Choose the "B.subtilis-expression (GDS5652).soft" from the sample data directory.
  3. The SOFT file import dialog is shown.

     [[https://github.com/martincerny/cy-dataseries/wiki/examples-img/import_soft_dialog.png|alt=import SOFT file dialog]] 
  4. Fill in the basic information:
     1. Name of the data series (let's say "Expression KCH3COOH")
     5. We want to import as "Time series" - this means that both the data and the indices (column names) are numbers. If we had measurements in multiple conditions 
        (e.g. several treatments vs. control) we would use "Named numeric series" where the indices (column names) are text (strings).
     6. We want to map the series to our network so we keep the checkbox on.
  5. Import the correct columns. Note that we have two columns containing gene identifier, so we uncheck "Import all columns" and uncheck the "ID_REF" column to not import it. 

     [[https://github.com/martincerny/cy-dataseries/wiki/examples-img/import_soft_column_selection.png|alt=choosing columns to import]] 
  6. Time series require the indices (column names) to be numbers, but the indices in the data are strings (e.g., "GSM1328826"), so we need to provide manual index values. 
     We see in the column descriptions, that the samples correspond to 0 - 50 minutes, so we give "0,10,20,30,40,50" or "0:10:50" (equivalent Matlab notation) to give proper values. 
	 
     [[https://github.com/martincerny/cy-dataseries/wiki/examples-img/import_soft_index.png|alt=setting manual index values]] 	 
  7. Click "OK" to import. The series has been imported, but it is not connected to any network. Now, we see the "Map data series" dialog that lets us create such a mapping.

     [[https://github.com/martincerny/cy-dataseries/wiki/examples-img/import_soft_map.png|alt=mapping dialog]] 
  8. We choose the "net-child" as our target network. We want to map the nodes (as nodes represent genes). The mapping uses a column in the node table to contain a foreign key into the data series. 
     We want to keep the default (create new column).
  9. The only thing that remains is to determine how the mapping is actually chosen. We can match the row names of the series to a column that contains the names (in the same format). 
     In our case this is the "geneName" column.
  10. We're done! Know when you show the "Data series visual" panel (bottom), and click on a node or an edge, you se the expression profile of the corresponding genes. (screenshot).

     [[https://github.com/martincerny/cy-dataseries/wiki/examples-img/import_soft_final.png|alt=final state]] 

The session with the time series imported and mapped is saved as "Arrieta-Ortiz-et-al-2015_EV5_final.cys" in the sample data.    