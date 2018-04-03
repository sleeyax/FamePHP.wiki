# Text object
## Example
Sending text messages to your users is obviously one of the most important things your bot should be able to do. With famePHP this is very simple. Take a look at the example below:
```php
// Load required components
require_once 'core/Bootstrap.php'; // Bootstrap.php is a CORE COMPONENT
require_once ROOTDIR . 'core/attachments/Text.php'; // Text obj REFERENCE
use Famephp\core; // this namespace is a CORE COMPONENT
use Famephp\core\attachments\Text; // Text obj REFERENCE

// Read message & Send text message
$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);

if ($user->GetMessageText() == "hey")
{
    $message->Send(
        new Text("Hello, I hope you're having a great day!")
    );
}
```
![message](https://i.imgur.com/bIH8ySf.png)
## Full explanation
I hope this code is understandable, but let's still take a further look at it. 

So first you have to include some core components. See `CORE COMPONENT` in the comments. If you don't like the bootstrap file for some reason, you can also just include its contents in your WebHook file. 

Next you have to define the components you wish to use. You want to utilize the Text object, so you have to include a reference to it: see `REFERENCE` in the comments.

Then you create a `user` object and a `message` object. Each `message` needs to have a link to a fbuserid to know where to send a message to. So you can use `user`'s `GetInfo()` method to handle that.

By using `user`'s `GetMessageText()` method you can catch user messages (which are sent to your bot)

Sending a reply message is easy: just call the `send()` method and give it a `Text `object which contains your text message.

That's it!

## Example 2
At the moment the bot's reply is kinda dull. Let's try to let it reply with our name:
```php
$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);
$firstname = $user->GetInfo()['first_name'];

if ($user->GetMessageText() == "hey")
{
    $message->Send(
        new Text("Hello, $firstname! I hope you're having a great day :D")
    );
}
```
**Note**: notice this time I excluded the file references and namespaces. Go copy them from example 1 if you need them!<br>
![message 2](https://i.imgur.com/z12dVDG.png)

## Links
[Code reference: Audio object](https://sleeyax.github.io/FamePHP/classes/Famephp.core.attachments.Audio.html)