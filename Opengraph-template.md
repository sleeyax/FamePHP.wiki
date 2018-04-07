# OpenGraphTemplate
Facebook currently only supports sharing songs using this class.

## Example
```php
// Load required components
require_once 'core/Bootstrap.php';
use Famephp\core;

require_once ROOTDIR . 'core/templates/OpenGraphTemplate.php';
require_once ROOTDIR . 'core/buttons/URLButton.php';
require_once ROOTDIR . 'core/buttons/ButtonList.php';
use Famephp\core\buttons\URLButton;
use Famephp\core\templates\OpenGraphTemplate;
use Famephp\core\buttons\ButtonList;

$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);

if ($user->GetMessageText() == "opengraphtemplate") {
    $message->Send(
        new OpenGraphTemplate(
            'https://open.spotify.com/track/7GhIk7Il098yCjg4BQjzvb',
            new ButtonList(
                new URLButton('Listen', 'https://open.spotify.com/track/7GhIk7Il098yCjg4BQjzvb'),
                new URLButton('More info', 'https://nl.wikipedia.org/wiki/Rick_Astley')
            )
        )
    );
}
```
The first parameter is just a link to a public song and the second parameter is a `ButtonList` with a few `URLButtons`.
![opengraph template example](https://i.imgur.com/SvaMPm5.png)