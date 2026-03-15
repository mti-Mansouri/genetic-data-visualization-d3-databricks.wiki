# 📂 Project Structure

This project follows a clean, decoupled architecture. The Frontend handles visualization and user state, while the Backend handles security and data orchestration.

## ⚛️ Frontend (React + Vite)
Located in the root or `/frontend` directory.
- `src/app/`: Redux store configuration.
- `src/features/`: Slice logic (Genomics, Auth).
- `src/components/`: UI components (D3 Canvas, Sidebar, AI Panel).
- `src/lib/`: Supabase client and external service configs.
- `src/types/`: TypeScript interfaces for Variants, Phenotypes, and Cases.

## 🐍 Backend (FastAPI)
Located in the `/backend` directory.
- `app/api/v1/`: Versioned API routes (Cases, Analysis).
- `app/core/`: Global config and JWT Security middleware.
- `app/models/`: Pydantic schemas for data validation.
- `app/services/`: Business logic for **Supabase** and **Databricks** integrations.
- `app/main.py`: Application entry point and CORS setup.