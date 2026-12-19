# The queries behind every number

All run against the hirist Techground MCP with `run_sql` (read-only MySQL 8), 19 December 2026.

## Ghost Index: per company outcomes (data/companies.json)
```sql
SELECT c.name AS company, COUNT(*) n,
       SUM(a.status='Viewed') vw, SUM(a.status='Shortlisted') sl,
       SUM(a.status='Rejected') rj,
       SUM(a.status NOT IN ('Applied','Viewed','Shortlisted','Rejected')) ot
FROM applications a
JOIN jobs j ON j.id=a.job_id
JOIN companies c ON c.id=j.company_id
GROUP BY c.id, c.name
HAVING COUNT(*)>=50
ORDER BY n DESC, c.id
LIMIT 500 OFFSET {0,500,...,5000}
```
5,472 rows.

## Ghost Index: totals (data/meta.json)
```sql
SELECT COUNT(*) companies_with_any, SUM(sl>0) ever_shortlisted, SUM(sl=0) never_shortlisted,
       SUM(sl/n<0.01) under_one_pct, SUM(n) applications, SUM(sl) shortlists
FROM (SELECT c.id, COUNT(*) n, SUM(a.status='Shortlisted') sl
      FROM applications a JOIN jobs j ON j.id=a.job_id JOIN companies c ON c.id=j.company_id
      GROUP BY c.id) t;
-- 9939 / 2120 / 7819 / 8487 / 1413004 / 22144

SELECT status, COUNT(*) n FROM applications GROUP BY status ORDER BY n DESC;
SELECT * FROM dataset_info;
```

## Skill ROI (data/skillroi.json)
Profile skills are matched on exact `job_skills.skill` strings: python, sql, aws, microservices architecture, restful api, backend architecture, llm, cloud, rest api, postgresql, mysql, generative ai, kubernetes, mongodb, nosql, ci/cd pipeline, linux, docker, fastapi, git, redis, websockets, celery.

Reachable today:
```sql
SELECT COUNT(*) FROM jobs j
WHERE j.status='active' AND j.min_experience_yrs<=3
  AND NOT EXISTS (SELECT 1 FROM job_skills k WHERE k.job_id=j.id AND k.is_mandatory=1
                  AND LOWER(k.skill) NOT IN ('python','sql','aws','microservices architecture','restful api','backend architecture','llm','cloud','rest api','postgresql','mysql','generative ai','kubernetes','mongodb','nosql','ci/cd pipeline','linux','docker','fastapi','git','redis','websockets','celery'));
```

Unlocked by one skill:
```sql
SELECT LOWER(s.skill) skill, COUNT(DISTINCT j.id) unlocked
FROM jobs j JOIN job_skills s ON s.job_id=j.id AND s.is_mandatory=1
WHERE j.status='active' AND j.min_experience_yrs<=3
  AND LOWER(s.skill) NOT IN ('python','sql','aws','microservices architecture','restful api','backend architecture','llm','cloud','rest api','postgresql','mysql','generative ai','kubernetes','mongodb','nosql','ci/cd pipeline','linux','docker','fastapi','git','redis','websockets','celery')
  AND NOT EXISTS (SELECT 1 FROM job_skills k WHERE k.job_id=j.id AND k.is_mandatory=1
                  AND LOWER(k.skill) NOT IN ('python','sql','aws','microservices architecture','restful api','backend architecture','llm','cloud','rest api','postgresql','mysql','generative ai','kubernetes','mongodb','nosql','ci/cd pipeline','linux','docker','fastapi','git','redis','websockets','celery') AND LOWER(k.skill)<>LOWER(s.skill))
GROUP BY 1 ORDER BY unlocked DESC LIMIT 10;
```

## Autopsy (data/autopsy.json)
```sql
SELECT a.id app_id, a.candidate_id, a.status, a.applied_on, j.id job_id, j.title, j.posted_at,
       j.applications_count, c.id company_id, c.name company, ca.total_experience_yrs,
       DATEDIFF(a.applied_on, j.posted_at) days_after
FROM applications a JOIN jobs j ON j.id=a.job_id JOIN companies c ON c.id=j.company_id
JOIN candidates ca ON ca.id=a.candidate_id
WHERE a.status='Rejected' AND j.posted_at IS NOT NULL AND j.applications_count>300
  AND ca.total_experience_yrs BETWEEN 2 AND 4 AND DATEDIFF(a.applied_on, j.posted_at)>=0
ORDER BY j.applications_count DESC LIMIT 4;
```
Then per case, the mandatory skills missing from the candidate, and the company's record:
```sql
SELECT LOWER(skill) FROM job_skills WHERE job_id=? AND is_mandatory=1
  AND LOWER(skill) NOT IN (SELECT LOWER(skill) FROM candidate_skills WHERE candidate_id=?);
SELECT COUNT(*) n, SUM(a2.status='Shortlisted') sl FROM applications a2
  JOIN jobs j2 ON j2.id=a2.job_id WHERE j2.company_id=?;
```
