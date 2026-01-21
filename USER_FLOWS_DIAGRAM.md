# NEXA+ User Flow Diagrams

## Visual User Journey Maps

---

## Flow 1: First-Time User Journey

```
┌─────────────────────────────────────────────────────────────────────┐
│                          FIRST-TIME USER                            │
└─────────────────────────────────────────────────────────────────────┘

                              ▼
                    ┌─────────────────┐
                    │  Opens App for  │
                    │   First Time    │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Welcome Screen  │
                    │                 │
                    │ • Brand Image   │
                    │ • Value Props   │
                    │ • HIPAA Badge   │
                    │ [Get Started]   │
                    └────────┬────────┘
                             │
                             ▼
            ╔════════════════════════════════╗
            ║  ONBOARDING (6 STEPS)         ║
            ╚════════════════════════════════╝
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
   ┌─────────┐         ┌─────────┐         ┌─────────┐
   │ Step 1  │         │ Step 2  │         │ Step 3  │
   │ Basic   │────────▶│Surgical │────────▶│Health   │
   │  Info   │         │History  │         │Cond.    │
   └─────────┘         └─────────┘         └─────────┘
        │                    
        │                    
        ▼                    
   ┌─────────┐         ┌─────────┐         ┌─────────┐
   │ Step 4  │         │ Step 5  │         │ Step 6  │
   │Lifestyle│────────▶│Restric- │────────▶│Privacy &│
   │ Factors │         │ tions   │         │Consent  │
   └─────────┘         └─────────┘         └────┬────┘
                                                 │
                                                 │
                             ┌───────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Profile Created │
                    │   AI Baseline   │
                    │   Established   │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   DASHBOARD     │
                    │   (Home View)   │
                    └─────────────────┘
```

---

## Flow 2: Daily Symptom Logging Journey

```
┌─────────────────────────────────────────────────────────────────────┐
│                      DAILY SYMPTOM LOGGING                          │
└─────────────────────────────────────────────────────────────────────┘

    User Opens App
           │
           ▼
    ┌─────────────┐        ┌──────────────────┐
    │ Dashboard   │◀───────│ Daily Reminder   │
    │             │        │ Push Notification│
    └──────┬──────┘        └──────────────────┘
           │
           │  User Decides to Log
           ▼
    ┌─────────────┐
    │ Tap "Log    │
    │ Symptoms"   │
    └──────┬──────┘
           │
           ▼
    ┌──────────────────────────────────┐
    │   SYMPTOM TRACKER SCREEN         │
    ├──────────────────────────────────┤
    │ 1. Pain Level (Slider 0-10)      │
    │    User sets: 6                  │
    │         │                        │
    │         ▼                        │
    │ 2. Fatigue Level (Slider 0-10)   │
    │    User sets: 7                  │
    │         │                        │
    │         ▼                        │
    │ 3. Energy Level (Slider 0-10)    │
    │    User sets: 4                  │
    │         │                        │
    │         ▼                        │
    │ 4. Mood (Slider 0-10)            │
    │    User sets: 6                  │
    │         │                        │
    │         ▼                        │
    │ 5. Sleep Quality (Slider 0-10)   │
    │    User sets: 5                  │
    │         │                        │
    │         ▼                        │
    │ 6. Specific Symptoms             │
    │    ☑ Joint pain                  │
    │    ☑ Headache                    │
    │    ☐ Brain fog                   │
    │         │                        │
    │         ▼                        │
    │ 7. Notes (Optional)              │
    │    "Pain worse after lunch..."   │
    └──────────┬───────────────────────┘
               │
               ▼
        ┌─────────────┐
        │  AI Checks  │────────┐
        │  Thresholds │        │
        └──────┬──────┘        │
               │               │
    ┌──────────┴──────────┐    │
    │                     │    │
    ▼                     ▼    │
┌────────┐          ┌─────────────┐
│ Normal │          │ HIGH ALERT! │◀┘
│ Range  │          │ Pain ≥ 8 or │
└───┬────┘          │ Fatigue ≥ 8 │
    │               └──────┬──────┘
    │                      │
    │                      ▼
    │               ┌─────────────┐
    │               │ Show Warning│
    │               │    Card     │
    │               │ "Consult    │
    │               │  Doctor"    │
    │               └──────┬──────┘
    │                      │
    └──────────┬───────────┘
               │
               ▼
        ┌─────────────┐
        │   [Save]    │
        │   Button    │
        └──────┬──────┘
               │
               ▼
        ╔══════════════════╗
        ║  AI ANALYSIS     ║
        ║  (Background)    ║
        ╚═══════┬══════════╝
                │
    ┌───────────┼───────────┐
    │           │           │
    ▼           ▼           ▼
┌─────────┐ ┌─────────┐ ┌─────────┐
│Update   │ │Generate │ │ Check   │
│Health   │ │Insights │ │Patterns │
│ Score   │ │         │ │         │
└────┬────┘ └────┬────┘ └────┬────┘
     │           │           │
     └───────────┼───────────┘
                 │
                 ▼
          ┌─────────────┐
          │   Success   │
          │   Toast     │
          │ "Symptoms   │
          │   Logged"   │
          └──────┬──────┘
                 │
                 ▼
          ┌─────────────┐
          │ Return to   │
          │  Dashboard  │
          │             │
          │ • Updated   │
          │   Score     │
          │ • New AI    │
          │   Insights  │
          └─────────────┘
```

