# Kingfisher metadata

Basic information about the dataset processing in Kingfisher

### Collection ID

We have it. It's information that we need to give to the worker that extracts data from Kingfisher

### Processing start, Processing end

Date when the processing of a given dataset started/ended in Kingfisher

[TODO James] 

### Compilation start, Compilation end

Date when the compilation of the original collection started/ended

[TODO James]

# Dataset metadata

Basic information about the dataset itself

### Publisher

Name of the publisher

[TODO James]

### URL

One or more URLs relevant to the dataset. Best is the URL where the data can be downloaded.

[TODO James]

### OCID prefix

Prefix or prefixes that a given publisher uses in its data

[TODO James]

### Data license

Name and URL to the description of a license which is used for data publishing

[TODO James]

### Extensions

List of extension used within a dataset and link to the documentation of each extension

[TODO James]

### Published from/to

Minimum `date` from all compiled releases of a given dataset
```
SELECT min(data->>'date') FROM schema.data_item where dataset_id = ?
```

Maximum `date` from all compiled releases of a given dataset
```
SELECT max(data->>'date') FROM schema.data_item where dataset_id = ?
```

# DQT metadata

Basic information about the dataset processing in DQT

### Processing start/end

[TODO Jakub]
