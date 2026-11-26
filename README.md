# Reinforcement learning with StarCraft II - pySC2

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NXV-Formation/starcraft2_rl_lab/blob/main/Try_your_first_pySC2_agent.ipynb)

![starcraft2](https://raw.githubusercontent.com/NXV-Formation/starcraft2_rl_lab/main/images/starcraft2.jpg)

This repo contains a ready-to-use environment to experiment with Reinforcement Learning (RL) using StarCraft II and PySC2, directly from Google Colab. 

This notebook provides a reproducible setup to install StarCraft II, configure PySC2, launch Python agents and visualize gameplay through screen features. 

pySC2 does not give the agent raw pixels: it exposes the game state as feature layers, 2D arrays where each cell encodes one property (unit ownership, terrain height, unit type, etc.). Since Colab has no GPU or OpenGL, the notebook does not use pySC2's built-in pygame window. Instead, at each step, it takes the `feature_screen` and `feature_minimap` observations and draws them with PIL: terrain height as grayscale, and units colored by `player_relative` (own units, allies, neutral resources, enemies).

The frames are displayed live in a notebook cell (screen on the left, minimap on the right) and saved as an mp4 replay. You therefore see the game as the agent perceives it, which makes it easy to connect observations, actions and rewards. 

See an illutastion below:
<video width="320" controls>
  <source src="<video controls src="https://raw.githubusercontent.com/NXV-Formation/starcraft2_rl_lab/main/images/pysc2_agent.mp4" title="pysc2 agent"></video>" type="video/mp4">
</video>




## Licensing

This notebook was developed for [NXV](https://nxv.fr).

[![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg
