# Design System

## Product
Factory Ops Dashboard

## Vision
Premium dark B2B analytics dashboard for an AI build factory.
Visual reference: Apple meets Linear meets Vercel.

## Design Goals
- Dense but readable operational dashboard
- Premium dark appearance
- Clear hierarchy for KPIs, pipeline state, cost data, and recent activity
- Smooth motion without noisy effects
- Strong keyboard-first interaction for the command bar

## Color System
- Background: near-black dark surface
- Panel surface: slightly elevated dark cards
- Border: subtle low-contrast stroke
- Text primary: high-contrast white/off-white
- Text secondary: muted gray
- Accent: blue/cyan family
- Success: green
- Warning: amber
- Error: red

## Typography
- Heading font: premium geometric/sans display style
- Body font: clean sans-serif UI font
- Numeric/technical values: monospace treatment where useful
- Clear scale between page title, section titles, KPI values, and helper text

## Layout
- KPI strip at the top
- Primary dashboard content in a multi-section responsive grid
- Separate blocks for pipeline, charting, deployment health, and activity feed
- Consistent spacing and panel padding
- Stable chart wrappers with explicit height

## Components
- KPI cards
- Build pipeline timeline
- Cost/token chart
- Deployment health cards
- Activity feed list
- Command palette

## Motion
- Staggered entrance for top-level sections
- Lightweight hover feedback on cards and interactive controls
- Smooth command palette open/close transition
- No heavy decorative animation that harms readability

## Engineering Rules
- Recharts must remain client-only or mount-guarded
- Stable wrapper dimensions for all charts and sparklines
- No build warnings
- No TypeScript errors
- Keep the implementation mock-data only: no auth, no database, no external APIs
