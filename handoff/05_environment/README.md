# Environment notes from Halcyon IT
- Database: use compose.yaml (PostgreSQL 16 + pgvector). Port 5432 is open on developer machines only.
- No LLM key has been issued yet. Until the data-protection review finishes, run with LLM_PROVIDER=extractive.
- Identity: production will use our identity provider's signed tokens. For development use the dev login with the six sample employees.
