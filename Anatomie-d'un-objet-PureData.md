# Anatomie d'un objet PureData

## inclusion de headers
Le code source d'un objet PureData commence par inclure les *header* dont on a besoin dans le programme : 
```C
#include <m_pd.h> // puredata header
```

on peut aussi inclure d'autres *header* si nécéssaire :
```C
#include <math.h> // cos...
```

## Données membres d'un objet

Les données membres d'une instance d'objet sont stockées dans une `struct`.

Exemple de structure d'objet : 

```C
typedef struct t_pa_dummy
{
    // pd object - Attention doit toujours se trouver en première place dans la structure
    t_object    m_obj;
    
    int         m_variable;
    t_outlet*   m_out_bang;  // pointeur sur t_outlet
    t_outlet*   m_out_float;
    t_outlet*   m_out_sym;
} t_pa_dummy;
```

## Cycle de vie d'un external

### fonction _main/setup_

```C
extern void setup_pa0x2edummy(void)
{
    t_class* c = class_new(gensym("pa.dummy"),
                           (t_newmethod)pa_dummy_new, (t_method)pa_dummy_free,
                           sizeof(t_pa_dummy), CLASS_DEFAULT, A_GIMME, 0);
    if(c)
    {
        class_addmethod(c, (t_method)pa_dummy_bang,     gensym("bang"),     0);
        class_addmethod(c, (t_method)pa_dummy_float,    gensym("float"),    A_FLOAT, 0);
        class_addmethod(c, (t_method)pa_dummy_list,     gensym("list"),     A_GIMME, 0);
        class_addmethod(c, (t_method)pa_dummy_anything, gensym("anything"), A_GIMME, 0);
    }
    
    pa_dummy_class = c;
}
```

La fonction _setup/main_ n'est appelée qu'une seule fois par PureData.

> NB: La fonction _setup_ est la seule qui *doit* être précédée par le mot-clef `extern` pour pouvoir être appelée de l'extérieur, les autres fonctions peuvent être précédées du mot-clef `static` pour indiquer qu'elles sont uniquement locales au fichier.


> NB: Comme vous pouvez le voire dans l'exemple plus haut, la fonction setup a une syntaxe précise, elle doit porter le prefixe _setup__ suivi du nom de l'objet (ici pa.dummy) (le caractère *.* doit être écrit en hexadecimal (*0x2e*) et le caractère *~* doit être écrit en toutes lettres)

Cette fonction sert à initialiser la `class` de l'objet par l'intermédiaire de la fonction `class_new` qui prend comme paramètres : 
 - le nom de l'objet (tel qu'il doit être tapé dans Pd) sous la forme d'un `t_symbol` ex: `gensym("pa.dummy")`.
 - l'adresse de la fonction à appeler lors de la création d'une instance de la classe (voire fonction _new_)
 - l'adresse de la fonction à appeler lors de la destruction d'une instance de la classe (voire fonction _free_)
 - la taille en byte de la structure de l'objet que l'on obtient grâce à l'operateur `sizeof`.
 - le type d'objet à créer (en général `CLASS_DEFAULT`).
 - un ou plusieurs types d'arguments que l'utilisateur devra taper à la suite du nom de l'objet lors de son instanciation dans un patch.
   - `A_GIMME` : signifie un liste variable d'argument non typés.
   - `A_FLOAT` : signifie que l'objet attend un nombre flottant comme premier argument.
   - `A_DEFFLOAT` : signifie que l'objet attend un nombre flottant comme premier argument mais que cet argument est optionnel.
   - `A_SYMBOL` : signifie que l'objet attend un symbol comme premier argument.
   - `A_DEFSYM` : signifie que l'objet attend un symbol comme premier argument, mais que cet argument est optionnel.
 - toujours inclure `0` comme dernier paramètre à la fonction pour indiquer à Pd que c'est le dernier paramètre de cette fonction.

La fonction `class_new` retourne un pointeur sur `t_class` qu'on stocke ensuite globalement.

la fonction _setup_ est aussi l'endroit où indiquer à Pd les methodes supportées par l'objet par l'intermédiaire de la fonction `class_addmethod`. Cette fonction prend comme paramètres:
 - le pointeur sur la `t_class`nouvellement allouée.
 - l'adresse d'une fonction à appeler pour ce type de message.
 - le type de message sous la forme d'un `t_symbol` ex: `gensym("float")`.
 - un ou plusieurs types d'arguments que l'utilisateur devra taper à la suite du message envoyé à l'objet.
   - `A_GIMME` : une liste variable d'`atom`.
   - `A_FLOAT` : un nombre flottant.
   - `A_DEFFLOAT` : un nombre flottant optionnel.
   - `A_SYMBOL` : un symbol.
   - `A_DEFSYM` : un symbol optionnel.
 - toujours inclure `0` comme dernier paramètre à la fonction pour indiquer à Pd que c'est le dernier paramètre de cette fonction.

### fonction _new_

### fonction _free_

## DSP


### fonction _dsp_prepare_

### fonction _dsp_perform_