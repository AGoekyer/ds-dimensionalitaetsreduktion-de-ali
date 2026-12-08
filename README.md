[![Shipping files](https://github.com/neuefische/ds-dimensionality-reduction/actions/workflows/workflow-02.yml/badge.svg?branch=main&event=workflow_dispatch)](https://github.com/neuefische/ds-dimensionality-reduction/actions/workflows/workflow-02.yml)

# Dimensionsreduktion

In diesem Repo schauen wir uns das Thema Dimensionsreduktion (Dimensionality Reduction) an.

## Aufgabe

Bitte arbeitet die Notebooks in der folgenden Reihenfolge durch:

1. [Principal Component Analysis](1_Principal_Component_Analysis.ipynb)
2. [t-SNE](2_t_SNE.ipynb)

Im ersten Notebook findet ihr eine kurze praktische Einführung in die Hauptkomponentenanalyse (PCA) anhand eines Beispieldatensatzes. Im Solution-Branch findet ihr eine mögliche Lösung für das erste Notebook. Im zweiten Notebook gibt es eine Einführung in einen zweiten Algorithmus zur Dimensionsreduktion: t-Distributed Stochastic Neighbor Embedding (t-SNE). D

## Umgebung einrichten

### **`macOS`** – gib die folgenden Befehle ein: 

- Zur Installation der virtuellen Umgebung kannst du entweder das [Makefile](Makefile) nutzen und `make setup` ausführen oder sie manuell mit den folgenden Befehlen installieren:

    ```BASH
    make setup
    ```
    Aktiviere danach deine Umgebung mit folgendem Befehl:
  
    ```BASH
    source .venv/bin/activate
    ```
Oder ....

- Installiere die virtuelle Umgebung und die benötigten Pakete mit den folgenden Befehlen:

    ```BASH
    pyenv local 3.11.3
    python -m venv .venv
    source .venv/bin/activate
    pip install --upgrade pip
    pip install -r requirements.txt
    ```
    
### **`WindowsOS`** – gib die folgenden Befehle ein:

- Installiere die virtuelle Umgebung und die benötigten Pakete mit den folgenden Befehlen.

   Für die `PowerShell` CLI:

    ```PowerShell
    pyenv local 3.11.3
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    python -m pip install --upgrade pip
    pip install -r requirements.txt
    ```

   Für die `Git-bash` CLI:
  
    ```BASH
    pyenv local 3.11.3
    python -m venv .venv
    source .venv/Scripts/activate
    python -m pip install --upgrade pip
    pip install -r requirements.txt
    ```

    **`Hinweis:`**
    Falls du eine Fehlermeldung beim Ausführen von `pip install --upgrade pip` erhältst, versuche es mit folgendem Befehl:
    ```Bash
    python.exe -m pip install --upgrade pip
    ```
