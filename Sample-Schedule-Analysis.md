# Sample Schedule Analysis (Optional)

This save frame stores information about ...

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Sf_category | ? | Required | NMR-STAR Save Frame Category |
| FID_sampling_ID | integer | Required | unique integer identifier |
| Software_name | string | Optional | name of analysis software |
| Software_ID | integer | Optional | unique integer identifier |
| Schedule Analysis | Loop | Required | Spectral Analysis Results |

## Schedule Analysis (Required) 

This loop stores information about properties of the sample schedule.

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Property | string | Required | Parameter Key |
| Value | float | Required | Parameter Value |