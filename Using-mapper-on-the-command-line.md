
Python mapper allows for a user to run the algorithm with a few preset functions.  If someone wanted to create a script that used the python mapper implementation, it may prove challenging to do that without extensive knowledge of the module.   Here, we will walk through the steps required to run the algorithm.  


### Dependencies
We need to import mapper (and everything associated with mapper). 
We will need the numpy module to load our data.  
We need matplotlib.pyplot to actually graph the data.
```python
import mapper
import numpy as np
import matplotlib.pyplot as plt
```
The next step is to import the point cloud data.  Python will  need the full path of where the data is.  On the CSG machines, this involves /mnt/nfs/netapp2/students/{YourHawkIDHere}/ as a prefix.  We will use the exampleshapes for this example, but show the code for loading .csv files as well, since it is a common form to see datasets.
```python
#using the .csv.gz extesnion
filename = '/mnt/nfs/netapp2/students/{YourHawkIDHere}/mapper/exampleshapes/camel-reference.csv.gz'
```
This function will extract point cloud data from a number of different extensions.
```python
def retrievedata(File):
    '''Taken from the MapperGUI
    slightly modified to work outside of a class
    '''
    se =os.path.splitext(File)
    ext = se[1]
    if ext == '.gz':
      ext = os.path.splitext(se[0])[1] + ext
    if ext == '.npy':
        inputdata = np.load(File).astype(np.float)
    elif ext == '.csv':
        inputdata = np.loadtxt(File, delimiter=',',
                                      dtype=np.float)
    elif ext == '.csv.gz':
        import gzip
        with gzip.open(File, 'r') as f:
            inputdata = np.loadtxt(f, delimiter=',',
                                          dtype=np.float)
    elif ext == '.pkl' or ext == '.pickle':
        with open(File) as f:
            inputdata = np.array(pickle.load(f),
                                        dtype=np.float)
              # TBD: Move this logic into the DistanceMatrix or
              # PointCloud classes.
              #
              # TBD: Update the Script_Input function to conform
              # with the below logic
        try:
              # We check to see if the .pkl file has the
              # optional labels
              # and dists_info objects. These are seq and dict
              # objects resp.
              next_data = pickle.load(f)
              if isinstance(next_data,
                            collections.MutableMapping):
                  print "Found data information dictionary. Not using it."
                  #self.Data_info = next_data
              else:
                  print "Found data labels.  Not using them."
                  #self.PointLabels = np.array(next_data)
                  print "Found data information dictionary. Not using it."
                  #self.Data_info = pickle.load(f)
        except EOFError:
            print( "error reading pickle file")
    elif ext == '.mat':
        from scipy.io import loadmat
        X = loadmat(File, squeeze_me=True)
        del X['__globals__']
        del X['__header__']
        del X['__version__']
        assert len(X) == 1
        inputdata = X.values()[0]
    else:
        inputdata = np.loadtxt(File, dtype=np.float)
    return inputdata
```
It can be called with 
```python
inputdata = retrieveData(filename)
```
The numpy.loadtxt method has optional parameters that may be of interest.  For example, if you wanted to only load certain dimensions of the PCD, the usecols parameter works fairly nicely.  The following code will load the 1<sup>st</sup>, 2<sup>nd</sup>, and 4<sup>th</sup> columns of a data set that has a header row.
```python
inputdata = np.loadtxt(str(filename), delimiter = ',', dtype=np.float, usecols =[0,1,3], skiprows =1)
```
More information can be found on the [numpy documentation](http://docs.scipy.org/doc/numpy/reference/generated/numpy.loadtxt.html).

After loading the PCD into python, we are ready to do parts that are mapper specific.  Mapper uses the pairwise distance algorithm implemented in scipy.spatial.distance.pdist , which takes the a metric as a parameter.  We create a dictionary which specifies the metric argument as such: 
```python
metricpar = {'metric': 'euclidean'}
```
The different distance measuring methods are ellaborated [here](http://docs.scipy.org/doc/scipy-0.15.1/reference/generated/scipy.spatial.distance.pdist.html).

This gives us enough parameters for the [eccentricity function](http://danifold.net/mapper/filters.html#filter-functions-in-python-mapper)

```python
f = mapper.filters.eccentricity(inputdata,
	metricpar=metricpar,
		exponent=np.inf)
```

The [covering](http://danifold.net/mapper/cover.html) of the data can be loaded in via 

```python
cover = mapper.cover.cube_cover_primitive(intervals = 15, overlap = 50.0)
```
The clustering algoritm can be loaded in.  We use single linkage here.

```python
cluster = mapper.single_linkage()
```
Finally, the mapper algorithm is called, since the parameters are ready. 
```python
output = mapper_output( mapper.mapper(inputdata, f, 
	cover     = cover,
	cluster   = cluster,
	cutoff    = None,
	metricpar = metricpar ) 
```
We now have the mapper data structure.  In order to use some of the cooler features, we need to feed it a cutoff function for the partial clustering tree.

```python
cutoff = mapper.cutoff.first_gap(gap=0.1)
output.cutoff(cutoff,f,cover=cover)
```
[Click here](https://github.com/timothy-mcroy/mapper/wiki/Working-with-the-Mapper-Data-Structure) to see the usage of the mapper data structure.