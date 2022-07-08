 to the data-analyst-projectt wiki!

-- village percentage in j&k

select sum(VILLAGES)as india_village from Districtwise$;

select sum(VILLAGES)as jk_village from Districtwise$ where STATNAME = 'JAMMU & KASHMIR';

select sum(VILLAGES)*100/ (select sum(VILLAGES) from Districtwise$) as percentage_of_village from Districtwise$ where STATNAME = 'JAMMU & KASHMIR';

-- every state growthrate in india' select * from Districtwise$;

select statname, avg( growthrate)as avg_growth_rate from Districtwise$ group by STATNAME ;


