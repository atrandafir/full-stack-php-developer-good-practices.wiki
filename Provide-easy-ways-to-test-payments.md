The name of this item is just an example.

The idea is the following.

Imagine you're integrating a Payment Gateway on a custom Checkout process.

And in your shop you have products with pricing as 200usd per item.

In this case if you want to test and validate that everything works in production you have two options.

Option A) 

You use your real credit card and pay 200usd for the product you need to buy in order to validate it works

Option B)

You design the system in such way, so that you can test it by paying only 1usd so you can do more tests without worrying about money.

How?

Well one smart solution could be:
- Add a field on the Users table named "Use Testig Price"
- Then in your Checkout system, if the user has that checkbox enabled, set the order amount to 1USD instead of 200USD

So this is just a concept but the main idea is:  

Whenever you feel like a feature is hard to test as a user, try to come up with smart ways to overcome that and make the process less painful.

This can benefit the user but the main benefit is that you as a developer can improve the quality of your applications by making it easier for yourself to test critical processes.