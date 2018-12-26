# Experiment Parameters (Optional)

This save frame stores information about the details of an NMR experiment.

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Sf_category | ? | Required | NMR-STAR Save Frame Category |
| ID | integer | Required | unique integer identifier |
| Name | string | Required | arbitrary name |
| NMR_experiment_file | Loop | Required | file information |
| Schedule_table_data_org | Loop | Optional | Schedule information |
| Spectral_param | Loop | Optional | Spectral instance information |

## Experiment File (Optional)

This loop stores information about the digital files produced by a spectrometer.

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Name | string | Required | filename |
| Type | string | Required | filetype |
| Directory_path | string | Required | filepath |
| Byte_order | enum | Required | Little Endian, etc. |
| Bytes_per_data_point | integer | Required | number of bytes per data point |
| File_header_size | integer | Required | size of file header |
| Record_header_size | integer | Required | size of record header |
| Record_trailer_size | integer | Required | size of record trailer |
| Compression_algorithm | string | Required | Compression algorithm for file |
| Details | string | Required | Additional details |

## Schedule Table Data (Optional)

This loop stores information about order in which schedule parameters are present in the schedule file.

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Param_ordinal | positive integer | Required | Parameter Key |
| Param_tag | string | Required | Parameter Value |

## Spectral_param  (Optional)

This loop stores information about ...

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Dim | positive integer | Required | Dimension |
| Parameter | string | Required | Parameter Key |
| Value | string | Required | Parameter Value |
