# FID Sampling (Required)

This save frame stores information about ...

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Sf_category | FID_sampling | Required | NMR-STAR Save Frame Category |
| ID | integer | Required | unique integer identifier |
| Software_ID | date | Optional | unique integer identifier <BR>    Gryk notes.  Is ID optional?  |
| Software_name | string | Optional | common name of software <BR>  Gryk notes.  Name appears redundant to software save frame. |
| Experiment_name | string | Optional | arbitrary name of experiment |
| Dimension_count | positive integer | Required | number of independent dimensions of incremented time delays |
| Layout_hypercomplex_component_type | enum | Required | full, partial ? |
| Layout_transient_type | enum | Required | uniform, non-uniform ? |
| Expt_quadrature_class | enum | Optional | ? |
| Expt_redfield_trick | enum | Optional | ? |
| FID_sampling_base | Loop | Required | table of key-value pairs for dimensions |
| Schedule | Loop | Required | table of fids in schedule |

## <A>Fid_sampling_base</A> Loop 

This save frame stores information about ...

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| Spectral_dim | ID | Required | ID for the spectral dimension |
| Parameter | enum | Required | One of the allowed parameters describing the spectral layout |
| Parameter_value | string | Required | value for the parameter |
| Param_tag | string | Required | arbitrary tag for the parameter |

## <A>Schedule</A> Loop

This save frame stores information about …

| Field | Schema | Necessity | Description |
| ----- | ------ | --------- | ----------- |
| FID_ID | positive integer | Required | Unique Integer ID for each FID |
| Time_index_dim2 | integer | Required | Time indel for dim 2. Multiply by FID_sampling_base->time_multiplier |
| Phase_index_dim2 | integer | Required | Phase indel for dim 2. Multiply by FID_sampling_base->phasee_multiplier |
| Transient_count | integer | Required | Number of repeated scans (transients) in this recorded FID |
| FID_weight | float | Required | Arbitrary weighting of FID |

```
save_FID_sampling

    _FID_sampling.Sf_category              FID_sampling                                    
    _FID_sampling.ID                       1     
    _FID_sampling.Software_ID		   2
    _FID_sampling.Software_name		'schedule generator'                          


    _FID_sampling.Experiment_name                          HN-HSQC
    _FID_sampling.Dimension_count                          2                                                
    _FID_sampling.Layout_hypercomplex_component_type       full                                            
    _FID_sampling.Layout_transient_type                    uniform                                         
    _FID_sampling.Expt_quadrature_class                    na                                              
    _FID_sampling.Expt_redfield_trick                      no                                             
 

    loop_            # Keep schedule base parameters and values in one loop.

        _FID_sampling_base.Spectral_dim       
        _FID_sampling_base.Parameter
        _FID_sampling_base.Parameter_value
        _FID_sampling_base.Param_tag

         2         time_series_type    linear          ‘_Schedule.Time_index_dim2’
         2         time_multiplier     0.000010         na 
         2         time_offset         0                na
         2         time_units          sec              na
         2         phase_series_type   linear          ‘_Schedule.Phase_index_dim2’
         2         phase_multiplier    90               na
         2         phase_offset        0                na
         2         phase_units         degree           na

    stop_

    loop_                                                                                               

        _Schedule.FID_ID                                                                                  
        _Schedule.Time_index_dim2
        _Schedule.Phase_index_dim2                                                                        
        _Schedule.Transient_count
        _Schedule.FID_weight

        1  0  0   16  1.0                                                                            
        2  0  1   16  1.0                                                       
                  
    stop_                                                                                               

save_
```