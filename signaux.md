# Méthode pour l'examen de TP

## Le format (rappel des consignes)
Source : [questions signaux pratique.pdf](../../Examen/questions%20signaux%20pratique.pdf). Les **questions réelles** sont corrigées dans la [banque de questions](Banque_questions_pratique.ipynb) 🎯.
- **Oral**, dans une salle informatique, sur **Jupyter Lab**, avec les **PC du local** (PC personnels interdits).
- Tu tires **une question audio (1D)** et **une question image (2D)**, puis tu as **45 minutes de préparation**. Ensuite, l'enseignant·e regarde ta production avec toi et te pose des questions.
- **Documents autorisés** : **Moodle**, avec le **vademecum** et les **fichiers** de l'examen, et les **sites de documentation des librairies** (liens dans le vademecum). Rien d'autre : ni notes, ni notebooks de TP.
- **Tu peux demander de l'aide** si tu es bloqué. C'est pris en compte dans la note, mais « cela vaut mieux que de rester bloqué 30 minutes sur la même question ».
- **Consigne de rendu** : « Écris **un script par question** dans lequel tu mets en évidence les différentes étapes du traitement. **Privilégie les subplots** aux figures individuelles et pense à donner un **titre** aux figures, des **labels** aux axes, etc. Au terme de l'examen, **copie tes scripts dans le dossier réseau HExxxxxx**. »
- **Matière** : toutes les séances de labo (sauf la partie ML, pour laquelle seuls les concepts comptent) **+ les exemples pratiques du cours théorique** ([Exemples_1D](../3_Exemples_du_cours/Exemples_1D.ipynb), [Exemples_images](../3_Exemples_du_cours/Exemples_images.ipynb)).
- Les **interprétations** doivent mobiliser les **concepts du cours théorique**.
- Note finale = **moyenne géométrique** des examens de TP et de théorie. Une note très faible à l'un des deux fait fortement chuter le total : **aucun des deux ne peut être négligé**.

## Gestion des 45 minutes
| Temps | Action |
|---|---|
| 0-3 min | Lire les deux questions **en entier**, repérer les fichiers, noter les mots-clés (filtre ? spectre ? objets ?). |
| 3-5 min | Cellule d'imports (ci-dessous) + lecture des deux fichiers (`shape`, `dtype`, `Fs`) pour vérifier que tout s'ouvre. |
| 5-23 min | Question **audio** : observer → diagnostiquer → traiter → vérifier. |
| 23-40 min | Question **image** : même démarche. |
| 40-45 min | Relire les figures, écrire **3-4 phrases d'interprétation** par question dans une cellule Markdown (avec les chiffres). |

Si tu bloques plus de 5 minutes sur un point, passe à la suite ou **demande de l'aide** : une démarche **expliquée** même incomplète rapporte des points à l'oral.
⚠️ Garde 1 minute à la fin pour **copier tes scripts dans le dossier réseau HExxxxxx**.

## Cellule de départ (à taper en premier)
```python
import numpy as np
import matplotlib.pyplot as plt
import sounddevice as sd
from scipy.io.wavfile import read, write
from scipy import signal, ndimage
from skimage import color, exposure, filters, measure, morphology, segmentation, util
```

## Recette AUDIO
1. **Lire** : `Fs, s = read('x.wav')` → afficher `Fs`, `s.dtype`, `s.shape`, la durée `len(s)/Fs`.
   - `int16` → `s = s / 32768` ; `uint8` → `s = (s - 128) / 128` (centré sur 128 !) ; stéréo (`s.ndim == 2`) → `s = s.mean(axis=1)` ou un canal.
