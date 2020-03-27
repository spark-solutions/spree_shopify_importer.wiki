## 1. Delivery profile
### 1.1 + zones 
The Shopify delivery profile should be considered both as a tax category and a shipping category from Spree. In Shopify, a zone belongs to the delivery profile, so zones' names and members are not unique.
In Spree, a zone is a separate object connected with rates (of tax and shipping) by category, though. Its name has to be unique. Imported zones' names consist of both the zone's name and the profile's name to specify for which delivery profile the zone works in Shopify. Of course, in Spree, it will be able to work for all tax and shipping categories for future orders, according to Spree logic.

[Configuring taxes doc](https://guides.spreecommerce.org/user/configuration/configuring_taxes.html)

[Shipments doc](https://guides.spreecommerce.org/user/shipments/)

### 1.2 + variant
In Shopify, there is a possibility to connect variants of the same product to different delivery profiles. Since in Spree delivery profile is considered both as a tax category and a shipping category, and the shipping category is connected only with the product (not with its variants), there is no possibility to connect variants of the same product to different shipping categories. During import, the delivery profile of the first variant of the product is used as a tax and shipping category for the product and all its variants.
That's why before import you should check Shopify settings and, if necessary, change it. Tip: If a variant is so different that it needs a different delivery profile than other variants of the same product,  create a new product with this variant.

[Shipping categories doc](https://guides.spreecommerce.org/user/shipments/shipping_categories.html)

## 2. Zones
### 2.1. + countries/ states
In Shopify, countries, and states can be zones' members together. In Spree, it's impossible, the type of zone (country/state) must be indicated.
It is assumed there are countries in your Spree app, if not, add them from seeds.

[Configuring geography](https://guides.spreecommerce.org/user/configuration/configuring_geography.html)

### 2.2. Rest of World
In Shopify, there is a zone called "Rest of World" that provides shipping to all countries and states not included in other zones of this delivery profile. Because of the tax rate issue and the zone's kind issue, during import to Spree, this zone is split into "Rest of World - Countries" (consists of all countries not included in other zones) and "Rest of World - States" (consists of all states this country not included in other zones). 
E.g. in Shopify there are zones:
1. France
3. Rest of World
In Spree, it will generate:
1. France - as country zone
2. Rest of World - Countries, consists of all countries in the world except France 
 
But if in Shopify there are zones:
1. France
2. New York
3. Rest of World
In Spree, it will generate:
1. France - as country zone
2. New York - as state zone
3. Rest of World - Countries, consists of all countries in the world except France and USA
4. Rest of World - States, consists of all USA states except New York
Moreover, because in Shopify, tax rates are connected to the country/state, but Shopify API doesn't expose tax for countries/states not included directly in any zones, after import, there is no tax rate for this zone in Spree.
 
### 2.3. + tax rates
In Shopify, tax rates are connected to the country/state. 
In Spree, tax rates are directly connected to the zone and indirectly (by the zone) to its members (country/state), though. As the effect, there could be just one tax rate for the scope: zone and tax category.

[Configuring taxes - tax rates](https://guides.spreecommerce.org/user/configuration/configuring_taxes.html#tax-rates)

To avoid the situation that countries with different tax rates belong to one zone (what would be impossible to reflect in Spree), after import, each country and state is a separate zone. As the effect, imported zones' names consist of the zone’s name, the country or state name, the delivery profile name.

## 3. Other settings 

### 3.1. tax overrides
Currently, Shopify API doesn't expose tax overrides, only the base taxes. 

### 3.2. conditions for shipping rates
In Shopify, there is the possibility to add conditions for shipping rates. There is no such possibility in Spree, so these settings are not imported. You can consider using different calculators for your shipping rates, though.

[Shipment calculators](https://guides.spreecommerce.org/user/shipments/calculators.html)

### 3.3. currency
Currency is saved in `Spree::Config[:currency]`. The app needs to be restarted to apply it. If it doesn't work after the restart you can set in manually in the admin panel
