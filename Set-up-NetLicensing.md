To access the NetLicensing Management Console you will need a NetLicensing vendor account. If you do not have one already, [signup here](https://ui.netlicensing.io/#/register).

After you've logged in to [NetLicensing Management Console](https://ui.netlicensing.io) you'll need to create your _Product_ configuration.

## Configure Product

To create new Products open [products page](https://ui.netlicensing.io/#/products) and click on _"Add new product"_

![](https://user-images.githubusercontent.com/1361258/63632557-c6619000-c640-11e9-82ed-52ffa459986a.png)

Fill product's fields and click on _"Create"_ button

![](https://user-images.githubusercontent.com/1361258/63632548-c497cc80-c640-11e9-8665-b523284fdaae.png)

Enable _"Auto-create customer"_ which is allowing new customer creation upon first validation

![](https://user-images.githubusercontent.com/1361258/63632556-c6619000-c640-11e9-9584-9e6f76220963.png)

Note the generated _Product Number_, which will be used during the validation

![](https://user-images.githubusercontent.com/1361258/63632554-c5c8f980-c640-11e9-8224-e13afcdacb9f.png)

## Configure Licensing Module

On the product page click _"Add module"_ and chose one of the available [Licensing Models](https://netlicensing.io/licensing-models/).
Here you can also create License Model specific packages (refer to the screenshot below as example).

_Note: we recommend to create at least one _default_ free package, which will be added upon first validation and customer creation._

![](https://user-images.githubusercontent.com/1361258/63632553-c5c8f980-c640-11e9-8181-787f5d2fd94b.png)

Note the generated Module Number, which will be used during the validation

## Generate API Key

_Warning: As you need to perform validation requests from the customer's WordPress instance, the secure API Key authentication is recommended._

Open ["Settings"](https://ui.netlicensing.io/#/settings) page and _"Add API key"_ with the Role _"Licensee"_

![](https://user-images.githubusercontent.com/1361258/63632558-c6619000-c640-11e9-88d5-a31c522e9fb6.png)

Note the generated API Key Number, which will be used during the validation

## Summary

With the above step-by-step instruction, you've created a NetLicensing configuration for your WordPress plugin/theme.

Please note the following information:
* Product Number
* Module Number
* API Key

## Next Steps

Refer to the plugin/theme configuration instructions at [[Integrate PluginPass]].