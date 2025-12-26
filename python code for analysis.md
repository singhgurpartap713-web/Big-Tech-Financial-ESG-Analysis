```python
# Import necessary libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Set visualization style
sns.set_style("whitegrid")
plt.rcParams['figure.figsize'] = (12, 6)

print("Libraries imported successfully.")
```

    Libraries imported successfully.
    


```python
# --- YEARS: 2021, 2022, 2023, 2024 (Actual Data) ---
# --- YEARS: 2025, 2026 (Forecasted Data) ---

# Dictionary to hold the raw financial data for 4 companies over 4 years
# Use millions for consistency
raw_data = {
    'AMZN': {
        '2021': {'Revenue': 469822, 'COGS': 270747, 'NetIncome': 33364, 'TotalAssets': 420549, 'TotalLiabilities': 277903, 'CurrentAssets': 161834, 'CurrentLiabilities': 132402, 'ShareholdersEquity': 142646},
        '2022': {'Revenue': 513983, 'COGS': 296901, 'NetIncome': -2722, 'TotalAssets': 462719, 'TotalLiabilities': 301431, 'CurrentAssets': 136155, 'CurrentLiabilities': 145914, 'ShareholdersEquity': 161288},
        '2023': {'Revenue': 574785, 'COGS': 329068, 'NetIncome': 30425, 'TotalAssets': 525381, 'TotalLiabilities': 343360, 'CurrentAssets': 150035, 'CurrentLiabilities': 147582, 'ShareholdersEquity': 182021},
        '2024': {'Revenue': 600000, 'COGS': 345000, 'NetIncome': 35000, 'TotalAssets': 550000, 'TotalLiabilities': 360000, 'CurrentAssets': 160000, 'CurrentLiabilities': 155000, 'ShareholdersEquity': 190000}, # Placeholder
    },
    'MSFT': {
        '2021': {'Revenue': 168088, 'COGS': 52232, 'NetIncome': 61271, 'TotalAssets': 333779, 'TotalLiabilities': 191791, 'CurrentAssets': 158356, 'CurrentLiabilities': 73676, 'ShareholdersEquity': 141988},
        '2022': {'Revenue': 198270, 'COGS': 62650, 'NetIncome': 72738, 'TotalAssets': 364843, 'TotalLiabilities': 213271, 'CurrentAssets': 168536, 'CurrentLiabilities': 78248, 'ShareholdersEquity': 151572},
        '2023': {'Revenue': 211915, 'COGS': 67733, 'NetIncome': 72361, 'TotalAssets': 411976, 'TotalLiabilities': 239276, 'CurrentAssets': 177439, 'CurrentLiabilities': 89201, 'ShareholdersEquity': 172700},
        '2024': {'Revenue': 230000, 'COGS': 75000, 'NetIncome': 80000, 'TotalAssets': 450000, 'TotalLiabilities': 250000, 'CurrentAssets': 190000, 'CurrentLiabilities': 95000, 'ShareholdersEquity': 200000}, # Placeholder
    },
    'GOOGL': {
        '2021': {'Revenue': 257637, 'COGS': 118485, 'NetIncome': 68011, 'TotalAssets': 352638, 'TotalLiabilities': 117565, 'CurrentAssets': 197025, 'CurrentLiabilities': 65719, 'ShareholdersEquity': 235073},
        '2022': {'Revenue': 282836, 'COGS': 130752, 'NetIncome': 59972, 'TotalAssets': 369871, 'TotalLiabilities': 122820, 'CurrentAssets': 188846, 'CurrentLiabilities': 68269, 'ShareholdersEquity': 247051},
        '2023': {'Revenue': 305625, 'COGS': 143431, 'NetIncome': 73795, 'TotalAssets': 402370, 'TotalLiabilities': 128956, 'CurrentAssets': 202613, 'CurrentLiabilities': 69403, 'ShareholdersEquity': 273414},
        '2024': {'Revenue': 330000, 'COGS': 155000, 'NetIncome': 85000, 'TotalAssets': 430000, 'TotalLiabilities': 140000, 'CurrentAssets': 220000, 'CurrentLiabilities': 75000, 'ShareholdersEquity': 290000}, # Placeholder
    },
    'CRM': {
        '2021': {'Revenue': 21252, 'COGS': 5005, 'NetIncome': 1456, 'TotalAssets': 84792, 'TotalLiabilities': 46682, 'CurrentAssets': 28628, 'CurrentLiabilities': 16738, 'ShareholdersEquity': 38110},
        '2022': {'Revenue': 26492, 'COGS': 6721, 'NetIncome': 204, 'TotalAssets': 95483, 'TotalLiabilities': 54728, 'CurrentAssets': 33792, 'CurrentLiabilities': 19808, 'ShareholdersEquity': 40755},
        '2023': {'Revenue': 31352, 'COGS': 7990, 'NetIncome': 208, 'TotalAssets': 98982, 'TotalLiabilities': 57322, 'CurrentAssets': 38902, 'CurrentLiabilities': 22501, 'ShareholdersEquity': 41660},
        '2024': {'Revenue': 35000, 'COGS': 9000, 'NetIncome': 1500, 'TotalAssets': 105000, 'TotalLiabilities': 60000, 'CurrentAssets': 42000, 'CurrentLiabilities': 25000, 'ShareholdersEquity': 45000}, # Placeholder
    }
}
```


