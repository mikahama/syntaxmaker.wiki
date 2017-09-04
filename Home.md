Syntax maker
============

The tool for generating Finnish.

# Requirements
1. This tool requires Omorfi, you can download the correct binary version from [http://mikakalevi.com/omorfi](http://mikakalevi.com/omorfi)
2. HFST `pip install hfst` for more instructions, see my post about [HFST and Python](https://mikalikes.men/using-hfst-on-python/).

# Installing
You do `pip install syntaxmaker` to install this library.
After installing it, go to [Creating a sentence, the basics](https://github.com/DiscoveryGroup/syntaxmaker/wiki/Creating-a-sentence,-the-basics) for a quick start guide.

# libhfst.NotTransducerStreamException

> \>\>\> from syntaxmaker.syntax_maker import \*
>
> Traceback (most recent call last):¨
>   File "<stdin>", line 1, in <module>
>   File "syntaxmaker/syntax_maker.py", line 3, in <module>
>     from phrase import Phrase
>   File "syntaxmaker/phrase.py", line 2, in <module>
>     from head import Head
>   File "syntaxmaker/head.py", line 1, in <module>
>     import inflector
>   File "syntaxmaker/inflector.py", line 16, in <module>
>     input_stream = hfst.HfstInputStream(generation_set)
>   File "/home/mika/.local/lib/python2.7/site-packages/libhfst.py", line 4369, in __init__
>     this = _libhfst.new_HfstInputStream(*args)
> libhfst.NotTransducerStreamException

This error is produced if you don't have Omorfi binaries installed or Python doesn't have access rights to them. Make sure that `/usr/local/share/hfst/fi/` or `C:\omorfi\hfst\fi` exists and can be accessed.
