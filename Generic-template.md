# GenericTemplate
Facebook templates are constructable messenger-specific GUI's to interact with your users.

## Example 1
Because templates can be very complex or plain simple, the GenericTemplate object expects an array of specifications rather than normal parameters:
```php
// Read message & Send text message
$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);

if ($user->GetMessageText() == "generictemplate")
{
   $message->Send(
       new GenericTemplate(
           [
               'title' => 'Coins',
               'subtitle' => 'What are coins?',
               'image' => 'https://i.imgur.com/Hfo9X3V.jpg',
           ]
       )
   );
}
```
![coin example](https://i.imgur.com/SRmgINS.png)
<br>
Generic template objects also support nested arrays:
```php
new GenericTemplate(
   array(
       [
           'title' => 'Coins',
           'subtitle' => 'What are coins?',
           'image' => 'https://i.imgur.com/Hfo9X3V.jpg',
       ],
       [
           'title' => 'Dollars',
           'subtitle' => 'What are dollars?',
           'image' => 'https://i.imgur.com/uG787PN.jpg',
       ]
   )
)
```
Facebook will automatically convert them into a smooth, scroll-able view: <br>
![example nested arrays](https://i.imgur.com/0tfemlF.gif)

## Example 2
By default, the template itself won't do anything. You have to specify what happens when the message receives a click event. You can do this by specifying '`onclick`'. The value of this pair must be a `Button` object.
```php
// Load required components
require_once 'core/Bootstrap.php';
use Famephp\core;

require_once ROOTDIR . 'core/templates/GenericTemplate.php';
require_once ROOTDIR . 'core/buttons/URLButton.php';
use Famephp\core\templates\GenericTemplate;
use Famephp\core\buttons\URLButton;

$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);

if ($user->GetMessageText() == "generictemplate")
{
   $message->Send(
       new GenericTemplate(
           [
               'title' => 'Coins',
               'subtitle' => 'What are coins?',
               'image' => 'https://i.imgur.com/Hfo9X3V.jpg',
               'onclick' => new URLButton(null, 'https://en.wikipedia.org/wiki/Coin')
           ]
       )
   );
}
```
In this example I used the `URLButton` object to open a wikipedia page when clicked. Notice that I didn't specify a title for the button. This is because we don't need to display a title: the button is just acting as a link.

## Example 3
Generic templates can be extended with extra buttons.
```php
// Load required components
require_once 'core/Bootstrap.php';
use Famephp\core;

require_once ROOTDIR . 'core/templates/GenericTemplate.php';
require_once ROOTDIR . 'core/buttons/URLButton.php';
require_once ROOTDIR . 'core/buttons/ButtonList.php';
use Famephp\core\templates\GenericTemplate;
use Famephp\core\buttons\URLButton;
use Famephp\core\buttons\ButtonList;

$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);

if ($user->GetMessageText() == "generictemplate")
{
   $message->Send(
       new GenericTemplate(
           [
               'title' => 'Coins',
               'subtitle' => 'What are coins?',
               'image' => 'https://i.imgur.com/Hfo9X3V.jpg',
               'onclick' => new URLButton(null, 'https://en.wikipedia.org/wiki/Coin'),
               'buttons' => new ButtonList(
                   new URLButton('Liberty Head V', 'http://cointrackers.com/coins/988/1913-liberty-head-v-nickel/'),
                   new URLButton('Gaudens Double Eagle', 'http://cointrackers.com/coins/14440/1927-d-st-gaudens-double-eagle/')
               )
           ]
       )
   );
}
```
This is the result: <br>
![full example with buttons](https://i.imgur.com/1OMKXCw.png) <br>
These buttons can be any type of `Button` objects. So, allowing users to share your message becomes easy:
```php
...
'buttons' => new ButtonList(
    new URLButton('Liberty Head V', 'http://cointrackers.com/coins/988/1913-liberty-head-v-nickel/'),
    new ShareButton()
)
...
```
At this point you don't even need to add anything else: Facebook will add sharing functionality to your content:
When your user clicks on the 'Share' button, a pop-up will show: <br>
![template share button onclick](https://i.imgur.com/fd0J2tp.png)
<br>

## Configuration options
Normally, templates as a whole can be shared on messenger. This behavior can be altered. There are 2 specific 'settings' for Generic Templates: <br>
`sharable `- whether or not the template is sharable (default = true) by a long press event <br>
`image_aspect_ratio`  - image aspect ratio. Must be 'horizontal' (default) or 'square'.

### Example
Let's say you want to hide the share button. It's just as easy as adding a second parameter to your object:
```php
...
new GenericTemplate(
    [...],
    [
        'sharable' => false
    ]
)
...
```
This time, when someone longpresses your template, the 'share' button will be hidden. <br>
**Note**: URLs (using URLButtons) and other external parts of your template are still sharable.

## Links
[Code reference: generic templates](https://sleeyax.github.io/FamePHP/classes/Famephp.core.templates.GenericTemplate.html)