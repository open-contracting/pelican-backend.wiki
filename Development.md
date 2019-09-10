**Start workers**
```
python -m core.finisher [environment]
python -m checker.time_variance_checker [environment]
python -m checker.dataset [environment]
python -m checker.contracting_process [environment]
python -m extractor.ocds_kingfisher [environment]
python -m core.starter [environment] [name_in_database] [kingfisher_collection_id] [num_of_items_to_download:optional]
```

**Clear tables**
```
delete from data_item;
delete from dataset;
delete from dataset_level_check;
delete from field_level_check;
delete from progress_monitor_dataset;
delete from progress_monitor_item;
delete from resource_level_check;
delete from report;
```

**Resend**

message:
```
{"resend", "dataset_id": [dataset.id_in_postgres]}
```
*  when published in *dqt_development_ocds_kingfisher_extractor_init* queue, dqt is resumed at checker.contracting_process
*  when published in *dqt_development_ocds_kingfisher_extractor* queue, dqt is resumed at checker.dataset


