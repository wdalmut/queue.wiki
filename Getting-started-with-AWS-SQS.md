The AWS SDK for PHP provides two major release `v2` and `v3`. First of all you have to import different packages using composer

```json
{
  "require": {
    "aws/aws-sdk-php": "~2|~3",
    "corley/queue-sqs": "~1",
    "corley/queue": "~1"
  } 
}
```

With `corley/queue` at version `~1` you get the base queue library, using  `corley/queue-sqs` you have the SQS adapter and `aws/aws-sdk-php` you have to official AWS PHP SDK.

Now create your first queue connection

```php
// create the SQS client
$client = // create yourr AWS SqsClient instance {for v2 SqsClient::factory([...])};

// create the adapter layer
$sqs = new Corley\Queue\AWS\SQS($client);

// create the manager
$queue = new Corley\Queue\Queue("https://sqs.eu-west-1.amazonaws.com/your-account-id/your-queue-name", $sqs);
```

## Compose with Dependency Injection (Symfony example)

In your `services.yml` file just prepare all layers (for aws v3)

```yml
services:
  aws.credentials:
    class: Aws\Credentials\Credentials
    arguments: ["%aws_key%", "%aws_secret%"]

  aws.sqs.client:
    class: Aws\Sqs\SqsClient
    arguments:
      - {"credentials": "@aws.credentials", "region": "%aws_region%", "version": "latest"}

  app.queue_adapter:
    class: Corley\Queue\AWS\SQS
    arguments: 
      - "@aws.sqs.client"

  app.queue_example
    class: Corley\Queue\Queue
    arguments:
      - "%example_queue_uri%"
      - "@app.queue_adapter"
```