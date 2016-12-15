## Sommaire

- [inclusion de headers](#inclusion-de-headers)
- [données membres](#donn%C3%A9es-membres-dun-objet)
- [fonction main](#fonction-mainsetup)
- [fonction new](#fonction-new)
- [Création d'inlet/outlet](#cr%C3%A9ation-dinletoutlet)
- [Récupération des arguments passés à un objet](#r%C3%A9cup%C3%A9ration-des-arguments-pass%C3%A9s-%C3%A0-un-objet)
- [fonction free](#fonction-free)
- [DSP](#dsp)
 - [fonction prepare](#fonction-dsp_prepare)
 - [fonction perform](#fonction-dsp_perform)
- [Utilisation d'une Clock](#utilisation-dune-clock)

## inclusion de headers
Le code source d'un objet PureData commence par inclure les **header** dont on a besoin dans le programme : 
```C
#include <m_pd.h> // puredata header
```

on peut aussi inclure d'autres **header** si nécéssaire :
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

> Les variables contenues dans la structure d'un objet ont une durée de vie égale à celle de l'objet.

## fonction `main/setup`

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

La fonction `setup/main` n'est appelée qu'une seule fois par PureData.

> NB: La fonction _setup_ est la seule qui **doit** être précédée par le mot-clef `extern` pour pouvoir être appelée de l'extérieur, les autres fonctions peuvent être précédées du mot-clef `static` pour indiquer qu'elles sont uniquement locales au fichier.


> NB: Comme vous pouvez le voire dans l'exemple plus haut, la fonction setup a une syntaxe précise, elle doit porter le prefixe _setup__ suivi du nom de l'objet (ici pa.dummy) (le caractère **.** doit être écrit en hexadecimal (**0x2e**) et le caractère **~** doit être écrit en toutes lettres)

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
 - toujours passer `0` comme dernier paramètre à la fonction pour indiquer à Pd que c'est le dernier paramètre de cette fonction.

La fonction `class_new` retourne un pointeur sur `t_class` qu'on stocke ensuite globalement.

---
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
 - toujours passer `0` comme dernier paramètre à la fonction pour indiquer à Pd que c'est le dernier paramètre de cette fonction.

## fonction `new`

La fonction `new` est appelée à la création de chaque instance de classe, elle peut servir à :
- allouer de la mémoire pour l’objet (qui devra être libérée dans la fonction `free`).
- récupérer les arguments passés à l’objet.
- initialiser les variables par défaut de la structure de l'objet
- créer les inlets/outlets
- ...

La **signature** de la fonction `new` d'un objet dépend du type d'argument que l'on a spécifié à la fonction `class_new` dans la fonction `setup`:

|           Type          |   Signature de la fonction `new`    |
|-------------------------|-------------------------------------|
|`A_GIMME`                | `static void* my_obj_new(t_symbol* name, int ac, t_atom* av)`|
|`A_FLOAT` / `A_DEFFLOAT` | `static void* my_obj_new(float arg1)`|
|`A_SYMBOL` / `A_DEFSYM`  | `static void* my_obj_new(t_symbol* arg1)`|
|`A_SYMBOL, A_FLOAT`      | `static void* my_obj_new(t_symbol* arg1, float arg2)`|
|...                      | ....                                |

## Création d'inlet/outlet

La création d'inlet/outlet se fait au sein de la fonction `new`.

> Par defaut, un objet Pd a 1 inlet et 0 d'outlet.

Création d'inlet:
```C
x->m_in2 = inlet_new((t_object*)x, &x->m_obj.ob_pd, 0, 0);   // inlet générique de type control
```
Création d'outlet:
```C
x->m_out_bang   = outlet_new((t_object*)x, gensym("bang"));  // outlet qui enverra des msg de type "bang"
x->m_out_float  = outlet_new((t_object*)x, gensym("float")); // outlet qui enverra des msg de type "float"
x->m_out_sym    = outlet_new((t_object*)x, NULL);            // outlet qui enverra n'importe quel type de msg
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
    
    for(int i=0; i < ac; i++)
    {
        if(av[i].a_type == A_FLOAT)
        {
            float flottant = av[i].a_w.w_float;
            post("arg %i (float) = %f", i, flottant);
        }
        else if(av[i].a_type == A_SYMBOL)
        {
            t_symbol* s = av[i].a_w.w_symbol;
            post("arg %i (symbol) = %s", i, s->s_name);
        }
    }

    // ...
}
```

## fonction `free`

La fonction `free` est appelée lors de la destruction de l’objet, elle sert a libérer la mémoire dynamiquement allouée par un objet, ex:
- les inlets/outlets
 - `inlet_free(t_inlet *)`
 - `outlet_free(t_outlet *)`
- des tableaux alloués dynamiquement (comme dans le cas du [[pa.delay2~](https://github.com/paccpp/PdObjects/blob/master/source/projects/pa.delay2_tilde/pa.delay2_tilde.c#L153-L157)]).

> NB: On peut très bien ne rien avoir à faire dans cette fonction selon le type d’objet créé.

## DSP

Pour indiquer à Pd que l'objet développé traite du signal, il faut ajouter la méthode `dsp` dans la fonction `setup`:
```C
class_addmethod(c, (t_method)pa_osc_tilde_dsp_prepare, gensym("dsp"), A_CANT);
```

Création d'un nouvel inlet signal:
```C
x->m_in2 = signalinlet_new((t_object *)x, 0);
```
Création d'outlet signal:
```C
x->m_out_1 = outlet_new((t_object *)x, &s_signal);
x->m_out_2 = outlet_new((t_object *)x, &s_signal);
```

## fonction `dsp_prepare`

La fonction `dsp`, que l’on peut aussi nommer `prepare`, est appelée à chaque fois que le DSP démarre, elle sert donc à préparer le traitement qui qui va s’opérer dans la méthode `process/perform`. Son rôle est donc :
- d’initialiser/réinitialiser la mémoire dont on pourrait avoir besoin lors du traitement.
- indiquer la fonction à appeler en la passant comme paramètre à la fonction `dsp_add` 
- passer des variables (sous forme de pointeurs) qui pourront être récupérés à l'intérieur de la méthode `perform`.

```C
static void pa_starter_tilde_dsp_prepare(t_pa_starter_tilde* x, t_signal **sp)
{
    // un changement de sampling rate provoquera l'arrêt et la reprise du DSP,
    // si notre traitement dépend du sampling rate, c'est par exemple ici qu'il est sûr de le récupérer.
    x->m_sr = sys_getsr();

    // - le premier argument est l'adresse de la méthode à appeler à chaque tick DSP
    // - le suivant est le nombre de paramètre qui suivent (ici on en a 5)
    dsp_add(pa_starter_tilde_perform, 5,
            x,              // le pointeur sur la structure de l'objet pour y avoir accès dans la fonction perform
            sp[0]->s_vec,   // inlet 0
            sp[1]->s_vec,   // inlet 1
            sp[2]->s_vec,   // outlet 0
            sp[0]->s_n);    // vectorsize
}
```
## fonction `dsp_perform`

La fonction `perform`` est la fonction appelée à chaque **tick** DSP.
Par exemple, avec une taille de **IO vector size** de 512 samples - samples que Pd reçoit de la carte son, traite, puis renvoie à la carte son - et une **block size** de 64 samples, la fonction perform de chaque objets sera appelée 8x pour chaque **IO vector size**.

```C
static t_int* pa_starter_tilde_perform(t_int* w)
{
    // on récupère les paramètres que l'on a passé à la fonction dsp_add dans la fonction dsp_prepare
    t_pa_starter_tilde* x = (t_pa_starter_tilde*)(w[1]); // on récupère le pointeur sur la struct de l'objet
    t_sample* in1 = (t_sample *)(w[2]);     // inlet 0
    t_sample* in2 = (t_sample *)(w[3]);     // inlet 1
    t_sample* out1 = (t_sample *)(w[4]);    // outlet 0
    int vectorsize = (int)(w[5]);           // vector size

    // on crée une boucle pour itérer sur tous les samples :
    while(vectorsize--)
    {
        // on déréférence les pointeurs pour accéder aux valeurs (samples)
        // puis on incrémente tous les pointeurs,
        // pour qu'ils pointent sur l'adresse suivante à la prochaine itération:

        *out1++ = *in1++ + *in2++;
    }

    return (w+6); // on retourne le pointeur qui suit celui correspondant au dernier paramètre.
}
```

## Utilisation d'une Clock

Une clock permet de planifier l'execution future d'une fonction.

Ajouter un pointeur de `clock_t` dans la structure de l'objet :

```C++
typedef struct _clocker
{
    [...]

    t_clock*    m_clock;

    [...]
} t_clocker;
```

L'initialisation de la Clock se fait généralement au sein de la [fonction new](#fonction-new):

```C++
// passage de l'adresse de la fonction à appeler en paramètre
x->m_clock  = clock_new(x, (t_method)clocker_tick);
```

L'appel de la méthode `clock_delay` permet de planifier une nouvelle execution de la méthode passée à la création de la clock (ici `clocker_tick`) après un interval de temps spécifié en millisecondes.

```C++
clock_delay(x->m_clock, 1000.);
```

Quand la Clock n'est plus utilisée on la libère, généralement dans la [fonction free](#fonction-free):

```C++
clock_free(x->m_clock);
```