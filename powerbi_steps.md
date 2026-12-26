# Power BI build

## 1. Power Query
Get data > Text/CSV > Transform Data. Home > Advanced Editor. Replace everything, fixing the file path:

```
let
  Src = Csv.Document(File.Contents("C:\data\WA_Fn-UseC_-Telco-Customer-Churn.csv"), [Delimiter=",", Encoding=65001]),
  Head = Table.PromoteHeaders(Src),
  NoBlank = Table.SelectRows(Head, each Text.Trim([TotalCharges]) <> ""),
  Typed = Table.TransformColumnTypes(NoBlank, {{"tenure", Int64.Type}, {"MonthlyCharges", type number}, {"TotalCharges", type number}}, "en-US")
in
  Typed
```
Rename the query to T, then Close & Apply.

## 2. New columns (one at a time)
```
Band = SWITCH(TRUE(), T[tenure]<=6,"0-6", T[tenure]<=12,"7-12", T[tenure]<=24,"13-24", T[tenure]<=48,"25-48", "49-72")
BandNo = SWITCH(TRUE(), T[tenure]<=6,1, T[tenure]<=12,2, T[tenure]<=24,3, T[tenure]<=48,4, 5)
```
Select Band > Sort by column > BandNo.

## 3. New measures (one at a time)
```
Cust = COUNTROWS(T)
Churned = CALCULATE([Cust], T[Churn]="Yes")
Churn % = DIVIDE([Churned], [Cust])
Rev Lost = CALCULATE(SUM(T[MonthlyCharges]), T[Churn]="Yes")
```

## 4. One page
- Cards: Cust, Churned, Churn %, Rev Lost
- Column charts: Churn % by Contract, by Band, by PaymentMethod
- Matrix: Contract (rows), Band (columns), Churn % and Cust (values)
- Slicers: InternetService, PaymentMethod

## 5. Check
Cust 7,032 | Churned 1,869 | Churn % 26.58% | Rev Lost about 139,131
Month-to-month + 0-6: 1,413 customers, 55.20% churn

## 6. Upload
Add the .pbix and dashboard.png to the repo. Then add to README.md:
- under the title: ![Dashboard](dashboard.png)
- in Tools: Power BI, DAX
