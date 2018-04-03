# Image object
## Example
At the [file attachment page](https://github.com/sleeyax/FamePHP/wiki/File-attachment) you saw how to upload a file and reuse it in the future. One 'problem' with this is that the file will also be sent to the user after the upload has completed. In some cases you might not want that. Here's a solution:

```php
// Load required components
require_once 'core/Bootstrap.php';
require_once ROOTDIR . 'core/attachments/Image.php';
use Famephp\core;
use Famephp\core\attachments\Image;

// Read message & Send text message
$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);

if ($user->GetMessageText() == "upload image")
{
    $message->UploadAsset(
        new Image("https://i.imgur.com/uY9IcC3.jpg", "dog", true)
    );
}
```
Instead of sending the message with `Send()`, you can just save it by using `UploadAsset()`.
Then, just retrieve the asset as usual:
```php
if ($user->GetMessageText() == "get image")
{
    $message->Send(
        new Image($message->GetAsset("dog"))
    );
}
```
This is what your user will see: <br>
![user point of view](https://i.imgur.com/LGQmjEu.png)

## Links
[Code reference: Image object](https://sleeyax.github.io/FamePHP/classes/Famephp.core.attachments.Image.html)