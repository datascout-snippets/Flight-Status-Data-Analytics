# Flight Status and Air Traffic Analysis

**Are flights failing because they are cancelled, or because they run late?**

A Power BI dashboard on flight status across 10 airlines.

![Flight dashboard 1](Analytics%20Dashboard/Data%20Dashboard%201.jpg)

![Flight dashboard 2](Analytics%20Dashboard/Data%20Dashboard%202.jpg)

## Business question

Which operational problem matters more for passengers and airlines: cancellations or delays?

## Dataset

- **Source:** Airline flight status dataset (`Resources/Airline Dataset.xlsx`)
- **Dashboard population:** about 453K flights across 10 airlines

## Key findings

- **38% of flights were delayed, but only 2% were cancelled.** The operational issue is lateness, not no-shows.
- Delay and cancellation rates can be compared by airline, airport and time period using the dashboard filters.

## Tools

Power BI (interactive filters).

## Repository structure

```
Analytics Dashboard/
  Data Dashboard 1.jpg
  Data Dashboard 2.jpg
  Dashboard/Flight status Analysics.pbix    open in Power BI Desktop
  Dashboard/Flight status Analytics.pdf     static export
Resources/
  Airline Dataset.xlsx
```

## Author

Gyan Prakash Patra · [LinkedIn](https://www.linkedin.com/in/gyan-prakash-patra-037671141/) · patra.gyanprakash@gmail.com

<!--
BEFORE PUBLISHING: the raw Excel file totals about 473K flights, while the dashboard shows 453K (likely rows with a blank airport were excluded).
Add one line explaining which rows you excluded and why.
-->
