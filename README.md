# 🩺 Health Tracking Analysis Dashboard

A Power BI dashboard tracking walking, yoga, blood pressure (BP) and sugar readings for 10 particip
<img width="898" height="489" alt="Health Tracking Dashboard" src="https://github.com/user-attachments/assets/ece5f9b5-79a6-4b11-9cab-2f5539845892" />


## 📌 Objective
To compare participants' BP and sugar readings before and after, alongside their walking and yoga minutes.

## 📊 Key Metrics

| Metric | Value |
|---|---|
| Participants | 10 |
| Average walking time | 33 minutes |
| Total BP reduction | 101 points |
| Average BP reduction | 10.1 points (about 6.6%) |
| Total sugar reduction | 164 points |
| Average sugar reduction | 16.4 points (about 9.5%) |

## 📈 Visuals
- **Walk and Yoga Minutes:** area chart by participant
- **BP Before and After:** bar chart by participant
- **Sugar Before and After:** bar chart by participant
- **Participant ID Slicer:** filters the dashboard to one participant

## 🔍 Key Insights
- All 10 participants had lower BP and sugar readings afterwards.
- Participant 109 had the largest BP drop (17 points).
- Participants 109 and 105 had the largest sugar drop (30 points each).

**Note:** This is a small sample with no comparison group, so it does not show that walking or yoga caused the changes.

## 🛠️ Tools Used
- Power BI Desktop

## 🗂️ Data Fields
`ID`, `Walk Min`, `Yoga Min`, `BP Before`, `BP After`, `Sugar Before`, `Sugar After`

## 🚀 How to Use
1. Clone or download this repository.
2. Open the `.pbix` file in Power BI Desktop.
3. Use the **Participant ID** slicer to view individual results.
