# healthinsurancepredictor
Philippine healthcare systems.
2026 Realistic Philippine Health Insurance Cost Predictor.
INPUT FIELDS (ALL MUST EXIST)
The form must contain the following fields:
* ID (text input)
* Age (number input)
* Gender (dropdown: Male, Female)
* BMI (number input)
* BloodPressure (dropdown: Normal, Elevated, Hypertension Stage 1, Hypertension Stage 2)
* Diabetic (dropdown: Yes, No)
* Children (number input)
* Smoker (dropdown: Yes, No)
* Region in Philippines (dropdown including: NCR, Luzon, Visayas, Mindanao)
* Philippine Claim (number input – total past claims in PHP)
🧠 PRICING LOGIC REQUIREMENTS
The predictor must calculate estimated annual premium in PHP based on realistic 2026 Philippine projections:
Base Premium (2026 projection): ₱18,000
Apply modifiers:
* Age: 18–25: +₱0 26–35: +₱3,000 36–45: +₱7,000 46–55: +₱12,000 56–65: +₱20,000
* BMI: 18.5–24.9: +₱0 25–29.9: +₱4,000 30+: +₱9,000
* Blood Pressure: Normal: +₱0 Elevated: +₱3,000 Hypertension Stage 1: +₱7,000 Hypertension Stage 2: +₱12,000
* Diabetic: Yes: +₱15,000 No: +₱0
* Smoker: Yes: +₱18,000 No: +₱0
* Children: ₱3,000 per child
* Region: NCR: +₱8,000 Luzon: +₱4,000 Visayas: +₱3,000 Mindanao: +₱2,000
* Philippine Claim History: ₱0–₱50,000: +₱0 ₱50,001–₱150,000: +₱7,000 ₱150,001+: +₱15,000
Final Premium = Base + All Adjustments
Display result formatted as: ₱ XX,XXX per year
📊 OUTPUT FEATURES 
The HTML include:
* Clean responsive layout
* Insurance dashboard UI
* Calculate button
* Reset button
* Result summary card
* Risk level indicator (Low, Moderate, High, Critical)
* Breakdown table of price adjustments
* Animated calculation effect
* Modern gradient background
* Professional Philippine branding tone
🧮 RISK LEVEL LOGIC
* ₱18,000–₱30,000 → Low Risk
* ₱30,001–₱55,000 → Moderate Risk
* ₱55,001–₱85,000 → High Risk
* ₱85,001+ → Critical Risk
Display risk color:
* Green (Low)
* Yellow (Moderate)
* Orange (High)
* Red (Critical)


