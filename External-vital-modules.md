The following external vital modules are also available. Feel free to edit this page to share your external vital module.

- [daisuzu/vital-smtp](https://github.com/daisuzu/vital-smtp) SMTP library using Python smtplib via `+if_python`
- [haya14busa/underscore.vim](https://github.com/haya14busa/underscore.vim) Provides a whole mess of useful functional programming helpers
- [haya14busa/vital-power-assert](https://github.com/haya14busa/vital-power-assert) Provides descriptive assertion messages with assertion function or :command
- [haya14busa/vital-string-interpolation](https://github.com/haya14busa/vital-string-interpolation) String interpolation library
- [lambdalisue/vital-ArgumentParser](https://github.com/lambdalisue/vital-ArgumentParser) An enhanced argument (option) parser
- [lambdalisue/vital-Whisky](https://github.com/lambdalisue/vital-Whisky) External vital module collection
- [lambdalisue/vital-Rx](https://github.com/lambdalisue/vital-Rx) ReactiveX written in pure Vim script
- [mityu/vital-vim9context](https://github.com/mityu/vital-vim9context) Check if code is written in legacy Vim script or Vim9 script.
- [osyo-manga/vital-over](https://github.com/osyo-manga/vital-over) A command line framework
- [osyo-manga/vital-reunions](https://github.com/osyo-manga/vital-reunions) Async processing frame work
- [osyo-manga/vital-unlocker](https://github.com/osyo-manga/vital-unlocker) A library for helping to store/restore configurations
- [rhysd/vital-color-echo](https://github.com/rhysd/vital-color-echo) A library to echo ANSI colored text
- [syngan/vital-regdict](https://github.com/syngan/vital-regdict) A dictionary manipulation library by regex of key names
- [tsuyoshicho/vital-codec](https://github.com/tsuyoshicho/vital-codec) vital module for Encode/Decode logics

## How to use external vital module

Install an external vital module (e.g. `vital-ArgumentParser`), using neobundle.vim or other vim plugin managers is strongly recommended.

```vim
NeoBundle 'lambdalisue/vital-ArgumentParser'
```

Then execute `Vitalize` as usual like:

```vim
:Vitalize --name=your_plugin_name . +ArgumentParser
```

## How to create external vital module

If you want to create some vital modules, you can create it easily.
This instruction describes some steps you have to do to create modules.

### Create module directory structure

All modules have common directory structure as below:

```
+- autoload/
|    +- vital/
|         +- __{name}__/
+- doc/
```

`{name}` is the same as the argument of `:Vitalize --name={name}`.

### Place module dependant files

You have to place some files.
For example, A `Foo` module has:

```
+- autoload/
|    +- vital/
|         +- __{name}__/
|              Foo.vim
+- doc/
|    +- vital/
|         +- Foo.txt
```

These files are:

* autoload/vital/\_\_{name}\_\_/Foo.vim

    This file has any functions you want to export as you like.
    All functions must be script local, vital loader will export all alphabetical prefixed functions and won't export all `_` prefixed functions.

* doc/vital/Foo.txt

    This is a normal vim's help file.

### Pre-defined functions

There are pre-defined functions for vital loader.
These functions tells module's meta data.

* s:\_vital\_loaded(V) abort

    This called once when vital is loaded.
    You can setup some variables for other modules, or any initializations.

    The parameter `V` is constructed vital loader.
    You can import other vital modules via this variable.

    The return value will be ignored.

* s:\_vital\_depends() abort

    This tells dependencies, will be used when `:Vitalize`.

    The return value is a dictionary or a list.

* s:\_vital\_created(module) abort

    If you create instance-based module, this function is really useful.
    This is the (fake) constructor for each module instance.
    This called only once when instance is created.

    When you want to export constant values, you can setup values in this function.

    The parameter `module` is a new instance.

    The return value will be ignored.

### Rules

TBD

### Best practice

TBD
