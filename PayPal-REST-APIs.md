



# Configuration

```
[
    // Can only be 'sandbox' Or 'live'. If empty or invalid, 'live' will be used.
    'mode'    => env('PAYPAL_MODE', 'sandbox'),
    'sandbox' => [
        'client_id'         => env('PAYPAL_SANDBOX_CLIENT_ID', ''),
        'client_secret'     => env('PAYPAL_SANDBOX_CLIENT_SECRET', ''),
        'app_id'            => 'APP-80W284485P519543T',
    ],
    'live' => [
        'client_id'         => env('PAYPAL_LIVE_CLIENT_ID', ''),
        'client_secret'     => env('PAYPAL_LIVE_CLIENT_SECRET', ''),
        'app_id'            => '',
    ],
    // Can only be 'Sale', 'Authorization' or 'Order'
    'payment_action' => env('PAYPAL_PAYMENT_ACTION', 'Sale'),
    'currency'       => env('PAYPAL_CURRENCY', 'USD'),
    // Change this accordingly for your application.
    'notify_url'     => env('PAYPAL_NOTIFY_URL', ''),
    // force gateway language  i.e. it_IT, es_ES, en_US ... (for express checkout only)
    'locale'         => env('PAYPAL_LOCALE', 'en_US'),
     // Validate SSL when creating api client.
    'validate_ssl'   => env('PAYPAL_VALIDATE_SSL', true),
]
```

# Usage

## Initialization

```
$client = new \pkg6\paypal\RestClient($config);
```

## Get Access Token

After setting the PayPal API configuration, you need to get access token before performing any API calls

```
$client->getAccessToken();
```

## Override Configuration

You can override PayPal API configuration by calling setApiCredentials method:

```
$config = [
    'mode'    => 'live',
    'live' => [
        'client_id'         => 'some-client-id',
        'client_secret'     => 'some-client-secret',
        'app_id'            => 'APP-80W284485P519543T',
    ],

    'payment_action' => 'Sale',
    'currency'       => 'USD',
    'notify_url'     => 'https://your-app.com/paypal/notify',
    'locale'         => 'en_US',
    'validate_ssl'   => true,
];

$client->setApiCredentials($config);
```

## Change Currency

By default the currency used is **USD**. You can either add the PAYPAL_CURRENCY environment variable in your **.env** file or you may call setCurrency method to set a different currency before calling any respective API methods:

```
$client->setCurrency('EUR');
```

# Helper Methods

This package contains a lot of helper methods to make setting up API calls a lot easier. Here are all the available helper methods for performing API calls.

## Subscription: Create Recurring Subscription (Daily)

```
$response = $client->addProduct('Demo Product', 'Demo Product', 'SERVICE', 'SOFTWARE')
->addPlanTrialPricing('DAY', 7)
->addDailyPlan('Demo Plan', 'Demo Plan', 1.50)
->setReturnAndCancelUrl('https://example.com/paypal-success', 'https://example.com/paypal-cancel')
->setupSubscription('John Doe', 'john@example.com', '2021-12-10');
```

## Subscription: Create Recurring Subscription (Weekly)

```
$response = $client->addProduct('Demo Product', 'Demo Product', 'SERVICE', 'SOFTWARE')
->addPlanTrialPricing('DAY', 7)
->addWeeklyPlan('Demo Plan', 'Demo Plan', 30)
->setReturnAndCancelUrl('https://example.com/paypal-success', 'https://example.com/paypal-cancel')
->setupSubscription('John Doe', 'john@example.com', '2021-12-10');
```

## Subscription: Create Recurring Subscription (Monthly)

```
$response = $client->addProduct('Demo Product', 'Demo Product', 'SERVICE', 'SOFTWARE')
->addPlanTrialPricing('DAY', 7)
->addMonthlyPlan('Demo Plan', 'Demo Plan', 100)
->setReturnAndCancelUrl('https://example.com/paypal-success', 'https://example.com/paypal-cancel')
->setupSubscription('John Doe', 'john@example.com', '2021-12-10');
```

