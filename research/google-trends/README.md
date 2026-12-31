# Google Trends evidence

Collected December 30, 2026 UTC from the public Google Trends Explore time series. Scope is Web Search, all categories, United States or India, and the English search terms shown in each chart. Each chart covers December 1, 2024 through November 28, 2026. India payment results reflect the selected English terms, with no language filter on Google users.

The table compares matched 52-week periods. Period 1 runs December 1, 2024 through November 29, 2025. Period 2 runs November 30, 2025 through November 28, 2026. Means and medians use Google's integer weekly indices. Google scales each chart separately from 0 to 100, with 100 at that chart's highest weekly search interest. Treat the values as relative search interest within the same chart. The same term can score differently when the comparison set changes. The scores measure Google's sample of searches and do not establish Adobe Stock purchases or licensing demand. [Google Trends data FAQ](https://support.google.com/trends/answer/4365533), [Google Trends search terms and topics](https://support.google.com/trends/answer/17309543)

## Source charts and data

| Market and panel | Matched chart | Weekly data |
| --- | --- | --- |
| US aging and accessible bathrooms | [Google Trends](https://trends.google.com/trends/explore?date=2024-12-01%202026-11-28&geo=US&q=aging%20in%20place%2Cbathroom%20grab%20bar%2Cgrab%20bars%2Cfall%20prevention%2Cwalk-in%20shower) | [us_aging.csv](us_aging.csv) |
| US general home electrification | [Google Trends](https://trends.google.com/trends/explore?date=2024-12-01%202026-11-28&geo=US&q=heat%20pump%2CEV%20charger%2Csolar%20panels%2Celectric%20panel%20upgrade%2Chome%20energy%20audit) | [us_energy_broad.csv](us_energy_broad.csv) |
| US specific heat pump terms | [Google Trends](https://trends.google.com/trends/explore?date=2024-12-01%202026-11-28&geo=US&q=heat%20pump%20water%20heater%2Cductless%20heat%20pump%2Cmini%20split%20heat%20pump%2Cheat%20pump%20installation%2Cheat%20pump%20rebate) | [us_energy_specific.csv](us_energy_specific.csv) |
| US reuse and repair | [Google Trends](https://trends.google.com/trends/explore?date=2024-12-01%202026-11-28&geo=US&q=repair%20cafe%2Csmall%20appliance%20repair%2Cright%20to%20repair%2Cappliance%20repair%20shop%2Csewing%20machine%20repair) | [us_repair_specific.csv](us_repair_specific.csv) |
| US climate adaptation | [Google Trends](https://trends.google.com/trends/explore?date=2024-12-01%202026-11-28&geo=US&q=flood%20barrier%2Cdoor%20flood%20barrier%2Cwindow%20shade%2Cheat%20wave%2Cportable%20power%20station) | [us_climate_adaptation.csv](us_climate_adaptation.csv) |
| US specific flood barrier terms | [Google Trends](https://trends.google.com/trends/explore?date=2024-12-01%202026-11-28&geo=US&q=flood%20barrier%2Cdoor%20flood%20barrier%2Cflood%20barriers%20for%20home%2Cgarage%20flood%20barrier%2Cflood%20protection%20for%20home) | [us_flood_protection.csv](us_flood_protection.csv) |
| India general digital payment terms | [Google Trends](https://trends.google.co.in/trends/explore?date=2024-12-01%202026-11-28&geo=IN&q=QR%20code%20payment%2CUPI%20payment%2Cdigital%20payment%2Ccashless%20payment%2Cpayment%20QR%20code) | [in_payments.csv](in_payments.csv) |
| India specific payment QR terms | [Google Trends](https://trends.google.co.in/trends/explore?date=2024-12-01%202026-11-28&geo=IN&q=QR%20code%20payment%2CUPI%20QR%20code%2Cmerchant%20QR%20code%2Cscan%20and%20pay%2Cpayment%20scanner) | [in_payments_specific.csv](in_payments_specific.csv) |

Each CSV contains 520 observations across 104 weekly intervals and five terms. The header includes UTC week start, search term, numerical and display scores, Google's availability flag, and Google's partial interval flag (false where absent). Display scores preserve values such as `<1` even when the numeric value is 0. Rerunning the charts may produce slightly different sampled values.

## Results that inform the image briefs

| Chart | Search term | Mean, period 1 to 2 | Median, period 1 to 2 |
| --- | --- | ---: | ---: |
| US aging | aging in place | 11.46 to 20.75 | 12 to 19.5 |
| US aging | bathroom grab bar | 3.48 to 4.37 | 3 to 4 |
| US aging | grab bars | 37.44 to 41.85 | 38 to 42.5 |
| US aging | fall prevention | 27.96 to 44.88 | 24 to 45.5 |
| US broad energy | heat pump | 31.10 to 51.15 | 30.5 to 46 |
| US specific energy | heat pump water heater | 12.19 to 17.15 | 12 to 15 |
| US specific energy | heat pump installation | 12.56 to 18.98 | 12 to 18 |
| US specific energy | mini split heat pump | 7.90 to 24.38 | 8 to 10 |
| US repair | repair cafe | 10.44 to 24.54 | 9 to 19.5 |
| US repair | small appliance repair | 5.46 to 8.48 | 5 to 8 |
| US repair | right to repair | 26.44 to 51.06 | 25 to 47 |
| US climate adaptation | window shade | 3.12 to 4.77 | 3 to 4 |
| US climate adaptation | heat wave | 5.04 to 9.38 | 3.5 to 7 |
| US climate adaptation | portable power station | 2.54 to 10.63 | 2 to 5 |
| US specific flood protection | flood barrier | 26.71 to 36.38 | 26 to 34 |
| US specific flood protection | door flood barrier | 0.62 to 1.98 | 0 to 0 |
| India general payment | UPI payment | 19.85 to 27.56 | 19 to 24.5 |
| India specific payment | QR code payment | 44.54 to 61.48 | 45 to 62 |
| India specific payment | UPI QR code | 48.85 to 73.48 | 47.5 to 72.5 |
| India specific payment | merchant QR code | 14.27 to 16.77 | 14 to 17 |

Means and medians increased for most terms in the table. The difference is material for `mini split heat pump`, whose mean rose from 7.90 to 24.38 and median from 8 to 10. That term peaked at 100 the week of May 17, 2026. Heat pump water heater and installation have clearer support in their median changes. The broad US energy chart put home energy audit and electric panel upgrade near the reporting floor. Those comparisons do not support a strong demand claim for those terms. In the broad India chart, QR code payment moved from 2.10 to 2.90, with a median of 2 to 3. The higher values in the specific India chart reflect its different comparison set.

The US heat wave term hit 100 the week of June 28, 2026, and flood barrier hit 100 the week of October 4, 2026 in the specific flood chart. Weather can drive sharp spikes, so use the median and repeatable buyer use cases. In the broad climate chart, flood barrier was below 1 or unavailable in 75 of 104 weeks. On the narrower flood chart, it rose across both measures, but door flood barrier still fell below 1 or had no data in 85 weeks. The narrow doorway asset has a weaker Google signal than the general flood barrier category. Window shade and portable power station can include use cases unrelated to climate adaptation.

The useful signal is sustained or rising public interest in activities buyers can illustrate, including adapting a bathroom, installing a heat pump water heater, repairing small appliances, and scanning a payment code at an Indian shop. Use the Adobe Stock inventory checks and buyer guidance alongside this file to decide which compositions to produce first.
