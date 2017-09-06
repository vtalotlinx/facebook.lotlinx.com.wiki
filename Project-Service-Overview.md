Service|Scheduled@|Description|Script(s)|Table(s) related
-------|----------|-----------|---------|----------------
New Contract Lookup and FB Campaign Creation|every 1 hour|
For each product types (core, blast, lead, grandfathered, vindrop, etc.):
1. Lookup in dealervdncontractdetails for newly available+valid contracts
2. Create a Facebook Campaign with corresponding / default templates (bid, targeting, ad creative, etc.)
3. Store contract details + campaign details into corresponding internal tables.|
/scripts/production/update/scanCoreProducts.php
/scripts/production/vinPackageProduction2.php
/scripts/production/leadvbProduction.php
(added later)|
[LotLinx-Server]facebook.contract_details
[LotLinx-Server]facebook.campaigns
[Facebook-Server]facebook.contract_details
[Facebook-Server]facebook.live_campaigns