## Subscription: Create Recurring Subscription (Annual)

```
$response = $client->addProduct('Demo Product', 'Demo Product', 'SERVICE', 'SOFTWARE')
->addPlanTrialPricing('DAY', 7)
->addAnnualPlan('Demo Plan', 'Demo Plan', 600)
->setReturnAndCancelUrl('https://example.com/paypal-success', 'https://example.com/paypal-cancel')
->setupSubscription('John Doe', 'john@example.com', '2021-12-10');
```

## Subscription: Create Recurring Subscription (Custom Intervals)

```
$response = $client->addProduct('Demo Product', 'Demo Product', 'SERVICE', 'SOFTWARE')
->addCustomPlan('Demo Plan', 'Demo Plan', 150, 'MONTH', 3)
->setReturnAndCancelUrl('https://example.com/paypal-success', 'https://example.com/paypal-cancel')
->setupSubscription('John Doe', 'john@example.com', '2021-12-10');
```

## Subscription: Create Subscription with Existing Product & Billing Plan

```
$response = $client->addProductById('PROD-XYAB12ABSB7868434')
->addBillingPlanById('P-5ML4271244454362WXNWU5NQ')
->setReturnAndCancelUrl('https://example.com/paypal-success', 'https://example.com/paypal-cancel')
->setupSubscription('John Doe', 'john@example.com', '2021-12-10');
```

## Subscription: Create Subscription with Setup Fee

```
$response = $client->addSetupFee(9.99)
->addProductById('PROD-XYAB12ABSB7868434')
->addBillingPlanById('P-5ML4271244454362WXNWU5NQ')
->setReturnAndCancelUrl('https://example.com/paypal-success', 'https://example.com/paypal-cancel')
->setupSubscription('John Doe', 'john@example.com', '2021-12-10');
```

## Subscription: Create Subscription with Shipping Address

```
$response = $client->addShippingAddress('John Doe', 'House no. 123', 'Street 456', 'Test Area', 'Test Area', 10001, 'US')
->addProductById('PROD-XYAB12ABSB7868434')
->addBillingPlanById('P-5ML4271244454362WXNWU5NQ')
->setReturnAndCancelUrl('https://example.com/paypal-success', 'https://example.com/paypal-cancel')
->setupSubscription('John Doe', 'john@example.com', '2021-12-10');
```

## Subscription: Create Subscription with Payment Failure Threshold

```
$response = $client->addPaymentFailureThreshold(5)
->addProductById('PROD-XYAB12ABSB7868434')
->addBillingPlanById('P-5ML4271244454362WXNWU5NQ')
->setReturnAndCancelUrl('https://example.com/paypal-success', 'https://example.com/paypal-cancel')
->setupSubscription('John Doe', 'john@example.com', '2021-12-10');
```

## Subscription: Create Subscription with Taxes

```
$response = $client->addTaxes(5)
->addProductById('PROD-XYAB12ABSB7868434')
->addBillingPlanById('P-5ML4271244454362WXNWU5NQ')
->setReturnAndCancelUrl('https://example.com/paypal-success', 'https://example.com/paypal-cancel')
->setupSubscription('John Doe', 'john@example.com', '2021-12-10');
```

## Billing Plans: Update Pricing Schemes

```
$response = $this->client->addBillingPlanById('P-5ML4271244454362WXNWU5NQ')
->addPricingScheme('DAY', 7, 0, true)
->addPricingScheme('MONTH', 1, 100)
->processBillingPlanPricingUpdates();
```

# Billing Plans

This package the following API endpoints for Billing Plans:

- Create Billing Plan.
- List Billing Plans.
- Show Billing Plan Details.
- Update Billing Plan.
- Activate Billing Plan.
- Deactivate Billing Plan.
- Update Billing Plan Pricing Scheme.

## Create Billing Plan

