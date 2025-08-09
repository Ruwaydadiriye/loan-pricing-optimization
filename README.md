# Loan Pricing Optimization (Nomis / e-Car Case Study)

**Goal:** Use logistic regression to estimate loan acceptance probability as a function of **Rate**, **Amount**, and **FICO Tier**, then simulate expected profit to recommend **tier-based optimal rates** and quantify business impact.

**Tech Stack:** R, `glm` (binomial), `ModelMetrics`, `ggplot2`/`plotly`

---

## 📄 Project Files
- [Final HTML Report](./pricing.html) – Full case study with code, visuals, and results  
- [R Markdown Code](./pricing.rmd) – Code used to run the analysis  

---

## 📊 Business Context
Nomis founders received an auto-loan dataset from **e-Car** to highlight pricing inefficiencies and show potential value capture.  
After validating data quality, we modeled **acceptance probability** and simulated **expected profit** under alternative pricing schemes.

---

## 📂 Data
- **Dataset:** `NomisB_e-Car_Data_.xlsx`  
- Key fields: *Tier (FICO bin), FICO, Approve.Date, Term, Amount, Competition.Rate, Outcome (1=accepted, 0=lost), Rate, Cost.of.Funds, Partner.Bin*  
- Data quality check: No missing or miscoded values; balanced enough for classification (35.32% accepted loans)  
- **Note:** Dataset is not included in this repository for confidentiality

---

## 🔬 Methods
1. **Logistic Regression**
   - Start: `Outcome ~ Rate + Competition.Rate + log(Amount) + factor(Tier)`
   - Final: `Outcome ~ Rate + log(Amount) + factor(Tier)`  
     Dropped Competition Rate (low significance)
2. **Model Accuracy**
   - Confusion matrix at 0.5 threshold → **~80.0% accuracy**
3. **Optimal Pricing Simulation**
   - Reference amount = **$21,737**
   - Predicted acceptance for each FICO tier over a range of rates
   - Calculated profit per loan → selected rate that maximizes expected profit

---

## 💡 Key Findings
- **Optimal Rates by Tier:**
  - Tier 1 → **3.35%**
  - Tier 2 → **4.41%**
  - Tier 3 → **4.78%**
  - Tier 4 → **9.59%**
- **Expected Profit Increase:**  
  - Current pricing → **$492,239**  
  - Tiered pricing → **$888,162**  
  - **+80.4% improvement** (dataset scenario only)

---

## 🚀 How to Run
1. Clone or download the repository  
2. Place the dataset file `NomisB_e-Car_Data_.xlsx` into a `data/` folder in the repo  
3. Open `pricing.rmd` in RStudio  
4. Install required packages:  
```r
install.packages(c("openxlsx", "ModelMetrics", "ggplot2", "plotly"))
