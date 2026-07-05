# EMCOR UK Contract and Project Financial Control Tracker

A portfolio project simulating the financial control work a finance assistant does across a live contract book, built in Excel.

## Purpose

This model simulates the full contract lifecycle a finance assistant typically supports.

1. Contract set up and client PO matching (risk control)
2. Cost and billing transaction tracking
3. WIP (Work in Progress) reporting by contract and business unit
4. Weekly management dashboard reporting

## Data sources

Contract names, sectors, sites and scope are drawn from verified public sources including company newsroom releases and trade press. Only a small number of contract values are publicly disclosed, and those are labelled "Disclosed (verified)." All other contract values are analyst estimates using a revenue per FTE benchmarking method, shown as low, mid and high ranges, never presented as fact. Cost and billing transactions are synthetic, since internal job costing data is never public.

## Colour key (industry standard)

Blue text means hardcoded input or assumption.
Black text means formula or calculation.
Green text means a link pulling from another sheet.
Yellow fill means a key assumption to review or a confidence flag.

## Tabs

### 1. README
This page explains what the workbook does and how to navigate it. It sets out the full contract lifecycle a finance assistant manages day to day, from setting up a new contract through to reporting its financial position to the business.

![README tab](README.png)

### 2. Assumptions
This is where every estimating method used in the model lives, kept separate from the actual contract data. Since a finance assistant rarely has every number confirmed, this tab shows three different benchmarking approaches, based on staff numbers, procurement value bands, and site counts, each expressed as a low, mid and high range. Centralising these assumptions means one update here flows through every calculation in the workbook automatically.

The revenue per FTE benchmark sits between 55,000 and 75,000 GBP per deployed staff member. The one verified anchor figure, the 90 million GBP United Utilities contract, sat comfortably within the ranges the other three methods produced for similarly sized contracts.

![Assumptions tab](Assumptions.png)

### 3. Contract Register
This is the contract set up stage. Each row represents one contract, with its client, sector, business unit, site count, staffing, term and start date recorded alongside its purchase order status. The risk flag column surfaces any contract where work may have started without a confirmed order, a control point finance teams take seriously.

Across the six contracts the estimated portfolio annual value lands between 53.2 million and 73.1 million GBP, with United Utilities alone accounting for roughly a third of the total on a mid case basis. Five of the six contracts show a confirmed purchase order and are marked on track. Thames Water is the one exception, flagged because its purchase order was never confirmed publicly.

![Contract Register tab](Contract%20Register.png)

### 4. Transactions
This tab logs cost and billing activity for each contract on a weekly basis. In a real finance role this data would come from timesheets, supplier invoices and client billing runs, so here it is built as illustrative weekly entries calculated from each contract's annual value.

Over the twelve week period modelled, total costs came to just over 9.22 million GBP against total billing of just over 9.34 million GBP. The two figures track each other closely by design, since costs accrue weekly while billing lands roughly every fourth week.

![Transactions tab](Transactions.png)

### 5. WIP Report
This is the core deliverable a finance assistant produces regularly. It calculates, for every contract, how much cost has been incurred against how much has actually been billed to the client, both individually and rolled up by business unit.

Five of the six contracts show a small negative WIP balance, meaning billing has run slightly ahead of costs recognised so far, with Cadent showing the largest gap at around 85,000 GBP negative. Anglian Water is the one contract sitting on a positive balance of just over 5,700 GBP, meaning cost has been incurred that has not yet been invoiced. None of these gaps are large relative to the contract values involved, which points to normal timing noise between cost and billing cycles rather than a real financial issue.

![WIP Report tab](WIP%20Report.png)

### 6. Management Dashboard
This is the summary view built for people who do not want to read six sheets to get an answer. It pulls together total contract count, how many are flagged for risk, portfolio value range, and total WIP exposure by business unit into one page.

The headline numbers roll up cleanly from the tabs beneath it, six total contracts, one flagged for risk, a mid case portfolio value of 62.62 million GBP, and a total WIP balance of negative 114,372 GBP across the portfolio.

![Management Dashboard tab](Management%20Dashboard.png)

### 7. Sources
This tab exists because every contract fact used elsewhere in the workbook needs to be defensible, not assumed. Each row names the client, states in plain language what the source actually confirms, links to exactly where that came from, and shows which cell elsewhere in the workbook it supports.

Of the six contracts, only United Utilities has a publicly disclosed value, which is why it was used as the anchor for benchmarking the rest. Thames Water is notable for the opposite reason, trade press explicitly states its value was never disclosed, which is the direct evidence behind treating that contract as unconfirmed.

![Sources tab](Sources.png)

## Tools used

Excel, including SUMIFS, cross sheet formulas, and conditional formatting.