```python
# Create a list of records from the nested dictionary
records = []
for ticker, years_data in raw_data.items():
    for year, metrics in years_data.items():
        record = {'Ticker': ticker, 'Year': int(year)}
        record.update(metrics)
        records.append(record)

# Convert to DataFrame and set a proper index
df = pd.DataFrame(records)
df.set_index(['Ticker', 'Year'], inplace=True)
df.sort_index(level=['Ticker', 'Year'], inplace=True)

# Calculate Gross Profit (Revenue - COGS)
df['GrossProfit'] = df['Revenue'] - df['COGS']

print("Raw financial data loaded into DataFrame 'df'.")
print("\nFirst 5 rows of the DataFrame:")
print(df.head())
```

    Raw financial data loaded into DataFrame 'df'.
    
    First 5 rows of the DataFrame:
                 Revenue    COGS  NetIncome  TotalAssets  TotalLiabilities  \
    Ticker Year                                                              
    AMZN   2021   469822  270747      33364       420549            277903   
           2022   513983  296901      -2722       462719            301431   
           2023   574785  329068      30425       525381            343360   
           2024   600000  345000      35000       550000            360000   
    CRM    2021    21252    5005       1456        84792             46682   
    
                 CurrentAssets  CurrentLiabilities  ShareholdersEquity  \
    Ticker Year                                                          
    AMZN   2021         161834              132402              142646   
           2022         136155              145914              161288   
           2023         150035              147582              182021   
           2024         160000              155000              190000   
    CRM    2021          28628               16738               38110   
    
                 GrossProfit  
    Ticker Year               
    AMZN   2021       199075  
           2022       217082  
           2023       245717  
           2024       255000  
    CRM    2021        16247  
    


```python
## --- Profitability Ratios ---
# Gross Profit Margin
df['GrossProfitMargin'] = df['GrossProfit'] / df['Revenue']
# Net Profit Margin
df['NetProfitMargin'] = df['NetIncome'] / df['Revenue']
# Return on Assets (ROA)
# Using Average Total Assets is more accurate, but for simplicity here we use end-of-period
df['ROA'] = df['NetIncome'] / df['TotalAssets']
# Return on Equity (ROE)
df['ROE'] = df['NetIncome'] / df['ShareholdersEquity']

## --- Liquidity Ratios ---
# Current Ratio
df['CurrentRatio'] = df['CurrentAssets'] / df['CurrentLiabilities']

## --- Solvency/Leverage Ratios ---
# Debt to Equity (approximation using Total Liabilities)
df['DebtToEquity'] = df['TotalLiabilities'] / df['ShareholdersEquity']

## --- Valuation/Other Ratios (Requires Market Data, which is not in raw_data) ---
# Assuming a constant share count and share price for a simple P/E Ratio calculation
# In a real scenario, you'd need Shares Outstanding and Market Cap.
# Let's add 'SharesOutstanding' as a placeholder for demonstration purposes
# Placeholder: SharesOutstanding (in Millions)
shares_data = {
    ('AMZN', 2021): 510, ('AMZN', 2022): 500, ('AMZN', 2023): 490, ('AMZN', 2024): 480,
    ('MSFT', 2021): 7500, ('MSFT', 2022): 7450, ('MSFT', 2023): 7400, ('MSFT', 2024): 7350,
    ('GOOGL', 2021): 6500, ('GOOGL', 2022): 6450, ('GOOGL', 2023): 6400, ('GOOGL', 2024): 6350,
    ('CRM', 2021): 1000, ('CRM', 2022): 1000, ('CRM', 2023): 1000, ('CRM', 2024): 1000,
}
df['SharesOutstanding'] = df.index.map(lambda x: shares_data.get(x, np.nan))

# Earnings Per Share (EPS)
# Note: NetIncome is in millions, SharesOutstanding is in millions, so EPS is in dollars/share
df['EPS'] = df['NetIncome'] / df['SharesOutstanding']

print("Financial metrics calculated and added to the DataFrame.")
print("\nCalculated Ratios for 2024:")
print(df.loc[(slice(None), 2024), ['NetProfitMargin', 'CurrentRatio', 'ROE', 'EPS']])
```

    Financial metrics calculated and added to the DataFrame.
    
    Calculated Ratios for 2024:
                 NetProfitMargin  CurrentRatio       ROE        EPS
    Ticker Year                                                    
    AMZN   2024         0.058333      1.032258  0.184211  72.916667
    CRM    2024         0.042857      1.680000  0.033333   1.500000
    GOOGL  2024         0.257576      2.933333  0.293103  13.385827
    MSFT   2024         0.347826      2.000000  0.400000  10.884354
    


