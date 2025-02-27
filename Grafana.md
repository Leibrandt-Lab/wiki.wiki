This is what we use to view influx data. It is possible to generate XY traces, histograms, and so on.

The SQL call for fetching data is:

```
SELECT
  "tcprobe1",
  "time"
FROM
  "PT104"
WHERE
  "time" >= $__timeFrom
  AND "time" <= $__timeTo
```

The web interface is reasonably good and can be used in stead.

![image](https://github.com/user-attachments/assets/f844e2c6-6246-449e-88a7-cff880279d76)
