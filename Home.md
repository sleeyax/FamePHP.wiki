![famephp logo](https://i.imgur.com/YJZ6t9O.png)

<p>Welcome to the FamePHP wiki!<br>
FamePHP is a portable PHP framework for developing bots for facebook messenger. Why portable? Well, you can just delete stuff you don't use. <br>

Never going to send Audio files to your users? -> just delete Audio.php class file. <br>
Don't have a database? -> don't configure or use it. <br>
Hate that horrible generic template? -> just delete the class file. <br>
Of course you can always re-add classes afterwards and it will still work.

FamePHP strives to be user friendly. Writing code for sending text will be similar to writing code for sending images. To put that to practice, take a look at these examples:
```php
$message->Send(
    new Text("hello world!")
);
```
```php
$message->Send(
    new Image("https://i.imgur.com/CuVQGg3.jpg")
);
```
Got it? Reading trough the examples on the right (from top to bottom) will help you with understanding this framework's logic. If you're looking for a code overview, click the link to the code reference under `documentation`. Or, if you're superman, just download the source code and figure everything out on your own.