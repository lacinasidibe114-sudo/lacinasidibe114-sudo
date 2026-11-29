<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:070A10,55:0B2A33,100:0FB5A0&text=Lacina%20Sidib%C3%A9&fontColor=E8F3F1&fontSize=56&fontAlignY=36&desc=%C3%89tudiant%20ing%C3%A9nieur%20%C2%B7%20Robotique%2C%20Cobotique%20%26%20IA&descAlignY=58&descSize=18&animation=fadeIn" alt="Lacina Sidibé : étudiant ingénieur Robotique, Cobotique et IA" width="100%" />

<a href="https://lacinasidibe114-sudo.github.io/lacina-portfolio/">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=2800&pause=900&color=14B8A6&center=true&vCenter=true&width=680&height=46&lines=Parler+naturellement+%C3%A0+n%27importe+quel+robot;Robotique+multimodale+%3A+langage%2C+vision%2C+action;Navigation+autonome+avec+ROS+2+et+Nav2;Perception+%3A+YOLO%2C+MediaPipe%2C+fusion+LiDAR-cam%C3%A9ra;ros2_control+%3A+du+firmware+Arduino+au+contr%C3%B4leur;Simulation+%E2%86%92+robot+r%C3%A9el+%3A+Gazebo%2C+Isaac+Sim;En+recherche+d'un+PFE+2027+(France+%C2%B7+Canada)" alt="Robotique multimodale, navigation autonome, perception, ros2_control, simulation vers robot réel" />
</a>

<p>
  <a href="https://lacinasidibe114-sudo.github.io/lacina-portfolio/"><img src="https://img.shields.io/badge/Portfolio-voir_le_site-0FB5A0?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://lacinasidibe114-sudo.github.io/lacina-portfolio/#contact"><img src="https://img.shields.io/badge/Contact-me_%C3%A9crire-0B2A33?style=for-the-badge&logo=maildotru&logoColor=white" alt="Contact" /></a>
  <img src="https://img.shields.io/badge/PFE-2027-D97706?style=for-the-badge" alt="PFE 2027" />
</p>

</div>

## À propos

Étudiant ingénieur en **dernière année du cycle Robotique, Cobotique et Intelligence Artificielle** à l'Université Euro-Méditerranéenne de Fès, je construis des robots mobiles qui **perçoivent, décident et agissent**, d'abord en simulation puis sur du vrai matériel.

- **Ce que je fais** : un système multimodal pour parler naturellement à n'importe quel robot, de la navigation autonome (SLAM, AMCL, Nav2), de la perception humaine (détection de chute, suivi de personne) et des interfaces `ros2_control` pour moteurs et capteurs.
- **Ma méthode** : mesurer avant de conclure. Comparer plusieurs approches dans un même cadre, analyser les échecs, chiffrer les gains.
- **Dernier résultat** : optimisation PSO d'un contrôleur flou de poursuite de personne en stage de recherche, avec un **coût de poursuite réduit de 91,7 %** et **zéro collision** sur 6 scénarios.
- **Je recherche** : un **PFE 2027** en laboratoire ou en R&D sur la **robotique multimodale**, la **navigation autonome** ou l'**apprentissage par renforcement**. Basé à Fès, mobile en France et au Canada.

## Projet phare : parler à n'importe quel robot

> **Système robotique multimodal** · en cours · projet en binôme · code privé, démonstration sur demande

Aujourd'hui, on pilote un robot avec du code, une manette ou des commandes figées. Je développe un système qui permet de lui **parler comme à une personne** : il écoute, regarde la scène, choisit lui-même la bonne action et l'exécute en toute sûreté. La même couche cognitive doit s'adapter à une tête robotique, un bras, un véhicule autonome ou un humanoïde bipède.

```mermaid
flowchart LR
    U(["« Regarde à droite<br/>et dis-moi ce que tu vois »"]) --> STT["Voix → texte<br/>Moonshine"]
    STT --> LLM["Cerveau<br/>LLM Qwen2.5 3B<br/>appel d'outils"]
    LLM <--> VLM["Vision<br/>Qwen2.5-VL 3B<br/>JSON typé"]
    LLM --> SAFE{"Sûreté<br/>validation"}
    SAFE --> ROS["Outils typés<br/>ROS 2"]
    ROS --> H["Tête"] & A["Bras · MoveIt 2"] & V["Véhicule · Nav2"] & B["Bipède · RL"]
    LLM --> TTS["Réponse vocale<br/>Piper"]
```

