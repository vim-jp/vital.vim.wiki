The following external vital modules are also available. Feel free to edit this page to share your external vital module.

- [osyo-manga/vital-over](https://github.com/osyo-manga/vital-over) A command line framework
- [osyo-manga/vital-unlocker](https://github.com/osyo-manga/vital-unlocker) A library for helping to store/restore configurations
- [lambdalisue/vital-ArgumentParser](https://github.com/lambdalisue/vital-ArgumentParser) An enhanced argument (option) parser
- [lambdalisue/vital-VCS-Git](https://github.com/lambdalisue/vital-VCS-Git) A Git manipulation library
- [lambdalisue/vital-Web-API-GitHub](https://github.com/lambdalisue/vital-Web-API-GitHub) A GitHub API v3 manipulation library
- [osyo-manga/vital-reunions](https://github.com/osyo-manga/vital-reunions) Async processing frame work
- [haya14busa/underscore.vim](https://github.com/haya14busa/underscore.vim) Provide a whole mess of useful functional programming helpers
- [haya14busa/vital-string-interpolation](https://github.com/haya14busa/vital-string-interpolation) String interpolation library
- [haya14busa/vital-power-assert](https://github.com/haya14busa/vital-power-assert) Provides descriptive assertion messages with assertion function or :command

## How to use external vital module

Install an external vital module (e.g. `vital-ArgumentParser`), using neobundle.vim or other vim plugin managers is strongly recommended.

```vim
NeoBundle 'lambdalisue/vital-ArgumentParser'
```

Then execute `Vitalize` as usual like:

```vim
:Vitalize --name=your_plugin_name . +ArgumentParser
```