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
Read <a href="">Deploying a local development environment</a> if your bot is still in development. 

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
Still under the 'Webhooks' panel (`Products > messenger > settings`), a new option should've appeared after you've successfully setup tour webhook. Just select your page from the dropdown menu and click 'subscribe'.
<br><br>
<img src="https://i.imgur.com/oaHG441.png" alt="subscribe app to page">