# 📊 Data & Visualization Architecture

## Star Topology (D3.js)
The visualization uses a custom D3 force simulation to represent clinical data:
- **Center Node:** The Patient (Anchor).
- **Orbiting Nodes:** Identified Variants (Genes).
- **Satellite Nodes:** Associated Phenotypes linked to specific variants.

## Data Orchestration
1. **Supabase (PostgreSQL):** Stores patient IDs, case metadata, and clinical notes.
2. **Databricks (Spark):** Stores VCF files, population frequencies (gnomAD), and evidence databases (ClinVar).
3. **FastAPI:** Acts as the secure bridge. It verifies the user's Supabase JWT and queries Databricks for the "Heavy" data.