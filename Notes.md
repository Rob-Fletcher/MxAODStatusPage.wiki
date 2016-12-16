#Useful Notes:

##pyAMI:
The pyAMI client has python bindings. The documentation can be found [here](https://ami.in2p3.fr/pyAMI/pyAMI5_atlas_api.html).

The relevant thing for this seems to be pyAMI.atlas.api.get_dataset_prov(client, dataset).

This can be used by doing: 

    import pyAMI.client
    import pyAMI.atlas.api as AtlasAPI

    client = pyAMI.client.Client('atlas')

    AtlasAPI.init()
    #This should return a dictionary containing the provenance.
    AtlasAPI.get_dataset_prov(client, dataset)

Need to look at the output of this to make sure it contains what we need (number of events in the file).
