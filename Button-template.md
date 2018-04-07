# ButtonTemplate
The Button template is one of the simplest templates. It just sends some text and then a stack of buttons. Don't confuse it with [QuickReply buttons](https://github.com/sleeyax/FamePHP/wiki/Quick-replies) though: it looks and works different.

## Example
```php
// Load required components
require_once 'core/Bootstrap.php';
use Famephp\core;

require_once ROOTDIR . 'core/templates/ButtonTemplate.php';
require_once ROOTDIR . 'core/buttons/URLButton.php';
require_once ROOTDIR . 'core/buttons/ButtonList.php';
use Famephp\core\buttons\URLButton;
use Famephp\core\templates\ButtonTemplate;
use Famephp\core\buttons\ButtonList;

$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);

if ($user->GetMessageText() == "buttontemplate")
{
   $message->Send(
       new ButtonTemplate(
           'Which color do you prefer?',
           new ButtonList(
               new URLButton('pink', 'https://en.wikipedia.org/wiki/Pink'),
               new URLButton('blue', 'https://en.wikipedia.org/wiki/Blue')
           )
       )
   );
}
```
![buton template example](https://i.imgur.com/XMFMPIL.png) <br>
In this example, when a user clicks on one of the buttons, a built-in webview will open the wikipedia link.