---
title: "4.3 Python - Monty Hall"
description: "Découvre le problème de Monty Hall et simule des centaines de milliers de parties, en Python puis avec NumPy, pour trouver la meilleure stratégie."
show_toc: true
---

## Introduction

Est-ce que tu as entendu parler du problème du Monty Hall, parfois appelé **paradoxe** du Monty Hall ? Ben justement on va en parler 🤓

![](images/statistique-expliquee-a-mon-chat-monty-hall.jpg)

## Objectifs

- ✅ Comprendre le problème du Monty Hall
- ✅ Coder les scénarios du Monty Hall avec Numpy

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "4.2 Python - OOP"](https://simplonco.github.io/data-4-2-python-oop/)

## Le "paradoxe" de Monty Hall

<!-- Image inaccessible lors de la conversion : https://media.graytvinc.com/images/810*455/mon+tyhall.jpg -->

Nous sommes en 1963. Maurice Halprin, dit Monty Hall, est un acteur, chanteur et journaliste sportif canadien. Il a également été présentateur de plusieurs jeux télévisés aux États-Unis, dont un qui avait pour titre **Let's Make a Deal** de 1963 à 1986.

L'énoncé du jeu est simple, mais son résultat nous parait contre-intuitif, comme un certain nombre de choses en statistique (du fait de nos biais cognitifs notamment).

![](images/trois-portes.jpg)

Voici l'énoncé résumé par [Wikipédia](https://fr.wikipedia.org/wiki/Probl%C3%A8me_de_Monty_Hall#%C3%89nonc%C3%A9) :

" Le jeu oppose un présentateur à un candidat (le joueur). Ce joueur est placé devant trois portes fermées. Derrière l'une d'elles se trouve une voiture et derrière chacune des deux autres se trouve une chèvre. Il doit tout d'abord désigner une porte. Puis le présentateur doit ouvrir une porte qui n'est ni celle choisie par le candidat, ni celle cachant la voiture (le présentateur sait quelle est la bonne porte dès le début). Le candidat a alors le droit d'ouvrir la porte qu'il a choisie initialement, ou d'ouvrir la troisième porte. "

Les questions qui se posent au candidat sont :

1. Que doit-il faire ?
2. Quelles sont ses chances de gagner la voiture en agissant au mieux ?

Et toi, qu'aurais-tu fait ? Quel est le meilleur choix à faire ?

**The Monty Hall Problem \| Brooklyn Nine-Nine**

[https://www.youtube.com/watch?v=AD6eJlbFa2I](https://www.youtube.com/watch?v=AD6eJlbFa2I)
{:.alert-info}

**Marilyn versus Monty Hall \| Bayes 4**

[https://www.youtube.com/watch?v=VEWgOMPkXg0](https://www.youtube.com/watch?v=VEWgOMPkXg0)
{:.alert-info}

**Coup de foudre avec Monty Hall - La statistique expliquée à mon chat**

[https://www.youtube.com/watch?v=K-kUUg4gs1c](https://www.youtube.com/watch?v=K-kUUg4gs1c)
{:.alert-info}

## Challenge

Code le Monty Hall avec Python, et ensuite avec Numpy.

<!-- Image inaccessible lors de la conversion : https://pics.me.me/1-import-numpy-1-import-numpy-as-np-there-is-31232276.png -->

Pour savoir quel choix faire, nous allons tout simplement créer un programme qui va simuler des parties du Monty Hall, des centaines de milliers de parties.

Comme je suis sympa je t'ai filé le code de la simulation avec Python. Ton travail va être de réaliser les missions contenues dans le notebook ci-après : [4.3 Python - Monty Hall](https://colab.research.google.com/github/simplonco/data-4-3-python-monty-hall/blob/main/challenge.ipynb)

Tu trouveras aussi tous les exercices du notebook ci-dessous. Les consignes sont en anglais.

**Below is an example of an implementation of the Monty Hall game using native Python. It contains no comments.**

### Mission 1

After reviewing the code below, add both **unilinear** and **multilinear** comments to explain how it works to another developer.

```python
import matplotlib.pyplot as plt
from random import choice

def play_one_game(strategy):
  doors = ['A', 'B', 'C']
  correct_door = choice(doors)
  first_choice = choice(doors)
  doors.remove(first_choice)

  while True:
    hint_door = choice(doors)
    if hint_door != correct_door:
      doors.remove(hint_door)
      break

  if strategy.lower() == "change":
      second_choice = choice(doors)
  elif strategy.lower() == "keep":
      second_choice = first_choice
  else:
      raise ValueError("Strategy not recognized!")

  return second_choice == correct_door


def play_many_games(strategy, nb_turns):
    return list(1 if play_one_game(strategy) else 0 for i in range(nb_turns))


plot = plt.bar([1, 2],
               [sum(play_many_games("change", 10000)), sum(play_many_games("keep", 10000))],
               tick_label=["Change", "Keep"])
```

### Mission 2

To make sure you understood the code, in a new cell, change up the code in mission 1 to add a third bar, corresponding to a new strategy called **Alternate**.

A player following it will alternate **randomly** between "Change" and "Keep".

### Mission 3

Now, re-code the Monty Hall game using NumPy. **Do not use Python lists, the built-in `random` module, or any for or while loops in the code**. NumPy contains all the mechanisms you need to achieve the same result.

Finally, combine the 2 functions, `play_one_game` and `play_many_games`. In other words, **your NumPy program should now contain only one function**. Obviously, **the visual should be the same as in mission 2**.

```python
import numpy as np
```

### Critères de réussite

* Toutes les missions sont réalisées et testées
* Chaque mission contient des commentaires pour qu'on comprenne la démarche

---

[Voir la solution](solution){:.alert-info}
