## Sommaire

- [inclusion de headers](#inclusion-de-headers)
- [données membres](#donn%C3%A9es-membres-dun-objet)
- [fonction main](#fonction-ext_main)
- [fonction new](#fonction-new)
- [Création d'inlet/outlet](#cr%C3%A9ation-dinletoutlet)
- [Récupération des arguments passés à un objet](#r%C3%A9cup%C3%A9ration-des-arguments-pass%C3%A9s-%C3%A0-un-objet)
- [fonction free](#fonction-free)
- [DSP](#dsp)
 - [fonction prepare](#fonction-dsp_prepare)
 - [fonction perform](#fonction-dsp_perform)
- [Utilisation d'une Clock](#utilisation-dune-clock)

## inclusion de headers
Le code source d'un objet Max commence par inclure les **header** dont on a besoin dans le programme :
```C
#include "c74_msp.h"
using namespace c74::max;
```

on peut aussi inclure d'autres **header** si nécéssaire, ex:
```C
#include <cmath> // cos...
```

## Données membres d'un objet

Les données membres d'une instance d'objet sont stockées dans une `struct`.

Exemple de structure d'objet :

```c
struct t_pa_dummy
{
    // simple max object - always placed in first in the object's struct
    t_object    m_obj;

    // replace t_object by t_pxobject for dsp objects
    //t_pxobject    m_obj;

    t_outlet*   m_out_bang;
    t_outlet*   m_out_int;
    t_outlet*   m_out_float;
    t_outlet*   m_out_sym;
};
```

> Les variables contenues dans la structure d'un objet ont une durée de vie égale à celle de l'objet.

## fonction `ext_main`

```C
void ext_main(void* r)
{
    this_class = class_new("pa.dummy", (method)pa_dummy_new, (method)pa_dummy_free,
                           sizeof(t_pa_dummy), 0, A_GIMME, 0);

    class_addmethod(this_class, (method)pa_dummy_assist,    "assist",   A_CANT,     0);

    class_addmethod(this_class, (method)pa_dummy_bang,      "bang",     0);
    class_addmethod(this_class, (method)pa_dummy_int,       "int",      A_LONG,     0);
    class_addmethod(this_class, (method)pa_dummy_float,     "float",    A_FLOAT,    0);
    class_addmethod(this_class, (method)pa_dummy_anything,  "anything", A_GIMME,    0);
    class_addmethod(this_class, (method)pa_dummy_list,      "list",     A_GIMME,    0);

    class_register(CLASS_BOX, this_class);
}
```

La fonction `ext_main` n'est appelée qu'une seule fois par Max.

Cette fonction sert à initialiser la `class` de l'objet par l'intermédiaire de la fonction `class_new` qui prend comme paramètres :
 - le nom de l'objet (tel qu'il doit être tapé dans Max) ex: `"pa.dummy"`.
 - l'adresse de la fonction à appeler lors de la création d'une instance de la classe (voire fonction `new`)
 - l'adresse de la fonction à appeler lors de la destruction d'une instance de la classe (voire fonction `free`)
 - la taille en byte de la structure de l'objet que l'on obtient grâce à l'operateur `sizeof`.
 - [deprecated] => passer 0.
 - un ou plusieurs types d'arguments que l'utilisateur devra taper à la suite du nom de l'objet lors de son instanciation dans un patch.
   - `A_GIMME` : signifie un liste variable d'argument non typés.
   - `A_LONG` : signifie que l'objet attend un nombre entier comme premier argument.
   - `A_DEFLONG` : signifie que l'objet attend un nombre entier comme premier argument mais que cet argument est optionnel.
   - `A_FLOAT` : signifie que l'objet attend un nombre flottant comme premier argument.
   - `A_DEFFLOAT` : signifie que l'objet attend un nombre flottant comme premier argument mais que cet argument est optionnel.
   - `A_SYM` : signifie que l'objet attend un symbol comme premier argument.
   - `A_DEFSYM` : signifie que l'objet attend un symbol comme premier argument, mais que cet argument est optionnel.
 - toujours passer `0` comme dernier paramètre à la fonction pour indiquer à Max que c'est le dernier paramètre de cette fonction.

La fonction `class_new` retourne un pointeur sur `t_class` qu'on stocke globalement.

---
la fonction `ext_main` est aussi l'endroit où indiquer à Max les methodes supportées par l'objet par l'intermédiaire de la fonction `class_addmethod`. Cette fonction prend comme paramètres:
 - le pointeur sur la `t_class`nouvellement allouée.
 - l'adresse d'une fonction à appeler pour ce type de message.
 - le type de message, ex: `"float"`.
 - un ou plusieurs types d'arguments que l'utilisateur devra taper à la suite du message envoyé à l'objet.
   - `A_GIMME` : une liste variable d'`atom`.
   - `A_LONG` : un nombre entier.
   - `A_DEFLONG` : un nombre entier optionnel.
   - `A_FLOAT` : un nombre flottant.
   - `A_DEFFLOAT` : un nombre flottant optionnel.
   - `A_SYM` : un symbol.
   - `A_DEFSYM` : un symbol optionnel.
 - toujours passer `0` comme dernier paramètre à la fonction pour indiquer à Max que c'est le dernier paramètre de cette fonction.


 La fonction `ext_main` est aussi l'endroit où on définit les `attributs` de l'objet.

 > Si l'objet developpé est de type signal il faut aussi faire appel à `class_dspinit(this_class);`

## fonction `new`

La fonction `new` est appelée à la création de chaque instance de classe, elle peut servir à :
- allouer de la mémoire pour l’objet (qui devra être libérée dans la fonction `free`).
- récupérer les arguments passés à l’objet.
- initialiser les variables par défaut de la structure de l'objet
- créer les inlets/outlets
- ...

La **signature** de la fonction `new` d'un objet dépend du type d'argument que l'on a spécifié à la fonction `class_new` dans la fonction `ext_main`:

|           Type          |   Signature de la fonction `new`    |
|-------------------------|-------------------------------------|
|`A_GIMME`                | `void* my_obj_new(t_symbol* name, long ac, t_atom* av)`|
|`A_LONG` / `A_DEFLONG`   | `void* my_obj_new(t_symbol* name, long arg1)`|
|`A_FLOAT` / `A_DEFFLOAT` | `void* my_obj_new(t_symbol* name, double arg1)`|
|`A_SYMBOL` / `A_DEFSYM`  | `void* my_obj_new(t_symbol* name, t_symbol* arg1)`|
|`A_SYMBOL, A_FLOAT`      | `void* my_obj_new(t_symbol* name, t_symbol* arg1, double arg2)`|
|...                      | ....                                |

## Création d'inlet/outlet

La création d'inlet/outlet se fait au sein de la fonction `new`.

> Par defaut, un objet Max a 1 inlet et 0 d'outlet.

Création d'inlet:
```C
x->m_in_bang = (t_inlet*)inlet_new((t_object*)x, "bang");  // inlet qui reçoit des msg de type "bang"
x->m_in_any  = (t_inlet*)inlet_new((t_object*)x, NULL);    // inlet générique de type control
```

Création d'outlet:
```C
x->m_out_sym    = (t_outlet*)outlet_new((t_object*)x, NULL);     // outlet qui enverra n'importe quel type de msg
x->m_out_float  = (t_outlet*)outlet_new((t_object*)x, "float");  // outlet qui enverra des msg de type "float"
x->m_out_int    = (t_outlet*)outlet_new((t_object*)x, "int");    // outlet qui enverra des msg de type "int"
x->m_out_bang   = (t_outlet*)outlet_new((t_object*)x, "bang");   // outlet qui enverra des msg de type "bang"
```

> Les inlets et outlets crées doivent être libérés dans la fonction `free` de l'objet.

## Récupération des arguments passés à un objet

La récupération des arguments passés à un objet se fait au sein de la fonction `new`.

Pour récupérer les arguments de type `A_GIMME` il faut itérer sur tous les arguments :
```C
static void* my_obj_new(t_my_object* x, t_symbol* name, int ac, t_atom* av)
{
    // ...

    post("number of arguments = %i", ac);

    for(int i=0; i < ac; ++i)
    {
        t_atom* atom_ptr = av+i;

        if(atom_gettype(atom_ptr) == A_LONG)
        {
            t_atom_long l = atom_getlong(atom_ptr);
            object_post((t_object*)x, "arg %i (long) = %l", i, l);
        }
        else if(atom_gettype(atom_ptr) == A_FLOAT)
        {
            t_atom_float f = atom_getfloat(atom_ptr);
            object_post((t_object*)x, "arg %i (float) = %f", i, f);
        }
        else if(atom_gettype(atom_ptr) == A_SYM)
        {
            t_symbol* s = atom_getsym(atom_ptr);
            object_post((t_object*)x, "arg %i (symbol) = %s", i, s->s_name);
        }
    }    

    // ...
}
```

## fonction `free`

La fonction `free` est appelée lors de la destruction de l’objet, elle sert a libérer la mémoire dynamiquement allouée par un objet, ex:
- les tableaux alloués dynamiquement (comme dans le cas du [[pa.delay2~](https://github.com/paccpp/MaxObjects/blob/master/source/projects/pa.delay2_tilde/pa.delay2_tilde.c#L153-L157)]).
- si l'objet est de type signal il faut faire appel à `dsp_free((t_pxobject*)x);`

> NB: On peut très bien ne rien avoir à faire dans cette fonction selon le type d’objet créé.

## DSP

Pour indiquer à Max que l'objet développé traite du signal, il faut ajouter la méthode `dsp64` dans la fonction `ext_main`:
```C
class_addmethod(the_object_class_ptr, (method)my_object_tilde_dsp_prepare,   "dsp64",    A_CANT,		0);
```

Création d'inlets signal:
```C
dsp_setup((t_pxobject*)x, 2); // crée 2 inlets signal
```
Création d'outlet signal:
```C
outlet_new(x, "signal");      // crée un outlet signal
```

## fonction `dsp_prepare`

La fonction `dsp64`, que l’on peut aussi nommer `prepare`, est appelée à chaque fois que le DSP démarre, elle sert donc à préparer le traitement qui qui va s’opérer dans la méthode `process/perform`. Son rôle est donc :
- d’initialiser/réinitialiser la mémoire dont on pourrait avoir besoin lors du traitement.
- indiquer la methode perform à appeler en la passant comme paramètre à la fonction `object_method_direct`.

exemple :
```C
void pa_starter_tilde_dsp_prepare(t_pa_starter_tilde* x,  t_object* dsp64, short* count,
                                  double samplerate, long maxvectorsize, long flags)
{
    // un changement de sampling rate provoquera l'arrêt et la reprise du DSP,
    // si notre traitement dépend du sampling rate, c'est par exemple ici qu'il est sûr de le récupérer.
    x->m_sr = sys_getsr();

    object_method_direct(void, (t_object*, t_object*, t_perfroutine64, long, void*),
                         dsp64, gensym("dsp_add64"), (t_object*)x,
                         (t_perfroutine64)pa_starter_tilde_perform, 0, NULL);
}
```
## fonction `dsp_perform`

La fonction `perform` est la fonction appelée à chaque **tick** DSP.
Par exemple, avec une taille de **IO vector size** de 512 samples - samples que Max reçoit de la carte son, traite, puis renvoie à la carte son - et une **block size** de 64 samples, la fonction perform de chaque objets sera appelée 8x pour chaque **IO vector size**.

```C
void pa_starter_tilde_perform64(t_pa_starter_tilde* x, t_object* dsp64,
                                double** ins, long numins, double** outs, long numouts,
                                long vectorsize, long flags, void* userparam)
{
    double* in1 = ins[0];
    double* in2 = ins[1];
    double* out = outs[0];

    // on crée une boucle pour itérer sur tous les samples :
    while(vectorsize--)
    {
        // on déréférence les pointeurs pour accéder aux valeurs (samples)
        // puis on incrémente tous les pointeurs,
        // pour qu'ils pointent sur l'adresse suivante à la prochaine itération:

        *out++ = *in1++ + *in2++;
    }
}
```

## Utilisation d'une Clock

Une clock permet de planifier l'execution future d'une fonction.

Ajouter un pointeur de `clock_t` dans la structure de l'objet :

```C++
struct t_clocker
{
    [...]

    t_clock*    m_clock;

    [...]
};
```

L'initialisation de la Clock se fait généralement au sein de la [fonction new](#fonction-new):

```C++
// passage de l'adresse de la fonction à appeler en paramètre
x->m_clock  = clock_new(x, (method)clocker_tick);
```

L'appel de la méthode `clock_fdelay` permet de planifier une nouvelle execution de la méthode passée à la création de la clock (ici `clocker_tick`) après un certain interval de temps spécifié en millisecondes.

```C++
clock_fdelay(x->m_clock, 1000.);
```

Quand la Clock n'est plus utilisée on la libère, généralement dans la [fonction free](#fonction-free):

```C++
freeobject(x->m_clock);
```