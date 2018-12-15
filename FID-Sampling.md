# FID Sampling (Required)

This save frame stores information about ...

| Field | Schema | Necessity |
| ----- | ------ | --------- |
| Sf_category | FID_sampling | Required |
| ID | integer | Required |
| Software_ID | date | Optional |     Gryk notes.  Is ID optional?  
| Software_name | string | Optional |   Gryk notes.  Name is redundant to software save frame.
| Experiment_name | string | Optional |
| Dimension_count | positive integer | Required |
| Layout_hypercomplex_component_type | enum | Required |
| Layout_transient_type | enum | Required |
| Expt_quadrature_class | enum | Optional |
| Expt_redfield_trick | enum | Optional |
| FID_Sampling_base | Loop | Required |
| Schedule | Loop | Required |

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