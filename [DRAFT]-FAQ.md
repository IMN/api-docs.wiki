# FAQ


Do you have a process chart?
It would be great to get a process chart on the standard order processing using the web service. When we know the standard process, I think its easier to understand when to send requests and in which order we have to send the request to the web service.
> Answer: Good question, we are currently working on it!
 
Here are some questions regarding the API docs:
1.       Authentication: is there an example how the authentification process works? There are 2 calls to request and reset the token, but it's not clear when these calls are needed.

> Answer: the get token is used on go.imn.io to allow you to get copy/paste the token you have to use to connect to our API from an application that you have developed.
> The reset operation allows you to change your API token if you need it for security reasons for example.

Is there a limited lifespan for the token? Do we have to reset the token regularly?



2.       CorrelationID: where can we get this ID from? Its not clear how to use this ID when we make the first request to the webservice.
3.       Merchant Code and Marketplace Code: can the merchant get these codes also from the IMN frontend?
And do we have to create the merchant account by using the webservice “Create the merchant account using the merchant code”?
4.       Order Items: There are only calls to process the whole order (for example cancel, refund and ship the order), is it also possible to manage each order item separately?
How do we manage partial cancellation or partial shipment?
5.       Call “Declare the abortion of the order change request”: can you please provide a usecase for this call?
Until which order status can the order still be cancelled by the customer?
6.       Call “Delete the order”: can you please provide a usecase for this call?
7.       Call “Refuse Order” and “Cancel Order”: what is the difference of these calls and in which usecase should we prefer one of them?
8.       Call “Complete the publication of the merchant offers”: does this call stop all offers?
Where do we get the parameter “correlationId” from?
9.       Call “Set an Order's merchant information”: What do you need this information for? Why is this information important and in which case should we update it?