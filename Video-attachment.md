# Video object
## Example
```php
// Load required components
require_once 'core/Bootstrap.php';
require_once ROOTDIR . 'core/attachments/Video.php';
use Famephp\core;
use Famephp\core\attachments\Video;

// Read message & Send text message
$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);

if ($user->GetMessageText() == "video")
{
    $message->MarkSeen();
    $message->IsTyping('on');
    $message->Send(
        new Video("D:\\Videos\\youtube\\rickroll.mp4;video/mp4")
    );
    $message->IsTyping('off');
}
```
