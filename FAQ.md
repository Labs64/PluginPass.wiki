## GDPR: How to update user consent

Plugin or theme developer is responsible to collect user's consent to process data using Labs64 NetLicensing services.
See more at https://wordpress.org/plugins/pluginpass-pro-plugintheme-licensing/ (Controller’s Responsibilities)
Without valid user's consent, NetLicensing validation call will be bypassed and plugin/theme instance won't be validated, therefore.

After collecting user's consent, the consent timestamp can be saved for further use in the database using the following code snippet:

```
$quard = new \PluginPass\Inc\Common\PluginPass_Guard($api_key, $product_number, $plugin_folder);
$quard->set_consent(true);

```

## Track plugin/theme usage

You can list all customers for a particular product by opening product details and clicking on customers link

![](https://user-images.githubusercontent.com/1361258/63632555-c6619000-c640-11e9-9e2f-641dc0dcb2ef.png)

[Customers](https://ui.netlicensing.io/#/customers) list view will be opened and filtered by the chosen product.

![](https://user-images.githubusercontent.com/1361258/63632549-c5306300-c640-11e9-8e89-a32568507166.png)

Here you can search and access single customers details, change status or even delete customer record.

## Manage customers' licenses

On the Customer detail page, you can review _Customer Name_ (WordPress instance name),  _Customer Number_ (WordPress URL) and available _Licenses_.
You can also access License details, change status or even delete license record.

![](https://user-images.githubusercontent.com/1361258/63632552-c5c8f980-c640-11e9-97e9-72068f0f27eb.png)

## Disable plugin on customer's WordPress instance

You can deactivate customer WordPress instance from being validated by opening the chosen Customer and change the status to _"Inactive"_.
Note: You plugin installed on the customer's WordPress instance might be still validated during the validity of TTL (Time-To-Live) attribute defined at [Settings](https://ui.netlicensing.io/#/settings) page on the _"General"_ tab.

![](https://user-images.githubusercontent.com/1361258/63632552-c5c8f980-c640-11e9-97e9-72068f0f27eb.png)