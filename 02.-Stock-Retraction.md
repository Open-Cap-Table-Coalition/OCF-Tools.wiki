# Description
The issuer retracts an issuance of stock before it has been approved.
# Required Variables
| Variable | Type |
|---|---|
id|String
object_type|Constant
date|Date
security_id|String
reason_text|String
# Validation checks
1. A stock issuance with a corresponding security ID must exist for the security_id variable
1. The date of the stock issuance referred to in the security_id must have a date equal to or earlier than the date of the stock retraction
1. The given stock issuance must not have a stock acceptance transaction associated with it
# Notes / Open questions