---

## Flow 3: AI Alert & Warning Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                    AI ALERT & WARNING FLOW                          │
└─────────────────────────────────────────────────────────────────────┘

    AI Background Analysis Running
              │
              ▼
    ┌──────────────────┐
    │ Pattern Detected │
    │   or High Risk   │
    └────────┬─────────┘
             │
    ┌────────┴────────┐
    │                 │
    ▼                 ▼
┌────────────┐   ┌─────────────────┐
│ MODERATE   │   │   HIGH RISK     │
│  WARNING   │   │   CRITICAL      │
└─────┬──────┘   └────────┬────────┘
      │                   │
      │                   ▼
      │            ┌─────────────────┐
      │            │ Push Notification│
      │            │ "Health Alert"   │
      │            └────────┬─────────┘
      │                     │
      └──────────┬──────────┘
                 │
                 ▼
          ┌─────────────────────┐
          │  In-App Alert Card  │
          │  on Dashboard       │
          ├─────────────────────┤
          │ 🟡 Moderate or      │
          │ 🔴 High Risk        │
          │                     │
          │ Title: "Potential   │
          │  Flare-Up Pattern"  │
          │                     │
          │ Message: Details... │
          │                     │
          │ [View Details]      │
          └──────────┬──────────┘
                     │
        User Taps Alert
                     │
                     ▼
          ┌────────────────────┐
          │  Alert Detail View │
          ├────────────────────┤
          │ • Symptom Summary  │
          │ • AI Explanation   │
          │ • Trigger Info     │
          │ • Timeline         │
          │                    │
          │ ⚠️ RECOMMENDATIONS:│
          │                    │
          │ ✓ Rest & Monitor   │
          │ ✓ Consult Doctor   │
          │ ✓ Avoid Triggers   │
          │                    │
          │ ⚖️ Medical         │
          │   Disclaimer       │
          └─────────┬──────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
┌──────────────┐      ┌──────────────────┐
│ Acknowledge  │      │   Take Action    │
│    Alert     │      │                  │
└──────┬───────┘      ├──────────────────┤
       │              │ • Export Data    │
       │              │   for Doctor     │
       │              │                  │
       │              │ • Find Specialist│
       │              │   (Partner       │
       │              │    Directory)    │
       │              │                  │
       │              │ • Schedule       │
       │              │   Consultation   │
       │              │   (Premium)      │
       │              └────────┬─────────┘
       │                       │
       └───────────┬───────────┘
                   │
                   ▼
            ┌─────────────┐
            │ Alert Logged│
            │  in History │
            └──────┬──────┘
                   │
                   ▼
            ┌─────────────┐
            │ Return to   │
            │  Dashboard  │
            └─────────────┘
```

---

## Flow 4: Personalized Kit Subscription

```
┌─────────────────────────────────────────────────────────────────────┐
│              PERSONALIZED KIT SUBSCRIPTION FLOW                     │
└─────────────────────────────────────────────────────────────────────┘

    User Interested in Kits
              │
              ▼
    ┌──────────────────┐
    │ Tap "Kits" Tab   │
    │  in Bottom Nav   │
    └────────┬─────────┘
             │
             ▼
    ┌─────────────────────────┐
    │  Kits Landing Screen    │
    ├─────────────────────────┤
    │ Tab: [Current Kit]      │
    │ Tab: [Available Plans]◀─┐
    └──────────┬──────────────┘│
               │               │
               │ Select "Available Plans"
               ▼               │
    ┌─────────────────────────┐│
    │  3 Pricing Cards        ││
    ├─────────────────────────┤│
    │ ┌─────────────────────┐ ││
    │ │ Essential Kit       │ ││
    │ │ $49/month           │ ││
    │ │ • Meal plans        │ ││
    │ │ • Movement routine  │ ││
    │ │ [Subscribe]         │ ││
    │ └─────────────────────┘ ││
    │                         ││
    │ ┌─────────────────────┐ ││
    │ │ Complete Care ⭐    │ ││
    │ │ $89/month           │ ││
    │ │ • Everything above  │ ││
    │ │ • Consultations     │ ││
    │ │ • Advanced AI       │ ││
    │ │ [Subscribe]         │ ││
    │ └─────────────────────┘ ││
    │                         ││
    │ ┌─────────────────────┐ ││
    │ │ Premium Recovery    │ ││
    │ │ $159/month          │ ││
    │ │ • Everything above  │ ││
    │ │ • 24/7 Support      │ ││
    │ │ • Specialists       │ ││
    │ │ [Subscribe]         │ ││
    │ └─────────────────────┘ ││
    │                         ││
    │ Partner Benefits Info   ││
    └──────────┬──────────────┘│
               │               │
    User Selects Plan          │
               │               │
               ▼               │
    ┌─────────────────────┐   │
    │ Payment Checkout    │   │
    ├─────────────────────┤   │
    │ • Plan Summary      │   │
    │ • Price Breakdown   │   │
    │ • Payment Method    │   │
    │ • Billing Info      │   │
    │                     │   │
    │ [Confirm]           │   │
    └──────────┬──────────┘   │
               │               │
               ▼               │
    ╔══════════════════════╗  │
    ║   PAYMENT PROCESSED  ║  │
    ╚═══════════┬══════════╝  │
                │              │
                ▼              │
    ┌─────────────────────┐   │
    │ Success! ✓          │   │
    │ Subscription Active │   │
    └──────────┬──────────┘   │
               │               │
               ▼               │
    ╔══════════════════════╗  │
    ║  AI GENERATES FIRST  ║  │
    ║       KIT            ║  │
    ╚═══════════┬══════════╝  │
                │              │
    ┌───────────┼───────────┐ │
    │           │           │ │
    ▼           ▼           ▼ │
┌─────────┐ ┌─────────┐ ┌─────────┐
│Analyze  │ │Apply    │ │Generate │
│Health   │ │Dietary  │ │  Meal   │
│Profile  │ │Restrict.│ │  Plan   │
└────┬────┘ └────┬────┘ └────┬────┘
     │           │           │
     └───────────┼───────────┘
                 │
                 ▼
    ┌────────────────────────┐
    │ Generate Movement Plan │
    └────────┬───────────────┘
             │
             ▼
    ┌────────────────────┐
    │ Kit Ready! 📦      │
    │                    │
    │ • 7-day meal plan  │
    │ • Movement schedule│
    │ • Custom recipes   │
    └─────────┬──────────┘
              │
              ▼
    ┌────────────────────┐
    │  Push Notification │
    │ "Your personalized │
    │   kit is ready!"   │
    └─────────┬──────────┘
              │
              ▼
    ┌────────────────────┐────┐
    │ Navigate to        │    │
    │ "Current Kit" Tab  │────┘
    │                    │
    │ User can now:      │
    │ • View meal options│
    │ • See recipes      │
    │ • Track movement   │
    │ • Mark complete    │
    └────────────────────┘
