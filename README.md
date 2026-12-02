WITH classified_pages AS (
    SELECT
        user_id,
        session_id,
        event_timestamp,
        page_url,
        CASE
            WHEN page_url = '/products' THEN 'Parent'
            WHEN page_url LIKE '/products/%' THEN 'Child'
            ELSE 'Other'
        END AS page_type
    FROM page_views
),

sequenced_pages AS (
    SELECT *,
        LAG(page_type) OVER (
            PARTITION BY user_id, session_id
            ORDER BY event_timestamp
        ) AS previous_page_type,

        LEAD(page_type) OVER (
            PARTITION BY user_id, session_id
            ORDER BY event_timestamp
        ) AS next_page_type

    FROM classified_pages
)

SELECT
    user_id,
    session_id,
    COUNT(*) AS repeat_count,
    COUNT(DISTINCT page_url) AS unique_child_pages
FROM sequenced_pages
WHERE page_type = 'Child'
    AND previous_page_type = 'Parent'
    AND next_page_type = 'Parent'
GROUP BY user_id, session_id
HAVING COUNT(*) >= 2
ORDER BY repeat_count DESC;
