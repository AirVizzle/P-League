# P League Riichi Mahjong Analytics Platform

An end-to-end data engineering and business intelligence platform built for **P League**—a competitive Riichi Mahjong league modeled on M-League rules. This repository combines automated replay telemetry parsing, relational PostgreSQL modeling, interactive Power BI reporting, and a multi-page Streamlit web application.

## Live Interactive Dashboards
- **Power BI Public Dashboard:** [Explore the Live 3-Page P League Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiNzhmNjgyOGQtNmEyZC00ZGQ4LWEzM2ItMTFhMjA0N2FmNzM1IiwidCI6IjdjNjZkMDU4LTZhODEtNDk3NS1hNjBiLWQ4NzFiZmY1MjhjMyJ9)

## End-to-End Architecture

1. **Replay Extraction & ETL (Python / Tampermonkey):** Captures Mahjong Soul match logs and parses hand-by-hand outcomes (Ron, Tsumo, Exhaustive Draw), Yaku combinations, Han/Fu values, dealer vs. non-dealer splits, and M-League style UMA modifiers (+50 / +10 / -10 / -30 with a 30,000 return baseline).
2. **Relational Warehouse & Analytical Views (PostgreSQL):** Stores normalized match, player, hand, tile, and Yaku tables (dim_players, fact_matches, fact_hands, fact_tile_events, fact_yaku_events) and pre-aggregated SQL views (vw_hand_tempo_breakdown, vw_match_uma_progression, vw_player_conversion_stats, vw_player_efficiency_matrix, vw_player_placement_breakdown).
3. **Executive Business Intelligence (Power BI):** Three-page interactive report covering Main Stats, Player Stats, and Match & Tempo Deep Dive.
4. **Web Application & League Hub (Streamlit / Google Sheets):** Multi-page Streamlit app (p-league-dashboard/app.py) featuring live Season 3 Elo standings, superlative tracking, an embedded interactive Power BI analytics page, all-time player profiles, full hand archives, and Season 1 & Season 2 records.

## Run Locally

1. pip install -r requirements.txt
2. streamlit run p-league-dashboard/app.py
