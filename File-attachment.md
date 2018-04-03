### Example 
In example 1 of the [audio object](https://github.com/sleeyax/FamePHP/wiki/Image-attachment), the audio file will be uploaded to facebook for each request. Luckily facebook has an attachment API so you can upload the file once and retrieve it later as many times as you want. The file will be stored on facebook's servers.
<br>
**Note: This example requires access to a database! Don't forget to update your config file accordingly.**
```php

```
The only thing we have to do now is give the attachment a name and set the '`reusable`' boolean to `true`.
Now we can send the attachment again, without re-uploading it:
