Phrases
=======

# NP, AP, AdvP...
For most of the phrase types, you can just use _create_phrase(**name**, **head**, **morphology**={})_ which creates a new phrase based on the **name** parameter and [`grammar.json`](https://github.com/mikahama/syntaxmaker/blob/master/syntaxmaker/grammar.json). For example if _name="NP"_, a noun phrase is created. **Head** is the desired word in lemmatized form. And the optional parameter **morphology** can be used to force certain morphological features. such as plural or a certain case.

     from syntaxmaker.syntax_maker import *
     np1 = create_phrase("NP", "kissa", morphology={"PERS": "3", "NUM": "SG"}) #kissa
     np2 = create_phrase("NP", "kissa", morphology={"PERS": "3", "NUM": "PL"}) #kissat

# Adjective and adverb phrases

It is possible to create an adjective/adverb phrase also by running the following

    from syntaxmaker.syntax_maker import *
    ap = create_adjective_phrase("hieno", degree="Comp") #hienompi
    adv = create_adverb_phrase("yleinen", degree="Comp") #yleisempi

*degree* can be used to specify whether the adjective/adverb should be in comparative (*Comp*) or superlative (*Superl*).

# Adposition phrases

_create_adposition_phrase(**adposition**, **np**)_ selects automatically the correct phrase type (preposition or postposition phrase) based on the given adposition. The **np** parameter defines the noun phrase used with the given adposition

For example:

    np = create_phrase("NP", "kissa")
    pp = create_adposition_phrase("ilman", np)
    print(pp)
    >>> ilman kissaa

To add the newly created adposition phrase to a verb phrase, use _add_advlp_to_vp(**vp**, **advlp**)_. Where **advlp** is the adposition phrase.


# Copula
You need a special kind of verb phrase for copula. Currently, you can only form phrases that are type X is Y with the verb _olla_. I.e. not phrases like X has Y or there is X. _create_copula_phrase(**predicative_case**="Nom")_

    vp = create_copula_phrase()
    subject = create_phrase("NP", "koira", {u"PERS": "3", u"NUM": "SG"})
    predicative = create_phrase("NP", "eläin")
    vp.components["subject"] = subject
    vp.components["predicative"] = predicative
    print(vp)
    >> koira on eläin


# Verb phrases
Take a look at [Creating a sentence, the basics](https://github.com/DiscoveryGroup/syntaxmaker/wiki/Creating-a-sentence,-the-basics)
_create_verb_pharse(**head**)_

    vp = create_verb_pharse("uneksia")
    subject = create_phrase("NP", "rantaleijona", {u"PERS": "3", u"NUM": "PL"})
    dobject = create_phrase("NP", "aalto", {u"PERS": "3", u"NUM": "PL"})
    dobject.components["attribute"] = create_phrase("AP", "korkea")
    dobject.components["attribute"].components["attribute"] = create_phrase("AdvP", "erittäin")
    vp.components["subject"] = subject
    vp.components["dir_object"] = dobject
    print(vp)
    >> rantaleijonat uneksivat erittäin korkeista aalloista
