# Change WebHook file location
By default, index.php is used as the 'gate' for all requests. If you want to place this file in a different directory (other than the root), just change the `ROOTDIR` constant in Bootstrap.php to a relative path.

## Example
So for example let's say you placed the file in a directory named '`app`'. You just need to edit the code from `define('ROOTDIR', '');` to `define('ROOTDIR', '../');`.