- **Aujourd'hui** : chaîne voix → LLM → vision → voix sur PC, modèles 100 % locaux. La vision renvoie un JSON validé par schéma, converti en message ROS 2 typé, en 1,2 à 2 s sur GPU contre plus de 20 s sur CPU au départ.
- **Mon rôle** : conception et intégration ROS 2 (voix, caméra, VLM, outils du robot), modèle URDF et simulation Gazebo, préparation du déploiement sur Jetson Orin Nano.
- **La suite** : un catalogue d'outils par plateforme, la navigation autonome (« va dans la cuisine » devient un objectif Nav2) et des compétences motrices apprises par renforcement, appelées par le langage.

<p><a href="https://lacinasidibe114-sudo.github.io/lacina-portfolio/#projet-phare"><img src="https://img.shields.io/badge/Voir_la_d%C3%A9mo_anim%C3%A9e-portfolio-0FB5A0?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Voir la démo animée sur le portfolio" /></a></p>

`ROS 2` `LLM` `VLM` `Appel d'outils` `STT/TTS` `Jetson Orin Nano`

## Autres projets phares

<table>
<tr>
<td width="50%" valign="top">

### [Perception humaine pour robot d'assistance](https://github.com/lacinasidibe114-sudo/Vision_ws)
Cinq méthodes de détection de chute de 2025 et une approche *zero-shot* CLIP réimplémentées en nœuds ROS 2 comparables, plus un suivi de personne par logique floue avec fusion LiDAR + caméra.

`ROS 2` `YOLO` `MediaPipe` `CLIP` `Logique floue`

</td>
<td width="50%" valign="top">

### [Robot différentiel : de Gazebo au réel](https://github.com/lacinasidibe114-sudo/Diff_robot_real)
Un même modèle pour la simulation et le robot réel : interface `ros2_control` en C++, firmware Arduino avec PID par roue, odométrie et TF.

