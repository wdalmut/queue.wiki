Typically i prefer encapsulation over extensions but if you want to pass around the `QueueInterface` in your application maybe extensions is more interesting

```php
use Corley\Queue\QueueInterface;
class MyService
{
    public function __construct(QueueInterface $queue) { }
    /** ... */
}

class QueueProxy extends Queue
```