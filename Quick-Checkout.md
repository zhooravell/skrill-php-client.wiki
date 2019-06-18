Skrill Quick Checkout is a secure hosted payment page, where you can redirect customers from your
website to make a payment through Skrill. Quick Checkout provides customers with access to a range
of payment methods, based on their location and your account and integration settings. 

Integration to Quick Checkout is simple and requires collecting customer payment information on
your website in a standard HTML form and submitting this to Skrill. Quick Checkout then collects the
customer payment details needed to complete the payment, and sends these details to the relevant
bank or alternative payment provider for authorisation.

After the payment is complete, the customer is returned to your website and you receive a real-time
notification of the payment, which includes details of the transaction.

## Skrill transaction flow
1. When the customer is ready to pay for goods or services on your website, they select the
Skrill payment option on your website.
2. You request a session identifier (SID) by passing customer and transaction details (for
example: amount, currency and language) to Quick Checkout.
3. Skrill returns the generated SID.
4. Using a light box or iframe you redirect the customer to Quick Checkout and include the
session identifier in the redirect URL. Skrill displays the Quick Checkout page.
Skrill Quick Checkout Integration Guide 7.9
© Skrill 2018 2-2
5. The customer enters their payment information, plus any other details requested, and
confirms the transaction.
6. Skrill requests authorisation for the payment from the customer’s bank, third party provider
or card issuer.
7. The bank/provider approves or rejects the transaction.
8. Skrill displays the Quick Checkout confirmation page, containing the transaction result.
9. Skrill provides you with an asynchronous notification, sent to your status URL or IPN (instant
Payment Notification), confirming the transaction details and status

## Example
### Prepare sale request
```php
<?php

use Money\Money;
use Money\Currency;
use GuzzleHttp\Client;
use Skrill\SkrillClient;
use Skrill\ValueObject\Email;
use Skrill\Request\SaleRequest;
use Skrill\ValueObject\Password;
use Skrill\ValueObject\TransactionID;
use Skrill\Factory\RedirectUrlFactory;

$httpClient = new Client();
$email = new Email('...');
$password = new Password('...');

$client = new SkrillClient($httpClient, $email, $password);
$transactionID = new TransactionID('...');
$money = new Money(1, new Currency('USD'));
$request = new SaleRequest($transactionID, $this->parser->parse('10.5', 'EUR'));
$sid = $client->prepareSale($request);
$redirectURL = RedirectUrlFactory::fromSid($sid);

var_dump($redirectURL); // redirect user to this url.
```
### Skrill Signature checker
When the payment process is complete Skrill sends the details of the transaction to the _status_url_ page you provided in your payment request. This is done with a standard HTTP POST. The Skrill server continues to post the status until a response of HTTP OK (200) is received from your server or the number of posts exceeds **10**.
```php
<?php

use Skrill\ValueObject\MerchantID;
use Skrill\ValueObject\SecretWord;
use Money\Currencies\ISOCurrencies;
use Money\Parser\DecimalMoneyParser;
use Skrill\ValueObject\TransactionID;
use Money\Formatter\DecimalMoneyFormatter;
use Skrill\Signature\MD5SignatureCalculator;

$parser = new DecimalMoneyParser(new ISOCurrencies());
$formatter = new DecimalMoneyFormatter(new ISOCurrencies());

$transactionID = new TransactionID($_POST['transaction_id']);
$secretWord = new SecretWord('...');
$merchantID = new MerchantID('...');
$amount = $parser->parse($_POST['mb_amount'], $_POST['mb_currency']);

$calculator = new MD5SignatureCalculator($secretWord, $merchantId, $formatter);
$sign = $calculator->calculate($transactionId, $amount, $status);

if ($sign != $_POST['md5sig']) {
    throw new \Exception();
}

```
[Source](https://www.skrill.com/fileadmin/content/pdf/Skrill_Quick_Checkout_Guide.pdf)