# Quick replies
Quick replies are basically buttons with a little more markup. They are mostly used for quick responses to a question.

## TextQuickReplyButton
```php
// Load required components
require_once 'core/Bootstrap.php';
require_once ROOTDIR . 'core/visuals/QuickReply.php';
require_once ROOTDIR . 'core/buttons/quickReplies/TextQuickReplyButton.php';
require_once ROOTDIR . 'core/buttons/ButtonList.php';
require_once ROOTDIR . 'core/attachments/Text.php';
use Famephp\core;
use Famephp\core\buttons\ButtonList;
use Famephp\core\buttons\QuickReplies\TextQuickReplyButton;
use Famephp\core\visuals\QuickReply;
use Famephp\core\attachments\Text;

// Read message & Send text message
$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);

if ($user->GetMessageText() == "quickreply")
{
   $message->Send(
       new QuickReply(
           new Text("What's your favorite color?"),
           new ButtonList(
               new TextQuickReplyButton("Red", "btn-red", "https://i.imgur.com/L8n9abb.png"),
               new TextQuickReplyButton("Blue", "btn-blue", "https://i.imgur.com/Lo9gU4x.png")
           )
       )
   );
}
```
There are a few new things here. Before your bot actually shows the quick reply buttons, it has to send a message first. This 'message' can be any `Attachment `object. When this first message has been sent, the quick reply buttons will follow. Facebook only accepts an array of quick reply buttons as value, even when you only want to send one quick reply button. To make sure you don't forget this, I included the `ButtonList `class. This class will automatically convert your buttons (one or many) to the right serializable format.

**sidenote**: it used to be possible to pass a ButtonList class OR just an array as second parameter. Currently the second method has been removed for debugging reasons, but will probably be added again in future releases.

![quick reply choices](https://i.imgur.com/ZnPSb2r.png)

The TextQuickReplyButton consists of a title, payload and (optional) image URL. The meaning of this 'payload' will become clear with this piece of code:
```php
if ($user->GetMessagePayload() == "btn-blue") {
    $message->Send(new Text("Blue is my favorite color too! :P"));
}
```
Still don't know what's going on? When the user clicks on a quick reply button, a custom payload message will be sent back. You can catch this payload with `GetMessagePayload()` to verify which button has been pressed.
![quick reply buttons payload clicked](https://i.imgur.com/maVZKlo.png)<br>
When the user chooses red, there won't be a reply (in this example).

## LocationQuickReplyButton
Note that `LocationQuickReplyButton()` doesn't require any parameters.
```php
if ($user->GetMessageText() == "quickreply")
{
   $message->Send(
       new QuickReply(new Text("Send me your location: "),
           new ButtonList(
               new LocationQuickReplyButton()
           )
       )
   );
}
```
![location quick reply button](https://i.imgur.com/WDKmbRc.png)<br>
Use `GetMessagePayload()` from previous section to obtain longitude and latitude values:<br>
![location json result ](https://i.imgur.com/z7Dzrl2.png)<br>

## EmailQuickReplyButton, PhoneQuickReplyButton
Same concept as with `LocationQuickReplyButton`: the object accepts no parameters and values are returned as `payload`.<br>
`EmailQuickReplyButton` - let a user send his/her email address to your bot. <br>
`PhoneQuickReplyButton` - guess what? this lets your user send his/her phone number to your bot. <br>