2. **Écouter** : `sd.play(s, Fs)` (et `sd.wait()` si besoin).
3. **Observer dans le temps** : `plt.plot(t, s)`, puis un zoom.
4. **Observer en fréquence** : FFT (`fftfreq`, moitié positive, **en dB**) et **spectrogramme** (`signal.spectrogram`, `pcolormesh` en dB).
5. **Diagnostiquer** (voir l'arbre ci-dessous), en donnant les **chiffres** : fréquences, instants, niveaux.
6. **Traiter** : `b, a = signal.butter(n, Wn, btype)` avec $W_n = F_c/(F_s/2)$, puis `signal.filtfilt(b, a, s)`.
7. **Vérifier** : spectrogramme après traitement + écoute + un chiffre (atténuation en dB, énergie retirée, S/N).
8. **Sauver** si demandé : `write('sortie.wav', Fs, np.float32(y))`.

| Ce que tu vois | Diagnostic | Traitement |
|---|---|---|
| trait **horizontal** fin (fréquence fixe) | son pur parasite | **coupe-bande** étroit (`'bandstop'`) |
| énergie concentrée **sous ≈ 100 Hz** | ronflement, vent, offset | **passe-haut** (50-100 Hz) |
| « souffle » en **hautes fréquences** | bruit large bande HF | **passe-bas** (≈ 3,4-4 kHz pour la parole) |
| signal utile dans une **bande étroite** | porteuse, tonalité, Morse | **passe-bande** + enveloppe éventuelle |
| fréquences « miroir » / gamme qui redescend | **repliement** | filtre **anti-repliement** avant de décimer |
| traits **verticaux** brefs | clics, impulsions | filtre **médian** 1D (`signal.medfilt(s, 5)`) |
| deux signaux à séparer | bandes distinctes ? | deux filtres passe-bande |

## Recette IMAGE
1. **Lire** : `I = plt.imread('x.jpg')` → `I.shape` (2D = gris, 3D = couleur, 4 canaux = RGBA → `color.rgba2rgb`), `I.dtype` (`uint8` 0-255 ou `float` 0-1), `I.min()`, `I.max()`.
2. **Réduire** les grosses photos : `I = I[::4, ::4]` (temps de calcul, à justifier).
3. **Observer** : `imshow` (avec `cmap='gray'`), zoom, **histogramme** (`plt.hist(G.ravel(), bins=256)`).
4. **Diagnostiquer** puis **traiter** (arbre ci-dessous).
5. **Vérifier** : avant/après côte à côte, histogrammes, chiffres (nombre d'objets, surfaces, seuil, luminosité moyenne).

| Ce que tu vois | Diagnostic | Traitement |
|---|---|---|
| points blancs/noirs isolés | bruit **impulsionnel** (poivre et sel) | **médian** (`signal.medfilt2d`, `filters.median`) |
| grain sur toute l'image | bruit **gaussien** | **moyenne** / gaussien (passe-bas), au prix du flou |
| histogramme étroit, image terne | **contraste** faible | `exposure.equalize_hist` |
| image sombre | sous-exposition | gamma ($\gamma < 1$), égalisation, débrumisation par inversion |
| besoin des contours | variations d'intensité | `filters.sobel`, gradient, matrices de convolution (somme 0) |
| compter / mesurer des objets | segmentation | Otsu → morphologie (ouverture, remplissage) → `label` → `regionprops` |
| dominante de couleur | balance des couleurs | traiter les canaux R, G, B séparément |

## Pièges classiques
- **Débordement `uint8`** : `np.uint8(200) + np.uint8(100) = 44` → convertir en `float` avant les calculs.
- `imshow` d'une image **float** : les valeurs doivent être entre 0 et 1 (sinon `np.clip`) ; préciser `cmap='gray'` pour une image 2D.
- `butter` : **toujours normaliser** $W_n = F_c/(F_s/2)$ (ou passer `fs=Fs`). Un passe-bande ou un coupe-bande prend **deux** fréquences.
- `filtfilt` double l'atténuation en dB (−6 dB en $F_c$ au lieu de −3 dB) et supprime le déphasage.
- Spectrogramme : `10*np.log10(Sxx + 1e-12)` pour éviter `log(0)` ; utiliser `plt.ylim` pour zoomer.
- FFT : la hauteur brute d'une raie vaut $A\cdot N/2$ ; la résolution vaut $1/\text{durée}$.
- Noms de fichiers : `circuit1.tif` (pas `circuit.tif`), `bwlabel_exc.jpg` (pas `label_exc.jpg`).
- **Ordre d'un filtre** : `butter(N, [f1, f2], 'bandstop')` (ou `'bandpass'`) donne un filtre d'ordre **2N**. Pour « ordre 4 maximum », prends `N = 2` et **dis-le** à l'oral.
- `imfilter` (Matlab), cité dans certains énoncés, s'écrit en Python `signal.convolve2d(canal, h, mode='same')`, ou `ndimage.convolve`, **canal par canal** pour une image couleur.
- skimage ≥ 0.26 : `regionprops(...).major_axis_length` est renommé `axis_major_length` (l'ancien nom marche encore, avec un avertissement).
- Fonctions du vademecum dépréciées dans les versions récentes de skimage (`morphology.square`, `remove_small_objects(min_size=…)`) : un **avertissement** (`FutureWarning`/`DeprecationWarning`) n'est **pas une erreur**, le code fonctionne. Alternative : `np.ones((3, 3), bool)`.
- Les boucles `for` sur les pixels d'une photo de 12 Mpx sont **très lentes** : vectoriser ou réduire l'image.

## Structure d'une réponse orale (≈ 2 minutes par question)
1. **Observation** : « Le spectrogramme montre un trait horizontal à 2350 Hz entre 1,25 et 2,55 s… »
2. **Explication théorique** : « … fréquence constante = son pur ; il occupe une bande très étroite du spectre… »
3. **Action justifiée** : « … j'ai donc choisi un coupe-bande de Butterworth d'ordre 2 de ±10 Hz, appliqué avec filtfilt pour ne pas déphaser… »
4. **Vérification chiffrée** : « … la raie est atténuée de 54 dB et la parole est intacte (gain 0 dB à 50 Hz de part et d'autre). »

**Vocabulaire à placer** : spectre de raies, résolution fréquentielle, Shannon-Nyquist, repliement, fréquence fantôme, fenêtrage/fuite spectrale, bande passante, fréquence de coupure, −3 dB, ordre/pente (−20n dB/décade), déphasage, causalité, convolution, réponse impulsionnelle, corrélation, S/N en dB, dualité temps-fréquence ; passe-bas/passe-haut spatial, filtre non linéaire, histogramme, binarisation, Otsu, élément structurant, érosion (min), dilatation (max), composantes connexes, labellisation.

## Les questions réelles (banque) 🎯
[Banque_questions_pratique.ipynb](Banque_questions_pratique.ipynb) contient les questions réelles :
- **Audio** : fausse note dans un accord, somme 440 + 500 Hz (battement), parole bruitée, fréquences fantômes (F = 125 Hz, Fs = 1600 Hz), sons de comics, octaves, influence du temps.
- **Image** : poivrons (gris, contours, objets blancs, carré de couleur), composantes RGB + contraste, masque bleu (mer et ciel), cellules, ellipses bruitées, pièces, riz, texte (« e »), feuille, phare, page de dessin.

Les fichiers de l'examen ne sont pas fournis : ils sont **reconstitués** par [donnees_examen.py](donnees_examen.py).

## Les examens blancs
| Examen | Audio | Image |
|---|---|---|
| [n°1](Examen_blanc_1.ipynb) | parasite sinusoïdal (WD1R) | bruit impulsionnel (CAMERAMAN_BRUIT) |
| [n°2](Examen_blanc_2.ipynb) | Morse : passe-bande, enveloppe (MORSE2) | comptage d'objets (circuit1) |
| [n°3](Examen_blanc_3.ipynb) | parole + bruit basse fréquence (f25_ils_sn0) | photo de nuit (Seoul) |
| [n°4](Examen_blanc_4.ipynb) | repliement, sous-échantillonnage (barney_v_ex) | canaux, masque, convolution (Laon) |

Fais-en **un par jour** dans les derniers jours du blocus, **en conditions réelles** (chrono, vademecum seul), puis corrige-toi avec la grille.
