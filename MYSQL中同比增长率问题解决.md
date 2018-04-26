user_id  month amt
1  20170101 100
3  20170101 20
4  20170101 30
1  20170102 200
2  20170102 240
3  20170102 30
4  20170102 2
1  20170101 180
2  20170101 250
3  20170101 30
4  20170101 260
[SQL]统计amt连续3个月，环比增长>50%的user

思路：只需要将同一个用户的不同月份的汇总AMT和并到一条数据中就可以了，用 left jion
关键词：DATE_FORMAT DATE_ADD left JOIN

  select  
    t1.* , ifnull(t2.last_amt,0) as last_v , ifnull(t3.pre_amt,0) as pre_amt
  from 
    ( SELECT id, DATE_FORMAT(`month`,'%Y-%m-%d') as this_day , sum(amt) as s from t_u_m GROUP BY id,`month` ) t1
  LEFT JOIN
    ( SELECT id,DATE_ADD( DATE_FORMAT(`month`,'%Y-%m-%d') , INTERVAL 1 DAY) as last_day,sum(amt) as last_amt from t_u_m GROUP BY id,`month`	) t2
    on  t1.id = t2.id  and t1.this_day = t2.last_day
  left JOIN
   ( SELECT id,DATE_ADD( DATE_FORMAT(`month`,'%Y-%m-%d') , INTERVAL 2 DAY) as pre_day,sum(amt) as pre_amt from t_u_m GROUP BY id,`month`) t3
on   t1.id=t3.id and  t1.this_day = t3.pre_day



