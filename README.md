# Jeu d'échecs en Java

Jeu d'échecs pour deux joueurs, réalisé lors d'un projet tutoré à l'IUT de Villetaneuse (Université Sorbonne Paris Nord).

## Fonctionnalités

- Version terminal, avec sauvegarde et chargement d'une partie
- Version graphique avec Swing

## Lancement

```bash
javac *.java
java Test          # version terminal
java TestFenetre   # version graphique
```

## Structure

- `Piece.java` et ses variantes (`Pion`, `Tour`, `Cavalier`, `Fou`, `Reine`, `Roi`) : pièces et déplacements
- `Echiquier.java` : plateau
- `Partie.java` : déroulement d'une partie dans le terminal
- `Fenetre.java`, `BoutonJeu.java` : interface graphique