```

---

## Flow 5: Health Trends Analysis

```
┌─────────────────────────────────────────────────────────────────────┐
│                    HEALTH TRENDS ANALYSIS FLOW                      │
└─────────────────────────────────────────────────────────────────────┘

    User Wants to See Progress
                │
                ▼
    ┌────────────────────┐
    │ Tap "Trends" Tab   │
    │   in Bottom Nav    │
    └─────────┬──────────┘
              │
              ▼
    ┌─────────────────────────────┐
    │   TRENDS SCREEN             │
    ├─────────────────────────────┤
    │                             │
    │ ┌───────────────────────┐   │
    │ │  Summary Cards (Top)  │   │
    │ ├───────────────────────┤   │
    │ │ Health Score: 72 ↑5%  │   │
    │ │ Pain Trend: ↓12%      │   │
    │ │ Sleep Quality: 7.2 ↑8%│   │
    │ └───────────────────────┘   │
    │                             │
    │ ┌───────────────────────┐   │
    │ │ Tabs:                 │   │
    │ │ [Weekly] [Monthly]    │   │
    │ │ [Symptoms]            │   │
    │ └───────┬───────────────┘   │
    │         │                   │
    └─────────┼───────────────────┘
              │
    ┌─────────┼─────────┐
    │         │         │
    ▼         ▼         ▼
┌─────────┐ ┌─────────┐ ┌─────────┐
│ WEEKLY  │ │ MONTHLY │ │SYMPTOMS │
│  VIEW   │ │  VIEW   │ │  VIEW   │
└────┬────┘ └────┬────┘ └────┬────┘
     │           │           │
     │           │           │
     ▼           │           │
┌──────────────┐ │           │
│ Line Charts  │ │           │
│ (7 days)     │ │           │
├──────────────┤ │           │
│ • Pain       │ │           │
│ • Fatigue    │ │           │
│ • Mood       │ │           │
│ • Energy     │ │           │
│              │ │           │
│ Area Chart   │ │           │
│ • Sleep      │ │           │
│   Quality    │ │           │
└──────┬───────┘ │           │
       │         │           │
       │         ▼           │
       │   ┌──────────────┐  │
       │   │ Bar Chart    │  │
       │   │ (4 weeks)    │  │
       │   ├──────────────┤  │
       │   │ Weekly avg   │  │
       │   │ health scores│  │
       │   │              │  │
       │   │ AI Monthly   │  │
       │   │ Insights:    │  │
       │   │ • 11% improve│  │
       │   │ • Week 2 dip │  │
       │   └──────┬───────┘  │
       │          │          │
       │          │          ▼
       │          │   ┌──────────────┐
       │          │   │ Symptom Freq │
       │          │   │ (30 days)    │
       │          │   ├──────────────┤
       │          │   │ Horizontal   │
       │          │   │ Bar Chart    │
       │          │   │              │
       │          │   │ • Fatigue:22 │
       │          │   │ • Joint:15   │
       │          │   │ • Brain:12   │
       │          │   │              │
       │          │   │ AI Pattern   │
       │          │   │ Cards:       │
       │          │   │ 🟡 Trigger   │
       │          │   │    Detected  │
       │          │   │ 🟢 Improvement│
       │          │   └──────┬───────┘
       │          │          │
       └──────────┴──────────┘
                  │
                  ▼
          ┌───────────────┐
          │ User Actions: │
          ├───────────────┤
          │ • Export Data │
          │ • View Details│
          │ • Adjust Kit  │
          └───────────────┘
