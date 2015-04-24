The following external vital modules are also available. Feel free to edit this page to share your external vital module.

- [vital-over](https://github.com/osyo-manga/vital-over) A command line framework
- [vital-unlocker](https://github.com/osyo-manga/vital-unlocker) A library for helping to store/restore configurations
- [vital-ArgumentParser](https://github.com/lambdalisue/vital-ArgumentParser) An enhanced argument (option) parser
- [vital-System-Cache-Unified](https://github.com/lambdalisue/vital-System-Cache-Unified) An unified cache system
- [vital-VCS-Git](https://github.com/lambdalisue/vital-VCS-Git) A Git manipulation library
- [vital-reunions](https://github.com/osyo-manga/vital-reunions) Async processing frame work
- [underscore.vim](https://github.com/haya14busa/underscore.vim) A vim script library provides a whole mess of useful functional programming helpers
- [vital-string-interpolation](https://github.com/haya14busa/vital-string-interpolation) String interpolation library

## How to use external vital module

Install an external vital module (e.g. `vital-ArgumentParser`), using neobundle.vim or other vim plugin managers is strongly recommended.

```vim
NeoBundle 'lambdalisue/vital-ArgumentParser'
```

Then execute `Vitalize` as usual like:

```vim
:Vitalize --name=your_plugin_name . +ArgumentParser
```