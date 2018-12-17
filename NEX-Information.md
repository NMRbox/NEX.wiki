# NEX Information (Required)

This save frame stores information about this version of the NEX standard, including NEX version and date of release.

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Sf_category | NEX_information | Required | NMR-STAR Save Frame Category |
| Format_version | float | Required | version number for this schema definition |
| Format_date | date | Required | date that this version was defined |

```
save_NEX_format_information

        _NEX.Sf_category                   NEX_information
        _NEX.Format_version                0.54
        _NEX.Format_date                   2017-02-21

save_
```