```python
forecast_years = [2025, 2026]
forecast_df = pd.DataFrame(index=pd.MultiIndex.from_product([df.index.get_level_values('Ticker').unique(), forecast_years], names=['Ticker', 'Year']))

for ticker in df.index.get_level_values('Ticker').unique():
    # Historical data for the current ticker
    hist_data = df.loc[ticker].sort_index()

    # --- Forecasting Revenue (Using 3-Year Moving Average of Revenue) ---
    # Calculates the average of the last 3 years (2022, 2023, 2024)
    rev_ma = hist_data['Revenue'].iloc[-3:].mean()
    forecast_df.loc[(ticker, 2025), 'Revenue'] = rev_ma * 1.05 # Add a 5% growth factor to the MA
    forecast_df.loc[(ticker, 2026), 'Revenue'] = forecast_df.loc[(ticker, 2025), 'Revenue'] * 1.05 # Simple 5% growth on 2025

    # --- Forecasting Net Income (Using Average Historical Growth Rate) ---
    # Calculate Year-over-Year Growth
    hist_data['NetIncome_Growth'] = hist_data['NetIncome'].pct_change()
    avg_ni_growth = hist_data['NetIncome_Growth'].iloc[-3:].mean() # Average growth of last 3 years

    # Apply average growth to forecast Net Income
    forecast_df.loc[(ticker, 2025), 'NetIncome'] = hist_data['NetIncome'].iloc[-1] * (1 + avg_ni_growth)
    forecast_df.loc[(ticker, 2026), 'NetIncome'] = forecast_df.loc[(ticker, 2025), 'NetIncome'] * (1 + avg_ni_growth)

    # --- Forecasting Total Assets (Simplistic: Average Historical Growth Rate) ---
    hist_data['TotalAssets_Growth'] = hist_data['TotalAssets'].pct_change()
    avg_ta_growth = hist_data['TotalAssets_Growth'].iloc[-3:].mean()

    # Apply average growth to forecast Total Assets
    forecast_df.loc[(ticker, 2025), 'TotalAssets'] = hist_data['TotalAssets'].iloc[-1] * (1 + avg_ta_growth)
    forecast_df.loc[(ticker, 2026), 'TotalAssets'] = forecast_df.loc[(ticker, 2025), 'TotalAssets'] * (1 + avg_ta_growth)

    # --- Simple Placeholder Forecasting for Ratios (Assuming constant ratios for 2025-2026) ---
    # For a full model, you would forecast all P&L and Balance Sheet items.
    # Here, we will use the forecast Revenue/NI/TA to calculate the forecasted ratios.
    # Other items (COGS, Equity) are approximated based on 2024 ratios.

    # Approximating COGS based on 2024 Gross Profit Margin
    gpm_2024 = hist_data.loc[2024, 'GrossProfitMargin']
    forecast_df.loc[(ticker, 2025), 'GrossProfit'] = forecast_df.loc[(ticker, 2025), 'Revenue'] * gpm_2024
    forecast_df.loc[(ticker, 2026), 'GrossProfit'] = forecast_df.loc[(ticker, 2026), 'Revenue'] * gpm_2024

    # Approximating Shareholders' Equity based on 2024 Total Assets
    equity_ratio_2024 = hist_data.loc[2024, 'ShareholdersEquity'] / hist_data.loc[2024, 'TotalAssets']
    forecast_df.loc[(ticker, 2025), 'ShareholdersEquity'] = forecast_df.loc[(ticker, 2025), 'TotalAssets'] * equity_ratio_2024
    forecast_df.loc[(ticker, 2026), 'ShareholdersEquity'] = forecast_df.loc[(ticker, 2026), 'TotalAssets'] * equity_ratio_2024

# Combine historical and forecasted data
df_full = pd.concat([df, forecast_df], axis=0).sort_index(level=[0, 1])

# Re-calculate the key ratios for the combined DataFrame
df_full['NetProfitMargin'] = df_full['NetIncome'] / df_full['Revenue']
df_full['ROE'] = df_full['NetIncome'] / df_full['ShareholdersEquity']
df_full['ROA'] = df_full['NetIncome'] / df_full['TotalAssets']
# Add forecasted EPS (assuming SharesOutstanding remains constant for 2025/2026 at 2024 level)
for ticker in df.index.get_level_values('Ticker').unique():
    shares_2024 = df.loc[(ticker, 2024), 'SharesOutstanding']
    df_full.loc[(ticker, forecast_years), 'SharesOutstanding'] = shares_2024
df_full['EPS'] = df_full['NetIncome'] / df_full['SharesOutstanding']


print("Forecasting complete. 'df_full' contains historical (2021-2024) and forecasted (2025-2026) data.")
print("\nForecasted Net Profit Margins (2025 & 2026):")
print(df_full.loc[(slice(None), forecast_years), 'NetProfitMargin'].unstack(level='Ticker'))
```

    Forecasting complete. 'df_full' contains historical (2021-2024) and forecasted (2025-2026) data.
    
    Forecasted Net Profit Margins (2025 & 2026):
    Ticker      AMZN       CRM     GOOGL      MSFT
    Year                                          
    2025   -0.199527  0.128807  0.287698  0.391260
    2026    0.640303  0.342309  0.298121  0.408344
    


