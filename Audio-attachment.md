## Audio object
### Example
In this example an audio file (stored on my computer) will be sent to the user. Notice the comma '`;`', used to seperate file location and mimetype.
```php
// Load required components
require_once 'core/Bootstrap.php';
require_once ROOTDIR . 'core/attachments/Audio.php';
use Famephp\core;
use Famephp\core\attachments\Audio;

// Read message & Send text message
$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);
$firstname = $user->GetInfo()['first_name'];

if ($user->GetMessageText() == "audio")
{
    $message->Send(
        new Audio("D:\Music\sounds\inception_sound_effect.mp3;audio/mpeg")
    );
}

```
Result: <br>
![audio example](https://i.imgur.com/ph1feN3.png)

## Error debugging
`$response data doesn't contain an attachment_id!` <br>
This means you didn't specify a proper mimetype OR the link to your (local) file is incorrect.

## Links
[Code reference: Audio object](https://sleeyax.github.io/FamePHP/classes/Famephp.core.attachments.Audio.html)<br>
[File attachment page: learn to upload a file once and use it again w/o having to re-upload it again](https://github.com/sleeyax/FamePHP/wiki/File-attachment)