# ListTemplate
The List template is an extension of the [Generic template](https://github.com/sleeyax/FamePHP/wiki/Generic-template). It's a list of rows where each row can contain a title, subtitle, button and image.

## Example
```php
// Load required components
require_once 'core/Bootstrap.php';
use Famephp\core;

require_once ROOTDIR . 'core/templates/ListTemplate.php';
require_once ROOTDIR . 'core/buttons/URLButton.php';
require_once ROOTDIR . 'core/buttons/ButtonList.php';
use Famephp\core\buttons\URLButton;
use Famephp\core\templates\ListTemplate;
use Famephp\core\buttons\ButtonList;

$user = new Core\User();
$message = new Core\Message($user->GetInfo()['id']);

if ($user->GetMessageText() == "listtemplate") {
    $message->Send(
        new ListTemplate(
            array(
                [
                    'title' => 'Pecan tree',
                    'subtitle' => 'Common tree',
                    'image' => 'https://i.imgur.com/QwUimsd.jpg',
                    'onclick' => new URLButton(null, 'https://en.wikipedia.org/wiki/Pecan'),
                    'buttons' => new ButtonList(
                        new URLButton('Buy', 'https://shop.arborday.org/product.aspx?zpid=897')
                    )
                ],
                [
                    'title' => 'Ash tree',
                    'subtitle' => 'A nice tree. Very nice',
                    'image' => 'https://i.imgur.com/7EZbzbM.jpg',
                    'onclick' => new URLButton(null, 'http://www.2020site.org/trees/ash.html')
                ]
            ),
            new URLButton('View more', 'http://tree-pictures.com/tree_types.html')
        )
    );
}
```
Most of the code here is the same as with the [GenericTemplate object](https://github.com/sleeyax/FamePHP/wiki/Generic-template). But now you can also specify a few '`buttons`' within a row. 

I also added a second parameter which can be any type of `Button`. This button will be displayed at the bottom of your template: <br>
![example result](https://i.imgur.com/KjksPr6.png)

## Example 2
You can supply a third parameter with some configuration options:
```php
...
new ListTemplate(
    array(...),
    new URLButton(...),
    ['top_element_style' => 'large']
)
...
```
`top_element_style` - compact (default) means it's just as compact as the other elements and large means that the first element will act like a 'header' for the other elements. See the results below: <br>
![example 2 large option](https://i.imgur.com/fBx6mwe.png) <br>
**Note**: this change is only visible on messenger mobile. The items will still be 'compact' when you view them on a PC.
