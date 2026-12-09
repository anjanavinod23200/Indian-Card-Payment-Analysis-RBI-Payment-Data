TABLEAU DATA ANALYSIS PROJECT

TITLE : Indian Card Payment Analysis – RBI Payment Data

DATASET DESCRIPTION :

        Indian Card Payment Analysis is a Tableau dashboard project that explores the ATM and Point of Sale (POS) infrastructure of banks in India using selected RBI payment data.
The dashboard focuses on understanding the availability and distribution of ATM and POS infrastructure, tracking changes over time and comparing bank-level deployment.
 

OBJECTIVES

•	Analyse ATM infrastructure across Indian banks.

•	Analyse POS infrastructure across Indian banks.

•	Compare on-site and off-site ATM deployment.

•	Compare online and offline POS deployment.

•	Track ATM and POS infrastructure trends over time.

•	Identify the top 10 banks by ATM and POS deployment.

DASHBOARD :

The Tableau workbook contains one dashboard supported by five worksheets:

1.	KPI – summary measures for ATM and POS infrastructure.

2.	ATM Infrastructure Growth Trend – trend of ATM infrastructure over time.

3.	POS Infrastructure Growth Trend – trend of POS infrastructure over time.

4.	Top 10 Banks by ATM Deployment – bank comparison based on ATM deployment.

5.	Top 10 Banks by POS Deployment – bank comparison based on POS deployment.

	<img width="1600" height="622" alt="Indian Card Payment Analysis" src="https://github.com/user-attachments/assets/7408b707-813e-4813-b323-fe5c663bf791" />


DATASET

Source: RBI payment data 

The dataset includes the following fields:

•	Month

•	Year

•	Month number

•	Start date

•	End date

•	Bank name

•	Number of ATMs on-site

•	Number of ATMs off-site

•	Number of POS online

•	Number of POS offline

This project analyses infrastructure counts. It does not measure transaction values, transaction volumes, revenue or individual customer behaviour.


KEY CALCULATED FIELDS

The Tableau workbook uses calculated fields including:

•	Total ATMs = On-site ATMs + Off-site ATMs

•	Total POS = Online POS + Offline POS

•	On-site ATM %

•	Off-site ATM %

•	Online POS %

•	Offline POS %

ZN() is used in the total calculations to treat null values as zero. This is a calculation choice and should be checked against the original source data before interpreting missing values as actual zero counts.


TOOLS USED :

●	Tableau

●	Microsoft Excel

●	RBI payment data

ORIGINAL DATASET :

Kaggle - Indian card payment data set - RBI_payment_data_as_on_aug_2019

Original Dataset Link : https://www.kaggle.com/datasets/karvalo/indian-card-payment-data-set



PROJECT FILES :

Indian card Payment Analysis – RBI payment.twb

Tableau README.docx
