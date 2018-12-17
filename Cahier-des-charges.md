Projet Compilateurs Cahier des Charges
===
###### tags: `compilateurs`

## Introduction

Le but de ce projet serait de continuer en utilisant le même langage (inspiré du C) que pour le labo 4 en ajoutant plus de fonctionnalités. 
Notre projet sera un interpréteur de notre langage exécuté en Python.

## Fonctionnalités supplémentaires
* String (" ")
* Concatenation de string (+)
* Conditions (if)
* Opérateurs de comparaison
* Booléens 
* Scopes de variables
* Fonctions (fun)
* Commentaires

### Gestion du scope des variables

La gestion est inspirée du Javascript : lorsqu'un bloc est déclaré, les variables du bloc parent sont accessibles mais si une variable avec le même nom est redéfinie, elle prend la place momentanément jusqu'à la fin de ce bloc et la variable parente reprend sa valeur avant l'entrée.

```c
a=10;
{
    print(a); // output : 10
    
    a = 12;
    print(a); // output : 12
}
print(a); // output: 10
```

Pour cela, nous utiliserons un tableau contenant des dictionnaires de variables, lors de l'entrée dans un bloc, un nouveau dictionnaire est push dans le tableau. Quand on veut accéder à une variable on la parcourt le tableau à l'envers pour chercher la variable dans le bloc le plus "petit".


```c
{
    a=10;
    myStr = "célien";
    if(a < 20)// -> true
    {
        a = 40;
        print(a); // output 40
        myStr = myStr + " le malin";
    }
    print(myStr); // output : célien
}
```


### Booleans

L'implémentation des booléens sera standard avec true et false comme dans la plupart des langages.
```c
a = true;
b = false;
```

### Comparaisons
Les opérateurs de comparaison retournent un booléen. Nous allons implémenter les opérateurs courants entre nombres et booléens. 
Les comparaisons sur strings ne seront en principe pas gérées.
```c
a = 10 < 20;  // a = true
b = 10 > 20;  // b = false
c = 10 == 20; // c = false
c1 = 10 != 20; // c1 = true
d = 10 >= 20; // d = false
e = 10 <= 20; // e = true

f = true && false; // f = false
g = true || false; // g = true


h = !(10 < 20) // h = false
```

### If
Grâce à nos implémentations précédentes des comparaisons et des booléens nous allons pouvoir implémenter les conditions. Nous n'avons pas prévu de base d'implémenter les Else / Else if. 
```c
if(10 < 20)
{
    print("10 is lower than 20");
}

if(!(true))
{
    //Nothing will be executed...
}
```

### Fonctions
Les fonctions devront commencer par le mot clé *fun* suivi du nom de la fonction et des paramètres ou non. La fonction doit avoir un return à la fin qui peut avoir une valeur ou simplement void (**return;**).

Les variables seront gérées comme détaillé dans le chapitre **Scope des variables**. 

L'appel des fonctions se fait comme en C (comme presque tout le reste).
```c
fun myFunction(param1, param2, ...)
{
    myVar = param1 + param2;
    return myVar;
}

fun myFunction2(param1)
{
    if(param1 < 10)
    {
        print("param is lower than 10");
    }
    
    return;
}

fun main()
{
    sum = myFunction(12,14);
    print(sum); // output : 26
    
    myFunction2(9); // output : param is lower than 10
}
```

### Strings
```c
a = "hello";
b = "world";
c = a + " " + b;
print(c) // output: hello world
```

### Commentaires
```c
// this is a one-line comment%

/*this
 is
 a
 multiline
 comment*/

```










