# NEX Converter (Optional)

This save frame stores information about ...

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Sf_category | ? | Required | NMR-STAR Save Frame Category |
| Type | string | Required | description of software converter |
| ID | integer | Required | unique integer identifier |
| Name | string | Optional | name of software converter
| Version | float | Optional | version number of software converter |
| DOI | DOI | Optional | DOI for software converter |
| Details | string | Optional | Free flowing text description |
| Vendor | Loop | Optional | Vendor of software converter |
| Task | Loop | Optional | Task software was used for |

## Vendor (Optional) 

This loop stores information about ...

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Name | string | Required | Name of software vendor |
| Address | string | Required | Address of software vendor |
| Electronic_address | string | Required | email address |

## Task (Optional) 

This loop stores information about ...

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Task | string | Required | Description of the task which software accomplished |