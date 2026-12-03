# GTI411 - Lab 4 : Courbes paramétriques et transformations affines

Laboratoire 4 du cours GTI411 (Imagerie numérique) — Automne 2026 (ÉTS).

Tracé de courbes paramétriques 2D et application de transformations affines en coordonnées homogènes sur une image et des points anatomiques KneeKG (OpenCV / NumPy / SciPy / PyQt5).

- **Partie 1 (`Parametric Curves`)** : tracé à la souris de droites linéaires, courbes de Bézier (linéaire, quadratique et cubique codées à la main avec NumPy sans SciPy), courbes d'Hermite (vecteurs tangents verts + centres) et spline cubique de degré 3 (`scipy.interpolate.CubicSpline` paramétrée par la distance cumulée), avec déplacement de points au clic droit.
- **Partie 2 (`Geometric transformations`)** : affichage des 3 repères articulaires KneeKG (hanche, genou, cheville) et de leurs connexions sur `pose.jpg`, puis application de matrices homogènes 3×3 (translation, agrandissement, transvection horizontale et rotation centrée) à la fois sur l'image (`cv2.warpAffine`) et sur les points.

## Organisation

- `GTI411-Lab4/`
  - `MainWindow.py` : lance l'application PyQt5
  - `images/` : images de test (dont `pose.jpg` pour la Partie 2)
  - `Lab4/models/`
    - `interpolation_model.py` : Partie 1 — `draw_linear`, `draw_bezier`, `draw_hermite`, `draw_spline`
    - `transformation_model.py` : Partie 2 — `draw_points`, matrices homogènes 3×3 et `apply_transformation`
  - `Lab4/views/` : fenêtre principale (`Lab4_Window.py`) et onglets (`interpolation_widget.py`, `transformation_widget.py`)
  - `Lab4/controller/lab4_controller.py` : contrôleur MVC
  - `Lab4/events.py` et `Lab4/utils.py` : gestion des événements et conversion NumPy → `QPixmap`

## Installation

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
```

## Lancer

```bash
cd GTI411-Lab4
python MainWindow.py
```

- **Onglet `Parametric Curves`** : clic gauche pour ajouter un point, clic droit maintenu + glissé sur un point existant pour le déplacer, `Reset` pour effacer le canevas.
- **Onglet `Geometric transformations`** : menu `Add > Image` pour charger `images/pose.jpg`, puis choisir l'onglet (`Translate`, `Scale`, `Shear` ou `Rotate`) et cliquer sur `Apply ...`.
