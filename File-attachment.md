### Example 
In example 1 of the [audio object](https://github.com/sleeyax/FamePHP/wiki/Audio-attachment), the audio file will be uploaded to facebook upon each request. Luckily facebook has a great API which allows you to upload a file once and retrieve it later as many times as you want. The file will be stored on facebook's servers.
<br>
**Note: This example requires access to a database! Don't forget to update your config file accordingly.**
```php
// Load required components
require_once 'core/Bootstrap.php';
require_once ROOTDIR . 'core/attachments/File.php';
use Famephp\core;
use Famephp\core\attachments\File;

// Read message & Send text message
$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);

if ($user->GetMessageText() == "upload file")
{
    $message->Send(
        new File("https://urlcu.be/groceries.txt", "groceries", true)
    );
}
```
The only thing we have to do now is give the attachment a name and set the '`reusable`' boolean to `true`.
Now we can send the attachment again, without re-uploading it:
```php
if ($user->GetMessageText() == "get file")
{
    $message->Send(
        new File($message->GetAsset("groceries"))
    );
}
```
As you can see in the screenshot below, the attachment_id got added to your database:
![database](https://i.imgur.com/Na7T9hG.png)

And the user is able to retrieve the files:<br>
![file message](https://i.imgur.com/EmxPb7m.png)

If you want to learn how you can upload a file without also sending it to the user, read more about that at the [images section](https://github.com/sleeyax/FamePHP/wiki/Image-attachment/)

## Debugging errors
`(#100) Upload attachment failure` <br>
Make sure the file exists AND it's not empty.

`Error!: SQLSTATE[HY000] [2002] No connection could be made because the target machine actively refused it.`<br>
You tried saving an asset to a database which does not exist OR there is no connection to that database. When this error occurs, FamePHP will still send your message to its recipient, although it won't be saved to your database for later use.

## Links
[Code reference: File object](https://sleeyax.github.io/FamePHP/classes/Famephp.core.attachments.File.html)<br>
[Image attachment page: upload file w/o sending it to user](https://github.com/sleeyax/FamePHP/wiki/Image-attachment/)
