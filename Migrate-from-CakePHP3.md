
First follow https://book.cakephp.org/4/en/appendices/4-0-upgrade-guide.html with these caveats
* avoid the `Update CakePHP Dependency` step, simply upgrade `bedita/webtools` in `composer.json`
* use https://github.com/bedita/app/blob/master/src/Application.php as reference for `Application.php` - a complete class review is probably needed
* replace `src/Shell/ConsoleShell.php` with `src/Command/ConsoleCommand.php` from https://github.com/bedita/app/blob/master/src/Command/ConsoleCommand.php

Next check this common scenarios

### PHP

* Controller callbacks with `Event` argument => use `EventInteface` like:  
  - `public function beforeFilter(EventInterface $event)` 
  - `public function afterFilter(EventInterface $event)`
* `$this->viewVars` is not accessible anymore 
   - in a Controller use `$included = $this->viewBuilder()->getVar('included');`
   - in a Helper use `$included = $this->getView()->getVars('included');`
* check visibility `const` class attributes  => e.g. use  `public const`
* check method argument types and return types => use type casting!
* `$this->log($e, 'warning');` where `$e` is an Exception replaced with `$this->log($e->getMessage(), 'warning');`
* from `$this->set('_serialize', ['result'])` to `$this->viewBuilder()->setOption('serialize', ['result'])`
* Twig extensions classes
  - extension class `MyTwigExtension extends AbstractExtension`
  - change from `\Twig_SimpleFilter` to `TwigFilter`
  - change from `\Twig_SimpleFunction` to `TwigFunction` 

### Twig

* where `{{ Form.unlockField('variable') }}` is used to avoid output errors use `{% do Form.unlockField('variable') %}` 
* replace `{% spaceless %} ... {% endspaceless %}` => `{% apply spaceless %} ... {% endapply %}`
* remove `.js/.css` suffix creating links with `Html` helper
  - from `{{ Html.script('script.js')|raw }}` to `{{ Html.script('script')|raw }}` 
  - from `{{ Html.css('style.css')|raw }}` to `{{ Html.css('style')|raw }}`
* `if` in `for` loop is deprecated - `{% for name in data if name != 'some' %}` use `if` inside loop
* use `{{ element('###', {}) }}` instead of `{% element '###' {} %}` 