`C++` `ros2_control` `Arduino` `Gazebo`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Capture the Flag : navigation autonome](https://github.com/lacinasidibe114-sudo/training)
Stack Nav2 personnalisée (arbres de comportement, lisseur), planificateurs A\* et Dijkstra écrits de zéro et arrêt de sécurité LiDAR à zones.

`Nav2` `AMCL` `A*` `Behavior Trees`

</td>
<td width="50%" valign="top">

### [HospiBot](https://github.com/lacinasidibe114-sudo/hospibot)
Projet d'équipe : robot de guidage hospitalier avec SLAM, Nav2 et pilotage par interface web et application mobile. Mon rôle : développement robotique.

`Nav2` `SLAM` `Flask` `Gazebo`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Manipulation avec MoveIt 2](https://github.com/lacinasidibe114-sudo/Arm_manipulator-)
Bras 6 axes avec pince et buste humanoïde à 13 articulations : URDF, configuration MoveIt 2, contrôleur de trajectoire et simulation Gazebo.

`MoveIt 2` `URDF/Xacro` `ros2_control`

</td>
<td width="50%" valign="top">

### [Locomotion quadrupède par RL](https://github.com/lacinasidibe114-sudo/my_robot)
Politique de marche du Unitree Go2 entraînée avec PPO dans Isaac Lab, sur sol plat puis terrain accidenté avec curriculum.

`Isaac Lab` `PPO` `PyTorch`

</td>
</tr>
</table>

## Tous les dépôts

| Domaine | Dépôts |
|---|---|
| **Navigation et SLAM** | [Diff_robot_real](https://github.com/lacinasidibe114-sudo/Diff_robot_real) · [Tuto](https://github.com/lacinasidibe114-sudo/Tuto) (SLAM 2D/3D) · [refaire](https://github.com/lacinasidibe114-sudo/refaire) (fusion EKF) · [training](https://github.com/lacinasidibe114-sudo/training) (Capture the Flag) |
| **Perception et IA** | [Vision_ws](https://github.com/lacinasidibe114-sudo/Vision_ws) · [fall_robot](https://github.com/lacinasidibe114-sudo/fall_robot) |
| **Robots de service** | [hospibot](https://github.com/lacinasidibe114-sudo/hospibot) · [unity_ros2_ws](https://github.com/lacinasidibe114-sudo/unity_ros2_ws) |
| **Manipulation** | [Arm_manipulator-](https://github.com/lacinasidibe114-sudo/Arm_manipulator-) |
| **Simulation et RL** | [my_robot](https://github.com/lacinasidibe114-sudo/my_robot) (Isaac Lab) · [Drone](https://github.com/lacinasidibe114-sudo/Drone) (PX4) |
| **Boîte à outils `ros2_control`** | [jga25_hardware](https://github.com/lacinasidibe114-sudo/jga25_hardware) · [servo_moteur](https://github.com/lacinasidibe114-sudo/servo_moteur) · [mpu6050_hardware](https://github.com/lacinasidibe114-sudo/mpu6050_hardware) · [battery_hardware](https://github.com/lacinasidibe114-sudo/battery_hardware) · [pca_servo_hardware](https://github.com/lacinasidibe114-sudo/pca_servo_hardware) |
| **Fondamentaux et outillage** | [ros2_ws](https://github.com/lacinasidibe114-sudo/ros2_ws) · [ros2_docker_project](https://github.com/lacinasidibe114-sudo/ros2_docker_project) |

## Comment je construis un robot

```mermaid
flowchart LR
    subgraph P["Percevoir"]
        S["LiDAR · RGB-D · IMU · encodeurs"]
        V["YOLO · MediaPipe · CLIP"]
    end
    subgraph D["Décider"]
        L["SLAM · AMCL · EKF"]
        N["Nav2 · A* · logique floue"]
    end
    subgraph A["Agir"]
        C["ros2_control"]
        F["Firmware Arduino · PID"]
    end
    S --> V --> L --> N --> C --> F
    F -.->|odométrie, états| L
    SIM["Gazebo · Isaac Sim · Unity"] <-.->|même code, sim → réel| C
```

## Recherche : PSO + contrôleur flou

Stage de 2e année au laboratoire LMSD de l'Université Sidi Mohamed Ben Abdellah, à Fès (juin à août 2026) : optimisation par essaim particulaire (PSO) des fonctions d'appartenance d'un contrôleur flou de Mamdani pour la poursuite de personne, sans toucher à la base de règles.

| Indicateur | Avant PSO | Après PSO |
|---|---|---|
| Coût de poursuite (entraînement) | 17,92 | **1,49** (−91,7 %) |
| Gain en validation | — | **−95,4 %**, sans surapprentissage |
| Perte de cible sur les traversées | 26 à 90 % | **0 %** |
| Collisions | présentes | **éliminées sur 6/6 scénarios** |

Simulation réaliste (champ de vision ±33°, latence 0,3 s, bruit de mesure), 15 paramètres optimisés, graines fixes pour une reproductibilité totale.

## Outils

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,python,c,arduino,raspberrypi,linux,docker,git,opencv,pytorch,unity,matlab,blender,cmake&perline=14" alt="C++, Python, C, Arduino, Raspberry Pi, Linux, Docker, Git, OpenCV, PyTorch, Unity, MATLAB, Blender, CMake" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ROS_2-Humble_%C2%B7_Jazzy-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2" />
  <img src="https://img.shields.io/badge/Nav2-SLAM_%C2%B7_AMCL-0B7285?style=flat-square" alt="Nav2" />
  <img src="https://img.shields.io/badge/MoveIt_2-manipulation-1E40AF?style=flat-square" alt="MoveIt 2" />
  <img src="https://img.shields.io/badge/ros2__control-hardware-0F766E?style=flat-square" alt="ros2_control" />
  <img src="https://img.shields.io/badge/Gazebo-Fortress_%C2%B7_Harmonic-F58113?style=flat-square" alt="Gazebo" />
  <img src="https://img.shields.io/badge/Isaac-Sim_%C2%B7_Lab-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="Isaac Sim et Isaac Lab" />
  <img src="https://img.shields.io/badge/YOLO-Ultralytics-111F68?style=flat-square" alt="YOLO" />
</p>

## Activité

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=lacinasidibe114-sudo&bg_color=0d1117&color=8b949e&line=14b8a6&point=e8f3f1&area=true&area_color=0fb5a0&hide_border=true&radius=8" alt="Graphique d'activité GitHub" width="100%" />
</p>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=110&color=0:0FB5A0,45:0B2A33,100:070A10" width="100%" alt="" />

<sub>Construire des robots fiables en reliant logiciel, matériel et simulation.</sub>

</div>
