/backend
├── app/
│   ├── api/
│   │   └── v1/
│   │       ├── endpoints/
│   │       │   ├── cases.py        # Fetches WES case variants
│   │       │   └── analysis.py     # Triggers AI synthesis
│   │       └── api.py              # Main router inclusion
│   ├── core/
│   │   ├── config.py               # Env var management
│   │   └── security.py             # Supabase JWT logic
│   ├── models/
│   │   └── schemas.py              # Pydantic models (Variant, Case)
│   ├── services/
│   │   ├── supabase_service.py     # Metadata DB logic
│   │   └── databricks_service.py   # Genomic data logic
│   └── main.py                     # Entry point (CORS, Middlewares)
├── Dockerfile                      # For Cloud Run deployment
└── requirements.txt