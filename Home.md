from (SELECT *,
        ROW_NUMBER() OVER (PARTITION BY ev_vin
                           order by service_start_time asc)  As  asc_step_num    
        FROM    power_data_prod. oss_device_power_swap_service_info_wide_table)a
       
WHERE asc_step_num =1