This implementation creates a billing plan that defines pricing and billing cycle details for subscriptions by implementing the following API:

https://developer.paypal.com/docs/api/subscriptions/v1/#plans_create

```
$data = json_decode("{
"product_id": "PROD-XXCD1234QWER65782",
"name": "Video Streaming Service Plan",
"description": "Video Streaming Service basic plan",
"status": "ACTIVE",
"billing_cycles": [
    {
    "frequency": {
        "interval_unit": "MONTH",
        "interval_count": 1
    },
    "tenure_type": "TRIAL",
    "sequence": 1,
    "total_cycles": 2,
    "pricing_scheme": {
        "fixed_price": {
        "value": "3",
        "currency_code": "USD"
        }
    }
    },
    {
    "frequency": {
        "interval_unit": "MONTH",
        "interval_count": 1
    },
    "tenure_type": "TRIAL",
    "sequence": 2,
    "total_cycles": 3,
    "pricing_scheme": {
        "fixed_price": {
        "value": "6",
        "currency_code": "USD"
        }
    }
    },
    {
    "frequency": {
        "interval_unit": "MONTH",
        "interval_count": 1
    },
    "tenure_type": "REGULAR",
    "sequence": 3,
    "total_cycles": 12,
    "pricing_scheme": {
        "fixed_price": {
        "value": "10",
        "currency_code": "USD"
        }
    }
    }
],
"payment_preferences": {
    "auto_bill_outstanding": true,
    "setup_fee": {
    "value": "10",
    "currency_code": "USD"
    },
    "setup_fee_failure_action": "CONTINUE",
    "payment_failure_threshold": 3
},
"taxes": {
    "percentage": "10",
    "inclusive": false
}
}", true);

$plan = $client->createPlan($data);
```

## List Billing Plans

This implementation lists billing plans by implementing the following API:

https://developer.paypal.com/docs/api/subscriptions/v1/#plans_list

```
$plans = $client->listPlans();
```

By default, the API returns a paginated response and only includes the first 20 results. However if you pass your own parameters, you can do writing the following:

```
$client = $client->setPageSize(30)->showTotals(true);
$plans = $client->setCurrentPage(1)->listPlans();
```

In the above snippet, we are returning the plans containing upto 30 items in each paginated response along with count details.

## Show Billing Plan Details

This implementation shows details for a billing plan by implementing the following API:

https://developer.paypal.com/docs/api/subscriptions/v1/#plans_get

```
$plan_id = 'P-7GL4271244454362WXNWU5NQ';

$plan = $client->showPlanDetails($plan_id);
```

## Update Billing Plan

This implementation updates details for a billing plan by implementing the following API:

https://developer.paypal.com/docs/api/subscriptions/v1/#plans_patch

```
$data = json_decode("[
{
    "op": "replace",
    "path": "/payment_preferences/payment_failure_threshold",
    "value": 7
}
]", true);

$plan_id = 'P-7GL4271244454362WXNWU5NQ';

$plan = $client->updatePlan($plan_id, $data);
```

## Activate Billing Plan

This implementation activates a billing plan by implementing the following API:

https://developer.paypal.com/docs/api/subscriptions/v1/#plans_activate

```
$plan_id = 'P-7GL4271244454362WXNWU5NQ';

$plan = $client->activatePlan($plan_id);
```

## Dectivate Billing Plan

This implementation deactivates a billing plan by implementing the following API:

https://developer.paypal.com/docs/api/subscriptions/v1/#plans_deactivate

```
$plan_id = 'P-7GL4271244454362WXNWU5NQ';

$plan = $client->deactivatePlan($plan_id);
```

## Update Billing Plan Pricing Scheme

This implementation updates pricing scheme for a billing plan by implementing the following API:

https://developer.paypal.com/docs/api/subscriptions/v1/#plans_update-pricing-schemes

