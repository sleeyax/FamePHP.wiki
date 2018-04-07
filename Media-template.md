# MediaTemplate
Send image, GIF or video with an optional button.

## Example
The Media Template looks simple but is a bit different in terms of usage. 
```php
// Load required components
require_once 'core/Bootstrap.php';
use Famephp\core;

require_once ROOTDIR . 'core/templates/MediaTemplate.php';
require_once ROOTDIR . 'core/buttons/URLButton.php';
require_once ROOTDIR . 'core/buttons/ButtonList.php';
use Famephp\core\buttons\URLButton;
use Famephp\core\templates\MediaTemplate;
use Famephp\core\buttons\ButtonList;

$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);

if ($user->GetMessageText() == "mediatemplate") {
    $message->Send(
        new MediaTemplate(
            $message->GetAsset('dog'),
            new ButtonList(
                new URLButton('Ahw cute!', 'https://dogpack.com/tools/dog-name-generator')
            ),
            false
        )
    );
}
```
The `MediaTemplate` object accepts the following parameters: <br>
`$media` - this can be a saved asset (saved in database) OR a link to a video or image on Facebook.<br>
`$buttons` - a button to show at the bottom of your media. Make sure you wrap this in a `ButtonList`. Unlike the variable name suggests, **you can only have 1 button**.<br>
`$isVideo` - whether or not your media is a video (default = true). <br>
![example result](https://i.imgur.com/dUFnuiL.png)

## Error debugging
`Nothing happens, it's not working!` <br>
If you're using a video from Facebook as `$media`, make sure the privacy settings are set to public. Your link may look like this: `https://www.facebook.com/897712470326547/photos/a.1125999xxx164528.1073xx1829.897712xxxx0326547/15538xxxxxxx81381956/?type=3&theater` (link is editted with 'x' for privacy reasons) Otherwise, make sure the asset exists.