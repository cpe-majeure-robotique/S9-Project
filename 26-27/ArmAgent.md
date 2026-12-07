# ArmAgent : un agent LLM aux commandes du bras xArm7

![ArmAgent](img/llm2real.gif)

## 🎯 Objectif

Faire piloter le bras **xArm7** par un **LLM multimodal open-weights**, sans ré-entraînement, exécuté **en local sur la NVIDIA GB10**. Le LLM ne passe ni par un VLA, ni par du RL, ni par de la téléopération. Il regarde les caméras et commande le robot par **appels d'outils**, au travers d'un *robotics harness* que vous concevez. Il relit ses propres traces pour **améliorer ce harness** au fil des essais.

**La tâche finale, sur table, est à vous de la proposer**, par exemple : ranger, trier, servir, jouer, assembler… Elle doit montrer ce que l'approche *LLM-to-real* apporte : généralisation à des objets et des situations inconnus, récupération après un échec, amélioration au fil de l'usage.

## 📝 Attendus

- **Infrastructure** : contrôle du xArm7 (SDK / ROS 2), caméras calibrées, serveur LLM/VLM local sur la GB10 avec *function calling*
- **Harness** : un jeu d'outils robot appelables par le LLM, avec des garde-fous (Gardrails) qu'il ne peut pas contourner (zone de travail, vitesses)
- **Boucle agent** : observer, raisonner, agir, vérifier, avec gestion des échecs
- **Auto-amélioration** : le LLM analyse ses échecs et propose des modifications de son harness. Ces modifications sont versionnées et validées par un humain.
- **Évaluation / Benchmark** : protocole et métriques que vous définirez, sur des cas jamais vus pendant le développement

## ➕ Options (selon la taille du groupe)

- **Préhenseur sur mesure** : concevoir et fabriquer son propre préhenseur, adapté à la tâche choisie (ex. ventouse, pince à changement d'outil, doigts souples *fin-ray*). Cela comprend la CAO, l'impression 3D, l'actionneur et son électronique. Le préhenseur se pilote depuis la bride outil du xArm et s'expose comme un outil de plus pour le LLM.

- **Architecture en couches avec [MCP](https://modelcontextprotocol.io/)** :
  - **MCP Bras** : l'API brute du xArm (`move_joints`, `move_pose`, `gripper`, `get_state`, `stop`) et les garde-fous. Cette couche est générique, réutilisable et **jamais modifiée par le LLM**.
  - **MCP Caméra** : acquisition d'images. Il est séparé du bras pour pouvoir servir sur d'autres robots.
  - **Harness / skills** au-dessus (`pick`, `place_in`, `rotate_and_retry`…) : c'est la zone que le LLM **peut faire évoluer**.
  - Expérience comparative : un LLM avec le seul MCP Bras brut, face au même LLM avec les skills.

- **Approche hybride** : le LLM reste le cerveau de haut niveau, et **au moins une skill est réalisée par un modèle appris** :
  - un VLA via [LeRobot](https://github.com/huggingface/lerobot) (ex. SmolVLA) ;
  - un générateur de prises 6-DoF ([GraspGen-X](https://github.com/NVlabs/GraspGenX)), compatible avec un préhenseur sur mesure ;
  - ou un modèle qui désigne un point dans l'image (ex. Molmo).

  Comparer cette skill à sa version codée à la main, sur le même protocole d'évaluation.



## 🛠️ Ressources

- **Matériel** : xArm7 + pince, caméras RGB(-D), NVIDIA GB10 (DGX Spark)
- **Logiciels** : Python, ROS 2 / MoveIt 2, xArm SDK, vLLM / Ollama / llama.cpp, simulation (Gazebo / Isaac Sim)
- **Pistes** : [Code as Policies](https://code-as-policies.github.io/), [Inner Monologue](https://innermonologue.github.io/), [Voyager](https://voyager.minedojo.org/)
