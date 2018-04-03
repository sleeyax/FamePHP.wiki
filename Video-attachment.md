# Video object
This is the final example for attachments. The basics should've been covered in [previous sections](https://github.com/sleeyax/FamePHP/wiki/Text-attachment).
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
There are a few new methods used in this example:<br>
`MarkSeen()` - mark a message as 'seen'<br>
`IsTyping()` - toggle 'is typing a message' animation (on or off)<br>

Here's how it looks (sorry for the black boxes on the sides): <br>
![video attachment example](https://i.imgur.com/i0o70Lr.gif)
