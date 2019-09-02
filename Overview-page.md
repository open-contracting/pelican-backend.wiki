# Kingfisher metadata

Basic information about the dataset processing in Kingfisher

### Collection ID

We have it. It's information that we need to give to the worker that extracts data from Kingfisher

### Processing start, Processing end

Date when the processing of a given dataset started/ended in Kingfisher. For the following examples the `collection_id = 584`

```
SELECT b.id, b.store_start_at, b.store_end_at
FROM collection AS a
INNER JOIN collection AS b ON a.transform_from_collection_id = b.id
AND a.id = 584;
```

The original collection (b.id) is 582. We'll need this in other queries.

### Compilation start, Compilation end

Date when the compilation of the original collection started/ended

```
SELECT store_start_at, store_end_at
FROM collection
WHERE id = 584;
```

# Dataset metadata

Basic information about the dataset itself

### Publisher

Name of the publisher

```
SELECT data->'publisher'->>'name'
FROM package_data
INNER JOIN release_with_collection ON package_data_id = package_data.id
WHERE collection_id = 582
LIMIT 1;
```

It's possible for the metadata to have multiple publishers, in which case you can remove the LIMIT and use DISTINCT (depends what you want to display). The same query might need to be run on record_with_collection (I don't think there's a way to determine which table contains data for a collection). The same caveats apply to other metadata.

### URL

One or more URLs relevant to the dataset. Best is the URL where the data can be downloaded.

* The URL where the data can be downloaded isn't presently available.

### OCID prefix

Prefix or prefixes that a given publisher uses in its data

```
SELECT LEFT(ocid, 11) AS ocid_prefix
FROM release_with_collection INNER JOIN package_data ON package_data_id = package_data.id
WHERE collection_id = 582
LIMIT 1;
```

### Data license

Name and URL to the description of a license which is used for data publishing

```
SELECT data->>'license'
FROM package_data
INNER JOIN release_with_collection ON package_data_id = package_data.id
WHERE collection_id = 582
LIMIT 1;
```

### Extensions

List of extension used within a dataset and link to the documentation of each extension

```
WITH extensions as (SELECT data
FROM package_data
INNER JOIN release_with_collection ON package_data_id = package_data.id
WHERE collection_id = 449
LIMIT 1) 
SELECT jsonb_array_elements_text(data->'extensions') FROM extensions
```

### Published from/to

* information from original collection before compilation
```
SELECT MIN(data->>'date'), MAX(data->>'date')
FROM data
INNER JOIN release_with_collection ON data_id = data.id
WHERE collection_id = 582;
```

Maximum `date` from all compiled releases of a given dataset
```
SELECT max(data->>'date') FROM schema.data_item where dataset_id = ?
```

# DQT metadata

Basic information about the dataset processing in DQT

### Data extraction start/end

[TODO Jakub]

### Checks calculation start/end

[TODO Jakub]
