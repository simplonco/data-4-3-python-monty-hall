---
title: "4.3 Python - Monty Hall - Solution"
description: "Découvre le problème de Monty Hall et simule des centaines de milliers de parties, en Python puis avec NumPy, pour trouver la meilleure stratégie."
show_toc: true
parent: "4.3 Python - Monty Hall"
---

Voici une solution pour chaque mission du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-4-3-python-monty-hall/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ta simulation donne les mêmes proportions, elle est tout aussi valable !

## Mission 1

> After reviewing the code below, add both **unilinear** and **multilinear** comments to explain how it works to another developer.

Un commentaire **unilinéaire** tient sur une ligne et commence par `#`. Pour un commentaire **multilinéaire**, on peut enchaîner plusieurs lignes `#`, ou écrire une docstring entre triples guillemets `"""` juste sous la ligne `def` : elle documente la fonction et s'affiche avec `help(play_one_game)`.

```python
import matplotlib.pyplot as plt
from random import choice

def play_one_game(strategy):
  """Joue une partie de Monty Hall.

  strategy vaut "change" (le joueur change de porte) ou "keep" (il garde sa porte).
  Renvoie True si le joueur gagne la voiture, False sinon.
  """
  # Les 3 portes, et la porte qui cache la voiture, tirée au hasard
  doors = ['A', 'B', 'C']
  correct_door = choice(doors)

  # Le joueur choisit une porte au hasard. On la retire de la liste :
  # le présentateur ne pourra pas l'ouvrir.
  first_choice = choice(doors)
  doors.remove(first_choice)

  # Le présentateur ouvre une des 2 portes restantes, jamais celle de la voiture.
  # On tire une porte au hasard jusqu'à tomber sur une chèvre, puis on la retire.
  while True:
    hint_door = choice(doors)
    if hint_door != correct_door:
      doors.remove(hint_door)
      break

  # Il ne reste qu'une porte dans la liste : celle que le joueur peut choisir s'il change.
  if strategy.lower() == "change":
      second_choice = choice(doors)   # la seule porte restante
  elif strategy.lower() == "keep":
      second_choice = first_choice    # le joueur garde son premier choix
  else:
      raise ValueError("Strategy not recognized!")  # stratégie inconnue

  # True si le choix final est la porte de la voiture
  return second_choice == correct_door


def play_many_games(strategy, nb_turns):
    """Joue nb_turns parties avec la même stratégie.

    Renvoie une liste de 1 (partie gagnée) et de 0 (partie perdue) :
    sa somme donne le nombre de parties gagnées.
    """
    return list(1 if play_one_game(strategy) else 0 for i in range(nb_turns))


# Diagramme en barres : nombre de victoires sur 10 000 parties pour chaque stratégie
plot = plt.bar([1, 2],
               [sum(play_many_games("change", 10000)), sum(play_many_games("keep", 10000))],
               tick_label=["Change", "Keep"])
```

On obtient environ 6 700 victoires sur 10 000 en changeant de porte, contre environ 3 300 en gardant sa porte : **il vaut mieux changer**, on gagne alors 2 fois sur 3.

Pourquoi ? En gardant sa porte, on gagne seulement si le premier choix était le bon : 1 chance sur 3. En changeant, on gagne dans tous les autres cas : si le premier choix était une chèvre (2 chances sur 3), le présentateur a ouvert l'autre chèvre, et la porte restante cache forcément la voiture.

## Mission 2

> To make sure you understood the code, in a new cell, change up the code in mission 1 to add a third bar, corresponding to a new strategy called **Alternate**. A player following it will alternate **randomly** between "Change" and "Keep".

```python
def play_one_game(strategy):
  """Joue une partie de Monty Hall avec la stratégie "change", "keep" ou "alternate".

  Renvoie True si le joueur gagne la voiture, False sinon.
  """
  doors = ['A', 'B', 'C']
  correct_door = choice(doors)

  first_choice = choice(doors)
  doors.remove(first_choice)

  while True:
    hint_door = choice(doors)
    if hint_door != correct_door:
      doors.remove(hint_door)
      break

  # Avec "alternate", le joueur tire au hasard, à chaque partie, s'il change ou s'il garde sa porte
  if strategy.lower() == "alternate":
      strategy = choice(["change", "keep"])

  if strategy.lower() == "change":
      second_choice = choice(doors)
  elif strategy.lower() == "keep":
      second_choice = first_choice
  else:
      raise ValueError("Strategy not recognized!")

  return second_choice == correct_door


# play_many_games() ne change pas : elle transmet la stratégie à play_one_game()
plot = plt.bar([1, 2, 3],
               [sum(play_many_games("change", 10000)),
                sum(play_many_games("keep", 10000)),
                sum(play_many_games("alternate", 10000))],
               tick_label=["Change", "Keep", "Alternate"])
```

La stratégie « Alternate » gagne environ 5 000 fois sur 10 000, soit 1 fois sur 2 : la moitié des parties est jouée en changeant (2 chances sur 3 de gagner), l'autre moitié en gardant (1 chance sur 3), et (2/3 + 1/3) / 2 = 1/2.

## Mission 3

> Now, re-code the Monty Hall game using NumPy. **Do not use Python lists, the built-in `random` module, or any for or while loops in the code**. Finally, combine the 2 functions, `play_one_game` and `play_many_games`. **Your NumPy program should now contain only one function**. Obviously, **the visual should be the same as in mission 2**.

```python
import numpy as np
import matplotlib.pyplot as plt

def monty_hall_numpy(nb_turns):
    """Simule nb_turns parties pour chacune des 3 stratégies et affiche le nombre de victoires.

    Toutes les parties sont jouées en même temps grâce aux tableaux NumPy :
    aucune boucle n'est nécessaire.
    """
    # Les portes sont numérotées 0, 1 et 2.
    # Un tableau de nb_turns portes gagnantes et un tableau de nb_turns premiers choix.
    correct_doors = np.random.randint(0, 3, nb_turns)
    first_choices = np.random.randint(0, 3, nb_turns)

    # Le présentateur ouvre toujours une chèvre parmi les 2 autres portes :
    # en changeant, on obtient donc la voiture exactement quand le premier choix était faux.
    keep_wins = first_choices == correct_doors
    change_wins = first_choices != correct_doors

    # Stratégie "alternate" : pour chaque partie, on tire au hasard si le joueur change (True) ou garde (False).
    # np.where() prend le résultat de "change" quand le tirage vaut True, celui de "keep" sinon.
    changes = np.random.randint(0, 2, nb_turns) == 1
    alternate_wins = np.where(changes, change_wins, keep_wins)

    # Les booléens valent 1 (True) ou 0 (False) : leur somme est le nombre de victoires
    wins = np.array([change_wins.sum(), keep_wins.sum(), alternate_wins.sum()])

    plt.bar(np.arange(1, 4), wins, tick_label=np.array(["Change", "Keep", "Alternate"]))
    return wins


print(monty_hall_numpy(10000))
```

Par exemple :

```
[6658 3342 4978]
```

Les nombres changent à chaque exécution, mais restent proches de 6 667, 3 333 et 5 000.

- Il n'est pas nécessaire de simuler la porte ouverte par le présentateur : il ouvre toujours une chèvre, donc changer fait gagner exactement quand le premier choix était faux. C'est ce qui permet de se passer de la boucle `while`.
- Comme la fonction joue toutes les parties d'un coup, `monty_hall_numpy(1_000_000)` reste presque instantané, alors que la version Python avec un million de parties par stratégie prend plusieurs secondes.