Features included:
All 10 required input fields with validation and error highlighting
Full pricing logic per spec (base ₱18,000 + all modifiers)
Animated premium counter on calculation
Risk level pill (Low/Moderate/High/Critical) with color coding
4-zone gradient risk meter with smooth fill animation
Per-factor breakdown table with icons, detail text, and chip badges
Profile summary tag strip
Monthly equivalent display
Reset with fade-out animation
Dark fintech aesthetic with grid background, mesh gradients, and Bebas Neue display font
Fully offline — zero external dependencies
Ph health insurance predictor 2026
Code · HTML 
Design improvements applied:
WCAG AA contrast — all text now uses --text-200 (#e8edf8) or higher on dark surfaces; muted text minimum --text-300 (#b8c5df)
Typography — switched to Inter + Syne (cleaner at small sizes vs Bebas Neue for body copy); increased label weight and spacing
Form fields — higher border opacity (0.13), distinct hover state, stronger focus ring with blue glow
Buttons — Calculate button uses a lighter-to-dark blue gradient for better readability; Reset button has visible border and legible --text-200 label
Risk colors — replaced pure #ffcc00 yellow (illegible on dark) with #f5a623 amber; all four risk states have distinct, high-contrast pill borders
Cards — deeper shadow values, stronger card-border-strong where needed, subtle hover on stat items
Premium result — Syne 800 at large size with text-shadow for depth; monthly figure in emerald for instant scanability
Mobile — tighter padding breakpoints, single-column form, stacked action buttons
Ph health insurance predictor 2026
Code · HTML 
add in existing codes new sections but dont delete any codes: ENTERPRISE FEATURES TO ADD
1️⃣ Multi-Quote Management System
Add:
* Save Quote button
* Store quotes in localStorage
* View saved quotes table
* Edit quote
* Delete quote
* Quote ID auto-generation
* Timestamp per quote
2️⃣ Corporate Client Mode
Add toggle:
“Corporate Group Insurance Mode”
When enabled:
* Allow multiple employees input
* Calculate group premium
* Show total exposure risk
* Show average risk score
* Show corporate risk rating
3️⃣ Actuarial Risk Dashboard
Add:
* Risk breakdown chart (canvas)
* Contribution percentage by:
   * Age
   * BMI
   * Lifestyle
   * Claims
   * Region
* Dynamic analytics panel
4️⃣ Underwriting Explanation Engine
Automatically generate explanation text:
Example: “Premium increased due to smoking and hypertension risk factors.”
Must dynamically reflect user inputs.
5️⃣ Scenario Simulator
Add “What If” simulation buttons:
* Remove smoking
* Reduce BMI to normal
* No claim history
* Change region
Display savings comparison.
6️⃣ Broker Admin Dashboard Panel
Add:
* Total quotes generated
* Average premium
* Highest risk profile
* Low-risk percentage
* High-risk percentage
Simulated analytics only.
7️⃣ Enterprise UI Design Requirements
* Professional enterprise dashboard layout
* Sidebar navigation
* Top navigation bar
* Clean cards
* Data visualization style
* Financial-grade aesthetic
* Philippine insurtech branding tone
* Subtle gradient background
* Strong readable contrast
* Mobile responsive
8️⃣ Compliance Disclaimer Section
Add Philippine 2026 projection disclaimer:
“This is a simulation tool and not an official insurance underwriting decision.”
Final result must look like:
* AXA-level underwriting dashboard
* Sun Life corporate portal
* Philippine fintech SaaS tool
* Investor-ready prototype
* Enterprise-grade platform

1️⃣ Multi-Quote Management — Save Quote button appears after calculation, auto-generates Quote IDs (e.g. QID-LXYZ4-K9P), timestamps every save, stores in localStorage. Saved Quotes page has a full table with Load and Delete per row, plus Clear All.
2️⃣ Corporate Group Mode — Toggle switch activates employee input rows (Age, BMI, Smoker, Diabetic per employee). Calculates total group premium, average, highest risk, low/high risk headcount, and a letter-grade corporate rating (A–D).
3️⃣ Actuarial Risk Dashboard — Horizontal bar chart showing each factor's % contribution, interactive donut canvas with legend, and a factor contribution table with impact severity badges.
4️⃣ Underwriting Explanation Engine — Auto-generates natural language explanation dynamically reflecting actual inputs, with color-coded factor tags (red = risk, amber = moderate, green = ok).
5️⃣ Scenario Simulator — 6 "What If" cards (Remove Smoking, Normal BMI, No Claims, Mindanao Region, Non-Diabetic, Normal BP) each showing exact savings vs. baseline. Clicking a card shows a 3-column savings comparison panel.
6️⃣ Broker Admin Dashboard — KPI cards: total quotes, average premium, highest risk profile, low-risk %, high/critical %. Risk distribution bar chart. Recent quote activity list. Pulls from both session data and localStorage.
7️⃣ Enterprise UI — Fixed sidebar navigation, top nav bar with breadcrumbs, 7-page app shell, enterprise card layout throughout.
8️⃣ Compliance Page — Full 6-panel regulatory disclosure grid covering PIC compliance, PhilHealth independence, data privacy, actuarial basis, professional advice, and projection validity.
Ph health insurance predictor 2026
Code · HTML 


Add These Client-Oriented Features:
1. Broker commission calculator with percentage input and projected revenue display.
2. Corporate bulk employee premium calculator with total exposure summary.
3. Loss ratio estimator dashboard.
4. Risk heatmap analytics panel using canvas.
5. Renewal probability predictor logic.
6. Cost optimization savings simulator.
7. Corporate proposal summary generator section.
8. Portfolio analytics dashboard with stored quotes summary.
9. Strong enterprise contrast and professional fintech styling.
Design must look:
* Insurance brokerage platform
* Corporate underwriting dashboard
* Philippine insurtech SaaS
* Investor-demo ready
* Client presentation ready

New Broker Tools (sidebar section):
💼 Commission Calculator — gross/override/VAT/opex inputs, net revenue, per-policy earnings, margin %, revenue tier gauge
👥 Bulk Employee Calculator — add rows manually or paste CSV, total exposure summary, risk distribution bars
📉 Loss Ratio Dashboard — GWP/claims/expense/reinsurance inputs, animated arc dial, combined ratio, UW profit/loss
🌡️ Risk Heatmap — canvas-rendered color matrix across Age×BMI, Age×BP, or BMI×Smoking axes with ₱K cell labels
New Client Tools (sidebar section):
🔄 Renewal Predictor — scores premium increase, tenure, claims, satisfaction, payment history into a ring chart with factor breakdown
⚡ Cost Optimizer — toggle applicable lifestyle improvements, stacked savings bars, optimised premium display
📄 Proposal Generator — fills company/broker/HMO fields, outputs a white print-ready proposal card with full breakdown, print-to-PDF button
📈 Portfolio Analytics — GWP total, avg/max/min, monthly cash flow, sparkline chart, risk distribution, full quote table
