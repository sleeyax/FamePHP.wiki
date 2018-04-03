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

`Error!: SQLSTATE[HY000] [2002] No connection could be made because the target machine actively refused it.`<br>
You tried saving an asset to a database which does not exist OR there is no connection to that database. When this error occurs, FamePHP will most of the time still be able to send your message, although it won't be saved to your database for later use.

## Links
[https://www.sitepoint.com/mime-types-complete-list/](https://www.sitepoint.com/mime-types-complete-list/) <br>
[Code reference: Text object](https://sleeyax.github.io/FamePHP/classes/Famephp.core.attachments.Text.html)