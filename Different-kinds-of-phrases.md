Phrases
=======

# NP, AP, AdvP...
For most of the phrase types, you can just use _create_phrase(**name**, **head**, **morphology**={})_ which creates a new phrase based on the **name** parameter and `grammar.json`. For example if _name="NP"_, a noun phrase is created. **Head** is the desired word in lemmatized form. And the optional parameter **morphology** can be used to force certain morphological features. such as plural or a certain case.

# Adposition phrases
_create_adposition_phrase(**adposition**, **np**)_ selects automatically the correct phrase type (preposition or postposition phrase) based on the given adposition. The **np** parameter defines the noun phrase used with the given adposition

For example:

    np = create_phrase("NP", "kissa")
    pp = create_adposition_phrase("ilman", np)
    print pp.to_string()
    >>> ilman kissaa

To add the newly created adposition phrase to a verb phrase, use _add_advlp_to_vp(**vp**, **advlp**)_. Where **advlp** is the adposition phrase.

create_copula_phrase(predicative_case="Nom")



create_verb_pharse(head)