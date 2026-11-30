# Installation

Prérequis : Python 3.10 ou plus récent, et Git.

## Cloner le dépôt

    git clone https://github.com/groupe7-gestion-notes/gestion-notes.git
    cd gestion-notes
    git switch develop

## Windows (Git Bash)

    python -m venv .venv
    source .venv/Scripts/activate
    pip install -e ".[dev]"

## Linux et macOS

    python3 -m venv .venv
    source .venv/bin/activate
    pip install -e ".[dev]"

## Vérifier l'installation

    pytest
    python -m gestion_notes donnees/exemple.csv
