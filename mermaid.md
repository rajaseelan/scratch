```mermaid
---
config:
  theme: base
  gantt:
    barHeight: 30
    barGap: 6
    leftPadding: 170
  themeVariables:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: "13px"
    primaryColor: "#FFFFFF"
    primaryTextColor: "#0F172A"
    primaryBorderColor: "#CBD5E1"
    lineColor: "#94A3B8"
    
    %% Gantt Swimlane & Grid Styling
    gridColor: "#E2E8F0"
    todayLineColor: "#3B82F6"
    sectionBkgColor: "#F8FAFC"
    altSectionBkgColor: "#FFFFFF"
    sectionBkgColor2: "#F8FAFC"
    
    %% Default Task Bars (Used for the Full-Width Outcome Bar)
    taskBkgColor: "#EFF6FF"
    taskBorderColor: "#3B82F6"
    taskTextColor: "#1E3A8A"
    taskTextOutsideColor: "#334155"
    taskTextDarkColor: "#0F172A"
    
    %% Active / In-Progress Task Bars (Emerald Accent)
    activeTaskBkgColor: "#ECFDF5"
    activeTaskBorderColor: "#10B981"
    
    %% Completed Task Bars (Muted Neutral UI Card)
    doneTaskBkgColor: "#F1F5F9"
    doneTaskBorderColor: "#94A3B8"
    
    %% Critical Path / Blocker Bars (Crisp Rose Accent)
    critBkgColor: "#FEF2F2"
    critBorderColor: "#EF4444"
---
gantt
    title Instant Payouts Rollout · Engineering Swimlanes
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    tickInterval 1week

    section Platform & Infra
    Provision Vault VPC & Subnets       :done, infra1, 2026-01-05, 5d
    Configure Edge WAF & Routing        :done, infra2, after infra1, 4d
    Multi-AZ Database Failover Setup    :active, infra3, after infra2, 6d

    section Core Payments API
    Build Payouts API Endpoints         :done, api1, 2026-01-12, 7d
    Queue Load-Leveling Integration     :active, api2, after api1, 6d
    Idempotency & Retry Logic           :api3, after api2, 5d

    section Security & Compliance
    PCI Boundary Audit (SEC-007)        :crit, sec1, after infra2, 5d
    Automated Penetration Testing       :sec2, after api3, 4d
    Production Sign-Off                 :milestone, m1, after sec2, 0d

    section Frontend & Merchant UI
    Merchant Payout Dashboard           :ui1, 2026-01-19, 8d
    Real-Time Webhook Status UI         :ui2, after ui1, 5d

    section Outcome
    Infrastructure setup for formation-z square 2 is now ready :out1, 2026-01-05, 2026-01-30
```
