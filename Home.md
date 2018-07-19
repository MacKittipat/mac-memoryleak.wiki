# Memory leak in Hibernate 

## Solution 
Add the following configuration

```
hibernate.query.plan_cache_max_strong_references
hibernate.query.plan_parameter_metadata_max_size
```

## Experiment 

* Have 1000 parameter in IN clause and don't set spring.jpa.properties.hibernate.query.plan_cache_max_size / hibernate.query.plan_parameter_metadata_max_size

![](https://github.com/MacKittipat/mac-memoryleak/blob/master/img/before/Screen%20Shot%202561-07-18%20at%2015.01.02.png)

![](https://github.com/MacKittipat/mac-memoryleak/blob/master/img/before/Screen%20Shot%202561-07-18%20at%2015.03.39.png)

![](https://github.com/MacKittipat/mac-memoryleak/blob/master/img/before/Screen%20Shot%202561-07-18%20at%2015.03.49.png)

* Have 1000 parameter in IN clause and set spring.jpa.properties.hibernate.query.plan_cache_max_size to 128 / hibernate.query.plan_parameter_metadata_max_size to 32 

![](https://github.com/MacKittipat/mac-memoryleak/blob/master/img/after/Screen%20Shot%202561-07-18%20at%2015.09.24.png)

![](https://github.com/MacKittipat/mac-memoryleak/blob/master/img/after/Screen%20Shot%202561-07-18%20at%2015.11.12.png)

![](https://github.com/MacKittipat/mac-memoryleak/blob/master/img/after/Screen%20Shot%202561-07-18%20at%2015.11.12.png)

## Reference 

* https://github.com/ow2-proactive/scheduling/issues/2870
* https://hibernate.atlassian.net/browse/HHH-10782
* https://stackoverflow.com/questions/31557076/spring-hibernate-query-plan-cache-memory-usage
* https://stackoverflow.com/questions/46496411/lots-of-hibernate-queries-in-heap-dump-how-can-i-limit
* https://stackoverflow.com/questions/24359088/high-memory-usage-when-using-hibernate
