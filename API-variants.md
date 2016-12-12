**This page is purely for historical reference, the variant 1.b was chosen with some modifications. See [[Reference documentation]] for up-to-date information.**

If we stick to the DS/TS distinction as outlined in [API & Design of the plugin](Design discussion of the plugin). We need to decide how to actually implement this. (man would I love C-style generics in Java, would make this a lot easier).

_Note: "dependent" and "independent" are IMHO not a good way to name the methods, it looks similar to each other and will make the code harder to read and easier to make mistakes. In the code below I will use "index" and "dependent", but I am open to better suggestions._

# 1. Single-level indirection
The DataSeries class contains all important methods as "first class citizens".

First the parts that will be in all variants of the single-level API:

    interface DataSeriesTable {
      Class<?> getIndexDataClass();
      List<?> getIndexData();

      int entityToRow(CyIdentifiable entity); //returns -1 if no data for this entity
      int getDependentCount();
      Class<?> getDependentDataClass(); 
      List<?> getDependentData(int row);    
    }


Then see a few variants of the "specific" parts of code:

## 1.a No subtypes

    interface DataSeriesTable {  
      /* The common API */
      ...
      //Following methods throw exceptions, if the data is of the wrong type
      double[] getIndexDataAsDouble();
      String[] getIndexDataAsString();
      ...
      
      double[] getDependentDataAsDouble(int series);
      String[] getDependentDataAsString(int series);
      ...
      
      double[][] getDoubleMatrix();    
      String[][] getStringMatrix();    
      ...
    }

* **Pros:**
  * Single interface. No need to create separate services/tooling for different data types.
* **Cons:**
  * Most methods for DS processing will start with something akin to `if (ds.getDependentDataClass() != double.class) ...`.

## 1.b TS as subtype

In this case the DS will have no additional methods. 

    interface TimeSeriesTable extends DataSeriesTable{  
      double[] getIndexDataAsDouble();      
      double[] getDependentDataAsDouble(int series);     
      double[][] getDoubleMatrix();    
    }

* **Pros:**
  * Cleaner interface. 
  * Type safety. Methods that require TS declare it in their signatures.
* **Cons:**
  * Need a different subclass for each combination of dependent + independent type I want to support efficient computations with -> lots of boilerplate code.
  * Need a different service / different sets of method in a service for DataSeries and TimeSeries (and possibly the other types). (e.g. `getAllDataSeries`, 

## 1.c Independent type as generic argument

    interface DataSeriesTable<INDEPENDENT_TYPE> {  
      /* The common API */
      ...
      List<INDEPENDENT_TYPE> getIndexData(DataSeries data);
      INDEPENDENT_TYPE[] getIndexDataAsArray();
      Class<INDEPENDENT_TYPE> getDependentDataClass();
    }

Can be combined with either of the above approaches for dependent data. 
We should not have dependent data as type argument as this will not let us to use arrays of primitive types which are crucial for performance.

* **Pros:**
  * Type safety for independent data, while letting us have code that works with both TS expression data (independent is double) and expression data in different conditions (independent is String)
  *  Slightly alleviates the issues with the "TS as a subtype" implementation as I would only need one subtype per dependent data type.
* **Cons:**
  * Messy generics code in the service handling DSs. And possibly other places.

# 2. Two-level indirection
I encapsulate the a row of index/dependent data in a common class. Not sure about this, but seemed interesting to ponder.

# 2.a With generics
    interface DataSeries<T> {  
      Class<T> getDataClass();
      List<T> getData(DataSeries data);
    }

    interface DataSeriesTable<INDEX, DEPENDENT> {  
      int entityToRow(CyIdentifiable entity); //returns -1 if no data for this entity 
      int getDependentCount(DataSeries data);

      DataSeries<INDEX> getIndexData();
      DataSeries<DEPENDENT> getIndependentData(int row);
    }

# 2.a Without generics
The code is kind of obvious.

Both variants than have options similar to 1.a and 1.b to be able to return arrays of primitive types.