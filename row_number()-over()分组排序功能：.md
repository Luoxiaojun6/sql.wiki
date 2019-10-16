 row_number() over()分组排序功能：

SELECT *from (
SELECT *,
ROW_NUMBER() OVER (PARTITION BY ev_vin
                           order by service_start_time asc)  As  asc_step_num    
        FROM    power_data_prod. oss_device_power_swap_service_info_wide_table
)a
       
WHERE asc_step_num =1
     在使用 row_number() over()函数时候，over()里头的分组以及排序的执行晚于 where group by  order by 的执行。
partition by 用于给结果集分组，如果没有指定那么它把整个结果集作为一个分组，它和聚合函数不同的地方在于它能够返回一个分组中的多条记录，而聚合函数一般只有一个反映统计值的记录