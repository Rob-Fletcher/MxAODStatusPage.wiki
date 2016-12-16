#Useful Notes:

##pyAMI:
The pyAMI client has python bindings. The documentation can be found [here](https://ami.in2p3.fr/pyAMI/pyAMI5_atlas_api.html).

The relevant thing for this seems to be pyAMI.atlas.api.get_dataset_prov(client, dataset).

This can be used by doing: 
```python
import pyAMI.client
import pyAMI.atlas.api as AtlasAPI

client = pyAMI.client.Client('atlas')

AtlasAPI.init()
#This should return a dictionary containing the provenance.
prov = AtlasAPI.get_dataset_prov(client, dataset)
```
You can then use the prov dictionary to get the dataType and the number of events like so:

```python
for k,v in prov['node][0].items():
   print k, v
```
This returns:

    logicalDatasetName mc15_13TeV.303751.Sherpa_CT10_2DP20_myy_100_160_3jets.merge.DAOD_HIGG1D1.e4331_s2608_s2183_r7725_r7676_p2666
    dataType DAOD_HIGG1D1
    distance 0
    events 3780095

Notice that this is just for the 0 entry. The `prov['node']` object is a list of all datasets. The one we want to look for is the one above. However, there can be several entries with DAOD_HIGG1D1 so I think what we want to look for is the distance == 0. Distance of negative numbers seems to be files that were used to produce this one, and positive numbers are files that are derived from this file.
