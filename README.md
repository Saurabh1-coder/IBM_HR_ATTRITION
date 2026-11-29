# IBM_HR_ATTRITION
Project Report
To Check Department and Job Wise Attrition Rate and Risk.
Project 1 (
    SELECT "Department", "JobRole",
    COUNT(*) AS TOTAL_EMP,
    COUNT(CASE WHEN "Attrition" = 'Yes' THEN 1 END ) AS EMP_LEFT,
    COUNT(CASE WHEN "Attrition" = 'No' THEN 1 END ) AS EMP_STAY,
    (100*COUNT(CASE WHEN "Attrition" = 'Yes' THEN 1 END )/COUNT(*) ) AS ATTRITION_RATE,
    CASE WHEN (COUNT(CASE WHEN "Attrition" = 'Yes' THEN 1 END ) >=20.0) THEN 'High_Risk'
    WHEN (COUNT(CASE WHEN "Attrition" = 'Yes' THEN 1 END ) >=10.0) THEN 'Moderate_Risk'
    ELSE 'Low_Risk' END AS Risk_Type
    from "IBM HR Attrition"
    GROUP BY rollup("Department", "JobRole")
    ORDER BY GROUPING("Department") asc, "Department", grouping("JobRole") asc,"JobRole")
