# Description
The issuer issues stock to a given stakeholder.

# Required Variables
| Variable | Type |
|---|---|
id|String
object_type|Constant
date|Date
security_id|String
custom_id|String
stakeholder_id|String
security_law_exemptions|Array
stock_class_id|String
share_price|Monetary
quantity|Numeric
stock_legends_id|Array

# Validation checks
1. A stakeholder with a corresponding stakeholder ID must exist
1. A stock class with corresponding stock class ID must exist
1. If a stock legend ID included, a stock legend with a corresponding stock legend ID must exist
1. The quantity of the Stock issuance is equal to or less than the current number of shares authorised at class level (If applicable) minus any outstanding Stock issuances

# Notes / Open questions