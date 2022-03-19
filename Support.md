# Support

## Magento Version
This module currently supports the _Magento Open Source_ and _Adobe Commerce_ release lines `2.3` and `2.4`.

## Hyvä Themes
* [Hyvä Themes][hyva] are supported provided the Luma Checkout Fallback is used
* [Hyvä Checkout][hyvacheckout] is **_NOT_** supported

## Other Modules
* Any module that utilises the standard Magento 2 layout system are, in theory, compatible
* Any module that modifies the standard route `/checkout` will not be compatible

> Any modules that use the layout handle `checkout_index_index.xml`, or add mixins to JavaScript files used throughout the checkout may require modifications to be made fully compatible. See [Case Studies][casestudies] and [Best Practices][bestpractices] for more information or examples on specific things to be cautious of.

[hyva]:https://hyva.io
[hyvacheckout]:https://hyva.io/hyva-checkout.html
[casestudies]:#casestudies
[bestpractices]:#bestpractices