```

---

## Flow 6: Settings & Profile Management

```
┌─────────────────────────────────────────────────────────────────────┐
│                  SETTINGS & PROFILE MANAGEMENT                      │
└─────────────────────────────────────────────────────────────────────┘

    User Wants to Manage Account
                │
                ▼
    ┌──────────────────────┐
    │ Tap "Settings" Tab   │
    │   or Profile Icon    │
    └───────────┬──────────┘
                │
                ▼
    ┌────────────────────────────┐
    │   SETTINGS SCREEN          │
    ├────────────────────────────┤
    │ Tabs:                      │
    │ [Profile] [Notifications]  │
    │ [Privacy] [Security]       │
    └─────────┬──────────────────┘
              │
    ┌─────────┼─────────┬─────────┐
    │         │         │         │
    ▼         ▼         ▼         ▼
┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
│PROFILE  │ │ NOTIF.  │ │PRIVACY  │ │SECURITY │
└────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘
     │           │           │           │
     ▼           │           │           │
┌──────────┐    │           │           │
│• Name    │    │           │           │
│• Email   │    │           │           │
│• Phone   │    │           │           │
│• DOB     │    │           │           │
│• Emergency│   │           │           │
│  Contact │    │           │           │
│          │    │           │           │
│[Update   │    │           │           │
│ Health   │    │           │           │
│ Survey]  │    │           │           │
│          │    │           │           │
│[Save]    │    │           │           │
└──────────┘    │           │           │
                │           │           │
                ▼           │           │
           ┌──────────┐     │           │
           │Toggles:  │     │           │
           │          │     │           │
           │☑ Symptom │     │           │
           │  Reminders│    │           │
           │          │     │           │
           │☑ AI      │     │           │
           │  Insights│     │           │
           │          │     │           │
           │☑ Kit     │     │           │
           │  Updates │     │           │
           │          │     │           │
           │☑ Appoint.│     │           │
           │  Reminders│    │           │
           │          │     │           │
           │☐ Marketing│    │           │
           └──────────┘     │           │
                            │           │
                            ▼           │
                    ┌──────────────┐    │
                    │ HIPAA Info   │    │
                    │ (Blue Box)   │    │
                    │              │    │
                    │ Toggles:     │    │
                    │              │    │
                    │☑ Anonymous   │    │
                    │  Data Share  │    │
                    │              │    │
                    │☑ Device Sync │    │
                    │              │    │
                    │☐ Third-Party │    │
                    │  Integration │    │
                    │              │    │
                    │[Export All   │    │
                    │  My Data]    │    │
                    └──────────────┘    │
                                        │
                                        ▼
                                  ┌──────────┐
                                  │• Change  │
                                  │  Password│
                                  │          │
                                  │• Enable  │
                                  │  2FA     │
                                  │          │
                                  │• Active  │
                                  │ Sessions │
                                  │          │
                                  │ ⚠️ Danger│
                                  │   Zone:  │
                                  │  [Delete │
                                  │  Account]│
                                  └──────────┘
```

---

## Decision Trees

### Symptom Alert Decision Tree

```
                    Symptom Data Logged
                            │
                            ▼
                    ┌───────────────┐
                    │  Calculate    │
                    │  Severity     │
                    └───────┬───────┘
                            │
            ┌───────────────┼───────────────┐
            │               │               │
            ▼               ▼               ▼
    ┌───────────┐   ┌───────────┐   ┌───────────┐
    │ Pain >= 8 │   │Fatigue>=8 │   │Multiple   │
    │    OR     │   │    OR     │   │Severe (≥7)│
    │           │   │           │   │           │
    └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
          │               │               │
          └───────┬───────┴───────┬───────┘
                  │               │
         YES ◀────┘               └────▶ NO
          │                              │
          ▼                              ▼
    ┌──────────────┐            ┌──────────────┐
    │ HIGH RISK    │            │ Check Trends │
    │ ALERT        │            └──────┬───────┘
    │              │                   │
    │ • Push Notif │          ┌────────┴────────┐
    │ • Red Card   │          │                 │
    │ • "Consult   │          ▼                 ▼
    │   Doctor"    │   ┌──────────┐      ┌──────────┐
    └──────────────┘   │Improving │      │Worsening │
                       │          │      │          │
                       │🟢 Positive│     │🟡 Warning│
                       │  Insight │      │  Insight │
                       └──────────┘      └──────────┘
