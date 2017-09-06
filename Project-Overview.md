# Facebook LotLinx Project Overview
Facebook Project will be best described in terms of *Services*. There are scheduled services running through Rundeck and there are others that will run based on requirements. 

We also have a (basic) front-end interface that allows us to make changes to the campaign, view the report or request access to Dealer Facebook Page, etc. 

The project is currently making use of two Databases, one located in the usual LotLinx Server, and one located in a dedicated server just for Facebook. Because we perform a lot of I/O operations on the database(s), a complete separate Replica (of the LotLinx DB Server) is created just for us. 

There are three servers used for this Project. The original plan is to separate tasks and hand over work loads from the main Server to the two Helpers. The last server was also setup to use for testing purposes and I was also planning to use one of the two Helpers to run the Facebook Messenger Bot App product. 

(I will include credential details later).