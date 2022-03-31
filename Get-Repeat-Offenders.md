```
SELECT ip , count(ip) as count 
FROM suspicious_requests 
GROUP BY ip
HAVING count > 1
ORDER BY count DESC;
```