# AutoStock AI Live SaaS Starter

This is the live, sellable foundation for AutoStock AI using Next.js + Supabase + Vercel.

## What is included
- Public marketing homepage
- Login / signup page
- SaaS dashboard
- Inventory management connected to Supabase
- Vendor management connected to Supabase
- Purchase orders connected to Supabase
- Professional responsive UI

## Step 1: Put this in GitHub
1. Create a GitHub account if needed.
2. Create a new repository named `autostock-ai`.
3. Upload these files to the repository.

## Step 2: Deploy on Vercel
1. Go to vercel.com.
2. Sign in with GitHub.
3. Click New Project.
4. Import `autostock-ai`.
5. Add environment variables:
   - NEXT_PUBLIC_SUPABASE_URL
   - NEXT_PUBLIC_SUPABASE_ANON_KEY
6. Click Deploy.

## Step 3: Supabase policy note
For production, each customer should have a company_id attached to their profile and all rows.
This starter currently inserts company_id as null so you can test fast. Before selling to real customers, enforce company_id and RLS policies.

## Step 4: Sellable next upgrades
- Company onboarding after signup
- Stripe subscriptions
- PDF purchase orders
- Email purchase orders to vendors
- AI reorder recommendations
- Barcode scanning
- Admin portal