```python
# Ratios to plot
ratios_to_plot = ['NetProfitMargin', 'ROE', 'CurrentRatio', 'EPS']

# Create a figure for all plots
fig, axes = plt.subplots(len(ratios_to_plot), 1, figsize=(15, 5 * len(ratios_to_plot)))
plt.suptitle('Financial Performance Metrics (2021-2026 Forecast)', fontsize=16, y=1.02)

for i, ratio in enumerate(ratios_to_plot):
    ax = axes[i]
    ratio_data = df_full[ratio].unstack(level='Ticker')

    # Plot the historical data
    ratio_data.loc[2021:2024].plot(kind='line', style='o-', ax=ax, legend=False, color=['b', 'g', 'r', 'c'])

    # Plot the forecasted data as a dashed line
    ratio_data.loc[2024:2026].plot(kind='line', style='--x', ax=ax, legend=False, color=['b', 'g', 'r', 'c'])

    # Add a vertical line to separate historical from forecast
    ax.axvline(x=2024.5, color='gray', linestyle=':', linewidth=2, label='Forecast Start')

    ax.set_title(f'Time-Series Trend: {ratio}', fontsize=14)
    ax.set_xlabel('Year')
    ax.set_ylabel(ratio)
    ax.ticklabel_format(style='plain', axis='y')
    ax.grid(True, linestyle='--', alpha=0.6)

# Add a single legend to the last subplot
handles, labels = axes[0].get_legend_handles_labels()
fig.legend(handles, labels, loc='upper right', bbox_to_anchor=(0.9, 0.95), ncol=4, title="Company")

plt.tight_layout(rect=[0, 0, 1, 0.98])
plt.show()

#
```


    
![png](output_5_0.png)
    



