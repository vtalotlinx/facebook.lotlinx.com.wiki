# Facebook LotLinx Project Overview
Facebook Project will be best described in terms of *Services*. There are scheduled services running through Rundeck and there are others that will run based on requirements. 

We also have a (basic) front-end interface that allows us to make changes to the campaign, view the report or request access to Dealer Facebook Page, etc. 

The project is currently making use of two Databases, one located in the usual LotLinx Server, and one located in a dedicated server just for Facebook. Because we perform a lot of I/O operations on the database(s), a complete separate Replica (of the LotLinx DB Server) is created just for us. 

There are three servers used for this Project. The original plan is to separate tasks and hand over work loads from the main Server to the two Helpers. The last server was also setup to use for testing purposes and I was also planning to use one of the two Helpers to run the Facebook Messenger Bot App product. 

> To sum it up: 
> 1. We perform lookup in the database at scheduled time for new Contracts for each product type.
> 2. We create campaigns for each new contract. 
> 3. We create Ads with corresponding bidding, targeting, ad creative, etc. for each campaign. 
> 4. We check at certain time interval to see if the campaign has met delivery requirements. If yes, we turn it off. If no and the campaign is currently inactive, we turn it back on. 
> 5. We look into the publishedfeed tables every 6 hours and build out new Ads for new VINs and deactivate the ones that went out of feed. 


(Credential details will be sent later).