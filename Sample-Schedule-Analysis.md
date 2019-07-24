# Sample Schedule Analysis (Optional)

This save frame stores information about ...

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Sf_category | string | Required | NMR-STAR Save Frame Category |
| ID | integer | Required | unique identifier |
| FID_sampling_ID | integer | Required | Foreign Key to FID_sampling |
| Software_name | enum | Optional | name of analysis software |
| Software_ID | integer | Optional | foreign key to software |
| Schedule Analysis | Loop | Required | Spectral Analysis Results |

## Schedule Analysis (Required) 

This loop stores information about properties of the sample schedule.

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Property | string | Required | Parameter Key |
| Value | float | Required | Parameter Value |

```
save_sample_schedule_analysis
	
    _Sample_schedule_analysis.Sf_category           sample_schedule_analysis     
    _Sample_schedule_analysis.ID                    1                                
    _Sample_schedule_analysis.FID_sampling_ID	    1
    _Sample_schedule_analysis.Software_name         ’NEX converter’
    _Sample_schedule_analysis.Software_ID           1
			
	loop_
		_Schedule_analysis.Property
		_Schedule_analysis.Value
	
		'FID_count'               20 
		'FID_coverage'            0.0617283950617 
		'Mean_evolution_time'     4.000000  
		'Max_increment'           9.000000  
		'PSR'                     na 
		'iSNR'                    na

       stop_                                                                                               

save_
```