```
$pricing = json_decode("{
"pricing_schemes": [
    {
    "billing_cycle_sequence": 2,
    "pricing_scheme": {
        "fixed_price": {
        "value": "50",
        "currency_code": "USD"
        }
    }
    }
]
}", true);

$plan_id = 'P-7GL4271244454362WXNWU5NQ';

$plan = $client->updatePlanPricing($plan_id, $pricing);
```

# Catalog Products

This package the following API endpoints for Catalog Products:

- Create Product.
- List Products.
- Show Product Details.
- Update Product.

## Create Product

This implementation creates a product using the following endpoint for PayPal Rest API:

```
$data =  json_decode("{
"name": "Video Streaming Service",
"description": "Video streaming service",
"type": "SERVICE",
"category": "SOFTWARE",
"image_url": "https://example.com/streaming.jpg",
"home_url": "https://example.com/home"
}", true);

$product = $client->setRequestHeader('PayPal-Request-Id', 'create-product-'.time())->createProduct($data);
```

## List Products

This implementation lists products by implementing the following endpoint for PayPal Rest API:

https://developer.paypal.com/docs/api/catalog-products/v1/#products_list

```
$plans = $client->listProducts();
```

By default, the API returns a paginated response and only includes the first 20 results. However if you pass your own parameters, you can do writing the following:

```
$client = $client->setPageSize(30)->showTotals(true);
$plans = $client->setCurrentPage(1)->listProducts();
```

In the above snippet, we are returning the products containing upto 30 items in each paginated response along with count details.

## Show Product Details

This implementation lists a product details using the following endpoint for PayPal Rest API:

https://developer.paypal.com/docs/api/catalog-products/v1/#products_get

```
$product_id = '72255d4849af8ed6e0df1173';

$product = $client->showProductDetails($product_id);
```

## Update Product

This implementation updates a product details using the following endpoint for PayPal Rest API:

https://developer.paypal.com/docs/api/catalog-products/v1/#products_patch

```
$data = json_decode("[
{
    "op": "replace",
    "path": "/description",
    "value": "Premium video streaming service"
}
]", true);

$product_id = '72255d4849af8ed6e0df1173';

$product = $client->updateProduct($product_id, $data);
```

# Disputes

This package the following API endpoints for Disputes:

- Acknowledge Returned Items.
- Show Dispute Details.
- Partially Update Dispute.
- List Disputes.

## Acknowledge Returned Item

This implementation creates an acknowledgement for the returned items by a customer by performing the following API call:

https://developer.paypal.com/docs/api/customer-disputes/v1/#disputes_acknowledge-return-item

```
$dispute_id = 'PP-D-27803';
$dispute_note = 'Items have been returned by the customer';
$acknowledgement_type = 'ITEM_RECEIVED';

$dispute = $client->acknowledgeItemReturned($dispute_id, $dispute_note, $acknowledgement_type);
```

## Show Dispute Details

This implementation gets details on a dispute by implementing the following API call:

https://developer.paypal.com/docs/api/customer-disputes/v1/#disputes_get

```
$dispute_id = 'PP-D-27803';

$dispute = $client->showDisputeDetails($dispute_id);
```

## Partially Update Dispute

This implementation performs a partial update on a dispute by implementing the following API call:

https://developer.paypal.com/docs/api/customer-disputes/v1/#disputes_patch

```
$data = json_decode("[
{
    "op": "add",
    "path": "/partner_actions/-",
    "value": {
    "id": "AMX-22345",
    "name": "ACCEPT_DISPUTE",
    "create_time": "2018-01-12T10:41:35.000Z",
    "status": "PENDING"
    }
}
]", true);

$dispute_id = 'PP-D-27803';

$dispute = $client->updateDispute($dispute_id, $data);
```

## List Disputes

This implementation gets details on all dispute by implementing the following API call:

https://developer.paypal.com/docs/api/customer-disputes/v1/#disputes_list

```
$disputes = $client->listDisputes();
```



# Thank Link

https://github.com/srmklive/laravel-paypal