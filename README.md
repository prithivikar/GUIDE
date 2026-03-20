AI-Powered Parametric Insurance Platform for Gig Delivery Workers
Guidewire DEVTrails 2026

Team Name: D-CREW

1. Introduction

India’s gig economy, especially delivery workers from platforms like Zomato, plays a crucial role in the digital ecosystem. However, their income is highly unstable and dependent on external conditions such as weather, pollution, and curfews.

As highlighted in the problem statement (page 1), workers lose 20–30% of their income due to disruptions, with no financial protection available.

This project aims to solve this problem through an AI-powered parametric insurance system.

2. Problem Definition

Delivery workers depend on daily earnings. External disruptions such as:

Heavy rain

Extreme heat

Pollution

Curfews

reduce working hours and delivery demand, leading to income loss.

Currently:

No automatic compensation

No income protection system

Workers bear full financial risk

3. Objective

To build an AI-enabled parametric insurance platform that:

Protects gig workers from income loss

Uses real-time disruption data

Automatically triggers claims

Provides instant payouts

Operates on a weekly premium model

4. Persona Definition

Persona: Zomato Delivery Partner
Location: Urban Areas (Chennai)

Characteristics

Works 6–10 hours/day

Earns ₹700–₹900/day

Spends ~₹200/day on fuel

Paid per delivery

Income depends on demand + environment

5. User Research Insights

From interviews with delivery partners:

Rain reduces working hours and efficiency

Order frequency drops during bad weather

Workers continue working despite risks

No compensation during disruptions

Income instability is a major issue

6. Core Disruptions Identified

Based on page 2 of the document, disruptions are categorized as:

Environmental

Heavy rain

Extreme heat

Pollution
➡ Impact: Cannot work / fewer deliveries

Social

Curfews

Zone closures
➡ Impact: Restricted movement

7. Proposed Solution

We propose a zero-touch AI-powered parametric insurance system.

This system follows a parametric insurance model, where payouts are triggered automatically based on real-time data instead of manual claim verification.

Key Features

Weekly premium subscription

Real-time disruption monitoring

Automatic claim triggering

Instant payout without manual claims

Zero-touch claim process

8. System Workflow

Worker registers on the platform

Selects working location and hours

AI calculates weekly premium

System continuously monitors:

Weather APIs

Pollution levels

Local disruptions

If trigger condition is met:

Claim auto-initiated

Instant payout processed

9. Scenario Example

Worker: Ravi (Chennai)
Daily Earnings: ₹800

Event: Heavy rainfall (>50mm)

Working hours reduce from 8 → 5

Income loss ≈ ₹300

System Action:

Detects rainfall via API

Trigger condition satisfied

Claim automatically generated

₹300 credited instantly

10. Weekly Premium Model

As required (page 1 & 5: Weekly pricing mandatory)

Risk Level	Weekly Premium
Low Risk	₹30
Medium Risk	₹40
High Risk	₹60
Justification

Matches gig workers’ weekly income cycle

Affordable and flexible

Encourages adoption

11. Coverage Scope

✔ Covers income loss only
❌ Excludes:

Health insurance

Accidents

Vehicle repair

(Strictly follows constraints in the problem statement)

12. Parametric Triggers

System uses predefined triggers:

Rainfall > 50 mm

AQI > 350

Curfew announcement

Delivery zone closure

These triggers directly represent income disruption events.

13. AI / ML Integration

As required in Technical Requirements (page 3)

1. Risk Assessment

Location-based risk prediction

Historical data analysis

2. Dynamic Premium Calculation

Adjusts premium based on risk

3. Fraud Detection

GPS spoofing detection

Duplicate claims prevention

Anomaly detection

4. Predictive Analytics

Forecast disruptions

Improve pricing accuracy

14. Fraud Prevention Mechanisms

GPS location verification

API-based cross-checking

Duplicate claim detection

Behavioral anomaly analysis

15. Tech Stack

Frontend: React.js
Backend: Node.js / Express
Database: MongoDB

APIs

OpenWeather API

Pollution API

Payments

Razorpay (Test Mode)

Machine Learning

Python (Scikit-learn)

16. Dashboard Features
Worker Dashboard

Active coverage

Earnings protection

Claim history

Real-time alerts

Admin Dashboard

Premium collection

Payout tracking

Risk analytics

Disruption trends

17. Business Impact

Improves financial stability for gig workers

Increases worker retention

Scalable across platforms (Swiggy, Amazon, Zepto)

Creates new InsurTech opportunities

18. Innovation

Fully automated zero-touch insurance system

AI-driven dynamic premium calculation

Hyper-local risk prediction model

Real-time parametric trigger-based payouts

Instant compensation without claim delays

19. Deliverables Alignment

As per page 4 requirements

✔ Optimized onboarding
✔ AI-based risk profiling
✔ Weekly premium policy
✔ Automatic claim triggering
✔ Instant payout system
✔ Analytics dashboard

20. Future Enhancements

Integration with real delivery platform APIs

Multi-city expansion

Advanced AI/ML models

Real-time predictive analytics dashboard

21. Team Members

Prithivika R – AI & Research

Enitha P S – Frontend

Netra M – Backend

Kaviya K-UI/UX Design & Documentation

Manisha P - Testing & Data Analysis

22. Conclusion

This solution provides a scalable, AI-driven parametric insurance model that ensures financial protection for gig workers. By eliminating manual claims and leveraging real-time data, the system creates a reliable safety net aligned with real-world working conditions.