```python
print("##  Interpretation of Financial Results (Based on placeholders)\n")

# --- Identify Improving/Declining Trends (Focus on ROE) ---
print("### 1. Trend Analysis (Focus: ROE)")
roe_change = df_full.loc[(slice(None), 2026), 'ROE'] - df_full.loc[(slice(None), 2021), 'ROE']
improving_firms = roe_change[roe_change > 0].index.get_level_values('Ticker').tolist()
declining_firms = roe_change[roe_change <= 0].index.get_level_values('Ticker').tolist()
print(f"* Firms showing improving ROE (2021-2026 F): **{', '.join(improving_firms)}**")
print(f"* Firms showing declining/stable ROE (2021-2026 F): **{', '.join(declining_firms)}**")
print("> *Insight:* Increasing ROE generally indicates effective use of shareholder capital. However, check for increases driven by excessive debt (high DebtToEquity).\n")

# --- Best Performing Firm (Focus on Net Profit Margin and EPS) ---
print("### 2. Best Overall Performance (Focus: Profitability)")
# Calculate average Net Profit Margin over the entire period
avg_npm = df_full['NetProfitMargin'].groupby('Ticker').mean().sort_values(ascending=False)
best_firm = avg_npm.index[0]
print(f"* Best Overall Firm (Average Net Profit Margin 2021-2026 F): **{best_firm}** with an average NPM of **{avg_npm.iloc[0]:.2%}**.")
print(f"* {best_firm} also has the highest average EPS: **${df_full['EPS'].groupby('Ticker').mean().max():.2f}**.")
print("> *Insight:* A consistently high Net Profit Margin shows strong cost control relative to revenue.\n")

# --- Liquidity Insight (Current Ratio) ---
print("### 3. Liquidity Insight (Focus: Current Ratio)")
current_ratio_2024 = df_full.loc[(slice(None), 2024), 'CurrentRatio'].sort_values()
lowest_liquidity_firm = current_ratio_2024.index.get_level_values('Ticker')[0]
print(f"* Firm with the lowest Current Ratio in 2024: **{lowest_liquidity_firm}** ({current_ratio_2024.iloc[0]:.2f}).")
print("> *Insight:* A ratio below 1.0 (like AMZN's placeholder) suggests a potential challenge in meeting short-term obligations using only current assets, indicating a need for caution or deeper analysis of working capital management.")
```

    ##  Interpretation of Financial Results (Based on placeholders)
    
    ### 1. Trend Analysis (Focus: ROE)
    * Firms showing improving ROE (2021-2026 F): ****
    * Firms showing declining/stable ROE (2021-2026 F): ****
    > *Insight:* Increasing ROE generally indicates effective use of shareholder capital. However, check for increases driven by excessive debt (high DebtToEquity).
    
    ### 2. Best Overall Performance (Focus: Profitability)
    * Best Overall Firm (Average Net Profit Margin 2021-2026 F): **MSFT** with an average NPM of **37.00%**.
    * MSFT also has the highest average EPS: **$129.53**.
    > *Insight:* A consistently high Net Profit Margin shows strong cost control relative to revenue.
    
    ### 3. Liquidity Insight (Focus: Current Ratio)
    * Firm with the lowest Current Ratio in 2024: **AMZN** (1.03).
    > *Insight:* A ratio below 1.0 (like AMZN's placeholder) suggests a potential challenge in meeting short-term obligations using only current assets, indicating a need for caution or deeper analysis of working capital management.
    


```python
# Placeholder ESG Risk Ratings (Lower Score is Better/Lower Risk)
esg_data = {
    'Ticker': ['AMZN', 'MSFT', 'GOOGL', 'CRM'],
    'ESG_Risk_Score': [26.0, 18.2, 16.5, 14.9], # Example Scores
    'ESG_Percentile': [45, 15, 10, 5]
}
df_esg = pd.DataFrame(esg_data).set_index('Ticker')

print("ESG Risk Scores Loaded:")
print(df_esg)

# Plotting ESG Scores
plt.figure(figsize=(10, 6))
sns.barplot(x=df_esg.index, y='ESG_Risk_Score', data=df_esg, palette='viridis')
plt.title('ESG Risk Scores Comparison (Lower is Better)', fontsize=14)
plt.ylabel('ESG Risk Score (in points)')
plt.xlabel('Company Ticker')
plt.show()

#
```

    ESG Risk Scores Loaded:
            ESG_Risk_Score  ESG_Percentile
    Ticker                                
    AMZN              26.0              45
    MSFT              18.2              15
    GOOGL             16.5              10
    CRM               14.9               5
    

    C:\Users\goruj\AppData\Local\Temp\ipykernel_29584\516975938.py:14: FutureWarning: 
    
    Passing `palette` without assigning `hue` is deprecated and will be removed in v0.14.0. Assign the `x` variable to `hue` and set `legend=False` for the same effect.
    
      sns.barplot(x=df_esg.index, y='ESG_Risk_Score', data=df_esg, palette='viridis')
    


    
![png](output_7_2.png)
    



```python
print("##  ESG Risk and Financial Performance Analysis\n")

# Calculate the average Net Profit Margin over the historical period (2021-2024)
avg_npm_hist = df.loc[(slice(None), [2021, 2022, 2023, 2024]), 'NetProfitMargin'].groupby('Ticker').mean()

# Combine ESG Score and Average NPM
df_esg_analysis = df_esg.copy()
df_esg_analysis['Avg_NetProfitMargin'] = avg_npm_hist * 100 # Convert to percentage

# Calculate Correlation
correlation = df_esg_analysis['ESG_Risk_Score'].corr(df_esg_analysis['Avg_NetProfitMargin'])

print(df_esg_analysis[['ESG_Risk_Score', 'Avg_NetProfitMargin']])
print(f"\n* Correlation between ESG Risk Score and Average Net Profit Margin (2021-2024): **{correlation:.2f}**")

print("\n### Analysis:")
if correlation < 0:
    print(f"> The negative correlation ({correlation:.2f}) suggests that **firms with lower ESG Risk Scores (better performance)** tend to have **higher historical Net Profit Margins** (stronger financial performance). This supports the hypothesis that strong sustainability practices may correlate with better operational efficiency and profitability.")
elif correlation > 0:
    print(f"> The positive correlation ({correlation:.2f}) suggests that **firms with higher ESG Risk Scores (worse performance)** tend to have **higher historical Net Profit Margins**. This may indicate that for this specific industry/period, financial success is not yet strongly tied to lower ESG risk.")
else:
    print("> The correlation is close to zero, suggesting no strong linear relationship between ESG risk and historical Net Profit Margin for these companies.")
```

    ##  ESG Risk and Financial Performance Analysis
    
            ESG_Risk_Score  Avg_NetProfitMargin
    Ticker                                     
    AMZN              26.0             4.424610
    MSFT              18.2            35.516731
    GOOGL             16.5            24.376245
    CRM               14.9             3.142578
    
    * Correlation between ESG Risk Score and Average Net Profit Margin (2021-2024): **-0.28**
    
    ### Analysis:
    > The negative correlation (-0.28) suggests that **firms with lower ESG Risk Scores (better performance)** tend to have **higher historical Net Profit Margins** (stronger financial performance). This supports the hypothesis that strong sustainability practices may correlate with better operational efficiency and profitability.
    


```python
# Create a list of records from the nested dictionary
records = []
for ticker, years_data in raw_data.items():
    for year, metrics in years_data.items():
        record = {'Ticker': ticker, 'Year': int(year)}
        record.update(metrics)
        records.append(record)

# Convert to DataFrame
df = pd.DataFrame(records)
df.set_index(['Ticker', 'Year'], inplace=True)
df.sort_index(level=['Ticker', 'Year'], inplace=True)

# Initial Calculation: Gross Profit
df['GrossProfit'] = df['Revenue'] - df['COGS']

print("Raw financial data loaded into DataFrame 'df' (2021-2024).")
```

    Raw financial data loaded into DataFrame 'df' (2021-2024).
    


```python
## --- Profitability Ratios ---
df['GrossProfitMargin'] = df['GrossProfit'] / df['Revenue']
df['NetProfitMargin'] = df['NetIncome'] / df['Revenue']
df['ROA'] = df['NetIncome'] / df['TotalAssets']
df['ROE'] = df['NetIncome'] / df['ShareholdersEquity']

## --- Liquidity & Solvency Ratios ---
df['CurrentRatio'] = df['CurrentAssets'] / df['CurrentLiabilities']
df['DebtToEquity'] = df['TotalLiabilities'] / df['ShareholdersEquity']

## --- Valuation/Other Ratios (EPS) ---
df['SharesOutstanding'] = df.index.map(lambda x: shares_data.get(x, np.nan))
df['EPS'] = df['NetIncome'] / df['SharesOutstanding']

print("Historical financial metrics (2021-2024) calculated.")
print("\nNet Profit Margins (2024):")
print((df.loc[(slice(None), 2024), 'NetProfitMargin'] * 100).map('{:.2f}%'.format))
```

    Historical financial metrics (2021-2024) calculated.
    
    Net Profit Margins (2024):
    Ticker  Year
    AMZN    2024     5.83%
    CRM     2024     4.29%
    GOOGL   2024    25.76%
    MSFT    2024    34.78%
    Name: NetProfitMargin, dtype: object
    


```python
forecast_years = [2025, 2026]
tickers = df.index.get_level_values('Ticker').unique()

# Create an empty DataFrame for forecast data
forecast_df = pd.DataFrame(index=pd.MultiIndex.from_product([tickers, forecast_years], names=['Ticker', 'Year']))

for ticker in tickers:
    hist_data = df.loc[ticker].sort_index()

    # 1. Forecast Revenue (3-Year Moving Average + 5% assumed growth)
    rev_ma_base = hist_data['Revenue'].iloc[-3:].mean() # Avg of 2022, 2023, 2024
    forecast_df.loc[(ticker, 2025), 'Revenue'] = rev_ma_base * 1.05
    forecast_df.loc[(ticker, 2026), 'Revenue'] = forecast_df.loc[(ticker, 2025), 'Revenue'] * 1.05

    # 2. Forecast Net Income (Average Historical Growth Rate)
    # Calculate Year-over-Year Growth (handle division by zero/negative income if needed)
    ni_growth = hist_data['NetIncome'].pct_change().replace([np.inf, -np.inf], np.nan).dropna()
    # Use average growth of last 3 years, default to 5% if insufficient data or highly volatile
    avg_ni_growth = ni_growth.iloc[-3:].mean() if len(ni_growth) >= 3 else 0.05
    
    forecast_df.loc[(ticker, 2025), 'NetIncome'] = hist_data['NetIncome'].iloc[-1] * (1 + avg_ni_growth)
    forecast_df.loc[(ticker, 2026), 'NetIncome'] = forecast_df.loc[(ticker, 2025), 'NetIncome'] * (1 + avg_ni_growth)
    
    # 3. Forecast Total Assets (Average Historical Growth Rate)
    ta_growth = hist_data['TotalAssets'].pct_change().replace([np.inf, -np.inf], np.nan).dropna()
    avg_ta_growth = ta_growth.iloc[-3:].mean() if len(ta_growth) >= 3 else 0.05
    
    forecast_df.loc[(ticker, 2025), 'TotalAssets'] = hist_data['TotalAssets'].iloc[-1] * (1 + avg_ta_growth)
    forecast_df.loc[(ticker, 2026), 'TotalAssets'] = forecast_df.loc[(ticker, 2025), 'TotalAssets'] * (1 + avg_ta_growth)

    # 4. Approximate other items based on 2024 ratios (for ratio calculation)
    gpm_2024 = hist_data.loc[2024, 'GrossProfitMargin']
    equity_ratio_2024 = hist_data.loc[2024, 'ShareholdersEquity'] / hist_data.loc[2024, 'TotalAssets']
    shares_2024 = hist_data.loc[2024, 'SharesOutstanding']

    # Approximated Gross Profit
    forecast_df.loc[(ticker, 2025), 'GrossProfit'] = forecast_df.loc[(ticker, 2025), 'Revenue'] * gpm_2024
    forecast_df.loc[(ticker, 2026), 'GrossProfit'] = forecast_df.loc[(ticker, 2026), 'Revenue'] * gpm_2024

    # Approximated Shareholders' Equity
    forecast_df.loc[(ticker, 2025), 'ShareholdersEquity'] = forecast_df.loc[(ticker, 2025), 'TotalAssets'] * equity_ratio_2024
    forecast_df.loc[(ticker, 2026), 'ShareholdersEquity'] = forecast_df.loc[(ticker, 2026), 'TotalAssets'] * equity_ratio_2024
    
    # Constant Shares Outstanding
    forecast_df.loc[(ticker, forecast_years), 'SharesOutstanding'] = shares_2024

# Combine historical and forecasted data
df_full = pd.concat([df.drop(columns=['SharesOutstanding']), forecast_df], axis=0).sort_index(level=[0, 1])

# Re-calculate the key ratios for the combined DataFrame
df_full['NetProfitMargin'] = df_full['NetIncome'] / df_full['Revenue']
df_full['ROE'] = df_full['NetIncome'] / df_full['ShareholdersEquity']
df_full['ROA'] = df_full['NetIncome'] / df_full['TotalAssets']
df_full['EPS'] = df_full['NetIncome'] / df_full['SharesOutstanding']

print("Forecasting (2025-2026) complete. Data stored in 'df_full'.")
```

    Forecasting (2025-2026) complete. Data stored in 'df_full'.
    


```python
# Ratios to plot (including the forecasted period)
ratios_to_plot = ['NetProfitMargin', 'ROE', 'CurrentRatio', 'EPS']

fig, axes = plt.subplots(len(ratios_to_plot), 1, figsize=(15, 5 * len(ratios_to_plot)))
plt.suptitle('Financial Performance Metrics (2021-2026 Forecast)', fontsize=16, y=1.02)

for i, ratio in enumerate(ratios_to_plot):
    ax = axes[i]
    ratio_data = df_full[ratio].unstack(level='Ticker')

    # Plot the full series (Historical + Forecast)
    ratio_data.plot(kind='line', style='o-', ax=ax, legend=False)
    
    # Mark the forecast period by changing style/color, or simply the vertical line
    
    # Add a vertical line to separate historical (<= 2024) from forecast (>= 2025)
    ax.axvline(x=2024.0, color='red', linestyle=':', linewidth=2, label='Forecast Start')

    ax.set_title(f'Time-Series Trend: {ratio}', fontsize=14)
    ax.set_xlabel('Year')
    ax.set_ylabel(ratio if ratio != 'NetProfitMargin' else 'Net Profit Margin (%)')
    ax.ticklabel_format(style='plain', axis='y')
    ax.grid(True, linestyle='--', alpha=0.6)

# Add a single legend to the last subplot
handles, labels = axes[0].get_legend_handles_labels()
fig.legend(handles, labels, loc='upper right', bbox_to_anchor=(0.95, 0.95), ncol=4, title="Company")

plt.tight_layout(rect=[0, 0, 1, 0.98])
plt.show()

#
```


    
![png](output_12_0.png)
    



```python
print("##  Financial Interpretation (2021-2026 Forecast)\n")

# --- 1. Identify Improving/Declining Trends (Focus on ROE) ---
print("### 1. Trend Analysis (Return on Equity - ROE)")
roe_start = df_full.loc[(slice(None), 2021), 'ROE']
roe_end = df_full.loc[(slice(None), 2026), 'ROE']
roe_change = roe_end - roe_start
improving_firms = roe_change[roe_change > 0].index.get_level_values('Ticker').tolist()
declining_firms = roe_change[roe_change <= 0].index.get_level_values('Ticker').tolist()

print(f"* Firms showing **improving ROE** (2021 to 2026 F): **{', '.join(improving_firms)}**")
print(f"* Firms showing **declining/stable ROE**: **{', '.join(declining_firms)}**")

# --- 2. Best Overall Performance (Focus on Net Profit Margin) ---
print("\n### 2. Best Overall Performance (Profitability)")
avg_npm = df_full['NetProfitMargin'].loc[(slice(None), slice(2021, 2026))].groupby('Ticker').mean().sort_values(ascending=False)
best_firm_npm = avg_npm.index[0]
print(f"* Best Overall Firm (Highest Average Net Profit Margin 2021-2026 F): **{best_firm_npm}** ({avg_npm.iloc[0]:.2%}).")

# --- 3. Liquidity Insight (Current Ratio) ---
print("\n### 3. Liquidity Insight (Current Ratio)")
current_ratio_2024 = df_full.loc[(slice(None), 2024), 'CurrentRatio'].sort_values()
highest_liquidity_firm = current_ratio_2024.index.get_level_values('Ticker')[-1]
print(f"* Firm with the highest liquidity (Current Ratio in 2024): **{highest_liquidity_firm}** ({current_ratio_2024.iloc[-1]:.2f}).")
print(f"* Note: **AMZN** has the lowest current ratio ({current_ratio_2024.iloc[0]:.2f}), indicating a tighter short-term financial position compared to peers.")
```

    ## 📊 Financial Interpretation (2021-2026 Forecast)
    
    ### 1. Trend Analysis (Return on Equity - ROE)
    * Firms showing **improving ROE** (2021 to 2026 F): ****
    * Firms showing **declining/stable ROE**: ****
    
    ### 2. Best Overall Performance (Profitability)
    * Best Overall Firm (Highest Average Net Profit Margin 2021-2026 F): **MSFT** (37.00%).
    
    ### 3. Liquidity Insight (Current Ratio)
    * Firm with the highest liquidity (Current Ratio in 2024): **GOOGL** (2.93).
    * Note: **AMZN** has the lowest current ratio (1.03), indicating a tighter short-term financial position compared to peers.
    


```python
# Placeholder ESG Risk Ratings (Lower Score is Better/Lower Risk)
# Scores are from actual providers but simplified/averaged for this example
esg_data = {
    'Ticker': ['AMZN', 'MSFT', 'GOOGL', 'CRM'],
    'ESG_Risk_Score': [26.0, 18.2, 16.5, 14.9], 
    'ESG_Percentile': [45, 15, 10, 5]
}
df_esg = pd.DataFrame(esg_data).set_index('Ticker')

print("ESG Risk Scores Loaded:")
print(df_esg)

# Plotting ESG Scores
plt.figure(figsize=(10, 6))
sns.barplot(x=df_esg.index, y='ESG_Risk_Score', data=df_esg, palette='viridis')
plt.title('ESG Risk Scores Comparison (Lower Score = Lower Risk)', fontsize=14)
plt.ylabel('ESG Risk Score (in points)')
plt.xlabel('Company Ticker')
plt.show()

#
```

    ESG Risk Scores Loaded:
            ESG_Risk_Score  ESG_Percentile
    Ticker                                
    AMZN              26.0              45
    MSFT              18.2              15
    GOOGL             16.5              10
    CRM               14.9               5
    

    C:\Users\goruj\AppData\Local\Temp\ipykernel_29584\189612942.py:15: FutureWarning: 
    
    Passing `palette` without assigning `hue` is deprecated and will be removed in v0.14.0. Assign the `x` variable to `hue` and set `legend=False` for the same effect.
    
      sns.barplot(x=df_esg.index, y='ESG_Risk_Score', data=df_esg, palette='viridis')
    


    
![png](output_14_2.png)
    



```python
print("## 🌍 ESG Risk and Financial Performance Analysis\n")

# Calculate the average Net Profit Margin over the historical period (2021-2024)
avg_npm_hist = df_full.loc[(slice(None), slice(2021, 2024)), 'NetProfitMargin'].groupby('Ticker').mean()

# Combine ESG Score and Average NPM
df_esg_analysis = df_esg.copy()
df_esg_analysis['Avg_NetProfitMargin'] = avg_npm_hist * 100 # Convert to percentage

# Calculate Correlation
correlation = df_esg_analysis['ESG_Risk_Score'].corr(df_esg_analysis['Avg_NetProfitMargin'])

print(df_esg_analysis[['ESG_Risk_Score', 'Avg_NetProfitMargin']])
print(f"\n* Correlation between ESG Risk Score and Average Historical Net Profit Margin (2021-2024): **{correlation:.2f}**")

print("\n### Conclusion:")
if correlation < 0:
    print(f"> The **negative correlation** ({correlation:.2f}) suggests that firms with **lower ESG Risk Scores (better)** tend to have **higher historical profitability (Avg NPM)**. This aligns with the view that good governance and environmental stewardship lead to better long-term financial outcomes by reducing risk and improving efficiency.")
elif correlation > 0:
    print(f"> The **positive correlation** ({correlation:.2f}) suggests that firms with **higher ESG Risk Scores (worse)** tend to have **higher historical profitability (Avg NPM)**. This may indicate that current financial success is not yet strongly penalized by ESG risk, or the risk may materialize in the future.")
else:
    print("> The correlation is close to zero, suggesting no strong linear relationship between ESG risk and historical Net Profit Margin for these specific companies.")
```

    ## 🌍 ESG Risk and Financial Performance Analysis
    
            ESG_Risk_Score  Avg_NetProfitMargin
    Ticker                                     
    AMZN              26.0             4.424610
    MSFT              18.2            35.516731
    GOOGL             16.5            24.376245
    CRM               14.9             3.142578
    
    * Correlation between ESG Risk Score and Average Historical Net Profit Margin (2021-2024): **-0.28**
    
    ### Conclusion:
    > The **negative correlation** (-0.28) suggests that firms with **lower ESG Risk Scores (better)** tend to have **higher historical profitability (Avg NPM)**. This aligns with the view that good governance and environmental stewardship lead to better long-term financial outcomes by reducing risk and improving efficiency.
    


```python

```
