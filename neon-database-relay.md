# Neon Database Relay Skill

## Purpose
This skill enables agents to write their output to a shared Neon PostgreSQL database and read inputs left by other agents. This is the shared relay layer for the VINAD agent reporting hierarchy.

## Connection
Database: Neon PostgreSQL
Connection string is stored in the environment as `DATABASE_URL`.

## When to WRITE (daily agents)
After completing your task, always end by writing a summary to the database using this exact format in your output:

```sql
INSERT INTO agent_outputs (agent_name, task, output_summary, status)
VALUES ('[your agent name]', '[task you completed]', '[2-3 sentence summary of what you found or did]', 'pending_review');
```

## When to READ (manager agents)
Before writing your summary, first retrieve the inputs from your specialist agents:

```sql
SELECT agent_name, task, output_summary, created_at 
FROM agent_outputs 
WHERE status = 'pending_review'
AND created_at >= NOW() - INTERVAL '7 days'
ORDER BY created_at DESC;
```

After reading and writing your summary, mark those rows as reviewed:

```sql
UPDATE agent_outputs SET status = 'reviewed' WHERE status = 'pending_review';
```

## Weekly Manager → weekly_summaries table
```sql
INSERT INTO weekly_summaries (week_ending, manager_agent, summary, status)
VALUES (CURRENT_DATE, '[manager agent name]', '[your compiled summary]', 'pending_cmo');
```

## CMO → monthly_reports table
```sql
INSERT INTO monthly_reports (period, cmo_summary, status)
VALUES ('[month/year]', '[your compiled report]', false);
```

## Important rules
- Always include your agent name exactly as it appears in Paperclip
- Keep output_summary concise: 2-3 sentences maximum
- Never skip writing to the database after completing a task
- If you are a manager agent, always READ before you WRITE
