To be able to follow this guide, make sure you have a developer account. Read <a href="https://github.com/sleeyax/FamePHP/wiki/Creating-a-developer-account">Creating a developer account</a> if that's not the case.
<br>
You also need at least one Facebook page to be able to send and retrieve messages. If you don't have a page yet, <a href="https://www.facebook.com/pages/create.php" target="_blank">click here to create one</a>
<br><br>

## Create an app
Go to <a href="https://developers.facebook.com/">developers.facebook.com</a> and click `My Apps > Add a New app` at the top right of the page.
<br><br>
<img src="https://i.imgur.com/lyaHXT1.png" alt="creating an app" width="237" height="203">
<img src="https://i.imgur.com/v9vckaR.png" alt="creating an app step 2" width="566" height="181">
<br><br>
Choose a name for your app and enter a contact email. Then proceed by clicking 'Create App ID'. 
You should be redirected to your app's dashboard. 

## Add products 
Go to the dashboard. On the 'Add a product' section, make sure to select `Messenger` and `Webhooks`. You can also select `Analytics` if you like to keep track of usage stats.
<br><br>
<img src="https://i.imgur.com/SE1X4dA.png" alt="adding products">
<br><br>

## Generate a page access token
Again, if you don't have a Facebook page yet, <a href="https://www.facebook.com/pages/create.php" target="_blank">click here to create one</a>.
<br>
Select `Messenger > Settings` under your products section on the left. Scroll down until you see the 'Token Generation' panel. Select your page from the drop-down menu and wait for your token to appear.
<br>
**This token is your 'page_access_token', which you need to place in your config file, which is by default located at: `FamePHP/api/Config.php`**
<br><br>
<img src="https://i.imgur.com/M2p5U7S.png" alt="token generation">

## Webhook setup
Right under 'Token Generation' should be the webhook panel. Click on 'Setup Webhooks'. 
### CallBack URL
This has to be a link to your webhook (`index.php` by default) on your webserver. 
<br>
For example: `https://myawesomenonexistingwebsite/famephp/index.php`
<br>
Read <a href="https://github.com/sleeyax/FamePHP/wiki/Deploying-a-local-development-environment">Deploying a local development environment</a> if your bot is still in development. 

### Verify token
This is a string Facebook will echo back to your webhook when communicating with it for the first time. You can choose whatever you want, but I recommended to use something complicated. 
<br>
**Place this string in your config file, under the name 'verification_token'.**

### Subscription Fields
These fields are like the 'permissions' of your app. A basic app should have at least: `messages, message_deliveries, messaging_postbacks, messaging_optins` selected. See <a href="https://developers.facebook.com/docs/messenger-platform/reference/webhook-events/" target="_blank">Facebook's documentation</a> for more info.
<br><br>
<img src="https://i.imgur.com/EhFZ5vo.png" alt="webhook setup">
<br><br>

## Subscribe your app to a page
Facebook needs to know you want to use your page as a messenger bot.
Still under the 'Webhooks' panel (`Products > messenger > settings`), a new option should've appeared. Just select your page from the dropdown menu and click 'subscribe'.
<br><br>
<img src="https://i.imgur.com/oaHG441.png" alt="subscribe app to page">

## Final step
Finally, everything should be setup. The last thing left to do is to test your bot. Just create a simple application and send a message to your page. If the bot responds, you're done. If not, you might want to review the steps above or <a href="https://developers.facebook.com/docs/messenger-platform/getting-started/app-setup" target="_blank">read Facebook's setup steps</a>.
<br>
<br>
For example, with this code in `index.php`:
```php
<?php
// Load required components
require_once 'core/Bootstrap.php';
use Famephp\core\User;
use Famephp\core\Message;

// Specify modules we want to use
require_once ROOTDIR . 'core/attachments/Text.php';
use Famephp\core\attachments\Text;

// Read message & Send response
$user = new User();
$message = new Message($user->GetInfo(true)['id']);

if ($user->GetMessageText() == "test")
{
    $message->Send(
        new Text('Congratulations! This bot has been setup correctly :D')
    );
}
?>
```
...the bot should be able to respond:
<br>
<br>
<img src="https://i.imgur.com/R7pLfsg.png" alt="bot response">

## Re-setup
When you shut down your computer and come back to play with your bot again, luckily you don't need to do all the steps above again. Just click on `Webhooks` under the `products` section within your app's development page. From there click `Edit subscription`. Now just re-enter your callback URL and verify token (verification_token) and you should be good to go.
![re-setup](https://i.imgur.com/CTz4a4w.png)