```

---

## Navigation Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                     BOTTOM NAVIGATION BAR                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐               │
│  │ Home │  │Sympt.│  │Trends│  │ Kits │  │Sett. │               │
│  │  🏠  │  │  📊  │  │  📈  │  │  📦  │  │  ⚙️  │               │
│  └───┬──┘  └───┬──┘  └───┬──┘  └───┬──┘  └───┬──┘               │
│      │         │         │         │         │                   │
└──────┼─────────┼─────────┼─────────┼─────────┼───────────────────┘
       │         │         │         │         │
       ▼         ▼         ▼         ▼         ▼
   ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
   │DASHBOARD│SYMPTOM │ │TRENDS  │ │  KITS  │ │SETTINGS│
   │        │ │TRACKER │ │        │ │        │ │        │
   │• Health│ │• Pain  │ │• Weekly│ │•Current│ │•Profile│
   │  Score │ │• Fatigue│ │• Monthly│ │•Avail. │ │• Notif.│
   │• AI    │ │• Mood  │ │• Charts│ │  Plans │ │•Privacy│
   │  Insight│ │• Energy│ │• AI    │ │• Sub.  │ │•Security│
   │• Quick │ │• Sleep │ │  Pattern│ │  Mgmt. │ │        │
   │  Actions│ │• Notes │ │• Export│ │        │ │        │
   │        │ │        │ │        │ │        │ │        │
   │[Log    │ │[Save]  │ │        │ │[Subscribe]│[Update]│
   │Symptoms]│ │        │ │        │ │        │ │        │
   └────────┘ └────────┘ └────────┘ └────────┘ └────────┘
```

---

## Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        DATA FLOW ARCHITECTURE                       │
└─────────────────────────────────────────────────────────────────────┘

USER INPUT                     AI ENGINE                  OUTPUT
    │                              │                         │
    │                              │                         │
    ▼                              ▼                         ▼
┌──────────┐                ┌─────────────┐          ┌────────────┐
│ Symptom  │───────────────▶│  Collect &  │          │ Dashboard  │
│   Log    │                │  Normalize  │          │  Updates   │
└──────────┘                └──────┬──────┘          └────────────┘
                                   │                        ▲
┌──────────┐                       │                        │
│Onboarding│───────────────────────┤                        │
│   Data   │                       │                        │
└──────────┘                       ▼                        │
                            ┌─────────────┐                 │
┌──────────┐                │   Pattern   │                 │
│Activity  │───────────────▶│  Detection  │                 │
│   Data   │                │     ML      │                 │
└──────────┘                └──────┬──────┘                 │
                                   │                        │
                                   ▼                        │
                            ┌─────────────┐                 │
                            │   Risk      │                 │
                            │ Assessment  │                 │
                            └──────┬──────┘                 │
                                   │                        │
                                   ▼                        │
                            ┌─────────────┐                 │
                            │  Generate   │                 │
                            │  Insights   │─────────────────┤
                            └──────┬──────┘                 │
                                   │                        │
                                   ▼                        │
                            ┌─────────────┐                 │
                            │ Personalize │                 │
                            │    Kit      │─────────────────┤
                            └──────┬──────┘                 │
                                   │                        │
                                   ▼                        │
                            ┌─────────────┐                 │
                            │   Trigger   │                 │
                            │   Alerts    │─────────────────┘
                            └─────────────┘                  
                                   │
                                   ▼
                            ┌─────────────┐
                            │  Store in   │
                            │  Encrypted  │
                            │  Database   │
                            │  (HIPAA)    │
                            └─────────────┘
```

---

**End of User Flow Diagrams**

This document provides visual representations of all major user journeys through the NEXA+ application, from first-time onboarding through daily use, alerts, subscription management, and settings configuration.
