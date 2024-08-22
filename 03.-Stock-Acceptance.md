# Description
The holder of a stock issuance approves the issuance from the issuer.
# Required Variables
| Variable | Type |
|---|---|
id|String
object_type|Constant
date|Date
security_id|String
# Validation checks
1. A stock issuance with a corresponding security ID must exist for the security_id variable
1. The date of the stock issuance referred to in the security_id must have a date equal to or earlier than the date of the stock acceptance
1. The given stock issuance must not have a stock retraction transaction associated with it
# Notes / Open questions