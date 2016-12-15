### Manual import from CSV
Core_order_account field is automatically set to "import". You can add a header named donation_payment_account to associate imported donations with a specific entity.

AK staff have to add new merchant account options (e.g. to import check donations that aren't processed through your credit card payment processor).

### Debugging fraud attempts

ActionKit currently uses the fraud detection system MaxMind to detect and prevent fraudulent txns. MaxMind looks at a bunch of signals, including: Distance between your IP address and your billing address, Distance between where your card was issued and your IP address (rarely a factor for US donors), User-Agent header, Accept-Language header

You can look at transaction attempts and associated maxmind scores in core_donationattemptlog

### Donation reversal

User's can't reverse their own donations, but a staff user can reverse in the admin UI, and developers can make an XML-RPC call to Order.reverse()