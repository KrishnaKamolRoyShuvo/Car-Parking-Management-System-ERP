# Car Parking Management System

Finding a parking spot in a busy city is a headache. This project fixes that.

Drivers pick an exact slot, pay upfront, and park without stress. Parking lot owners get a simple dashboard to manage slots, prices and earnings.

We are starting in Bangladesh's big cities, then the whole country, then the world.

> **Status:** Planning phase. No code yet. We are designing the system first.

---

## What it does

Think of it like booking a bus seat, but for a parking spot.

- Pick your exact slot from a live layout
- See prices, compare lots, find the best one
- Pay first, park later
- Prices change with demand, time and occupancy, but your price stays fixed once you see it

## Main features (Version 1: commercial lots)

- **Role-based login:** driver, lot operator, inspector, admin
- **Slot selection:** visual layout with real-time availability
- **2–3 minute hold:** your slot is saved while you pay. If you don't pay, it is released automatically
- **Prepayment:** you pay before you book
- **Overstay charges:** stay longer and the extra charge is added. Unpaid cases get a warning and an evidence report
- **Dynamic pricing:** based on demand, time, occupancy and area. One price for everyone at that moment
- **Search and filters:** by location or "near me". Sort by price, distance and more
- **Reviews and ratings:** each lot is one organization with its own rating
- **Dashboards:** payment history, earnings and spending, profile
- **Notifications:** booking updates and smart suggestions
- **Admin and operator panels:** manage lots, slots, users and reports

## Coming in Version 2 (private spaces)

- Anyone can rent out a garage or empty space
- Photo and details check to confirm a car really fits
- Interest list (max 3) before booking, with live interest counts
- Owner badges and ranks
- Reports, objections and inspector visits
- Real-time chat with the owner
- One-click re-listing for returning owners

## Stack (Proposed)

Designed for Android, iOS, and Web with strict slot-hold concurrency and real-time updates.

| Part | Choice | Why |
|---|---|---|
| Mobile app | Flutter (Android + iOS) | Single codebase for both platforms with native performance |
| Web (Driver + ERP) | Next.js (TypeScript) + Tailwind CSS | Fast web app for drivers plus rich dashboards for operators and admins |
| Backend API | NestJS (TypeScript) | Modular architecture, WebSockets for live slot updates, clean TypeScript sharing with web |
| Database | PostgreSQL + PostGIS | Row-level locking to prevent double-booking, plus geo-queries for "near me" search |
| Cache & Slot Holds | Redis | Fast TTL-based 2–3 minute slot holds, rate limiting, and pub/sub |
| Payments | SSLCommerz (bKash, Nagad, cards) | Covers major Bangladesh payment methods; Stripe can be added later for global launch |
| Maps & Location | Google Maps Platform | Accurate place search and routing in Bangladesh |
| Notifications | Firebase Cloud Messaging (FCM) + SMS | Push notifications for bookings and OTP/alerts via local SMS gateway |

## Plan

1. Plan the system: pages, roles, features, architecture
2. Build module by module
3. Launch in one city first
4. Add private spaces in Version 2

---

*Working name. We can change it later.*
