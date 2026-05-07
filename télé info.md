# Demo socket
### 1) Codage Python

### A. Code fonction
* *"with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:"*

**socket.socket()**: crée un objet socket.

**socket.AF_INET** : indique qu’on utilise les adresses IPv4.

**socket.SOCK_STREAM** : indique qu’on veut une communication de type TCP

* *"if ligne.find("ADCO") != -1:"*

**ligne.find("ADCO")** : cherche la position de "ADCO" dans la chaîne.

* *"numeroSerie = ligne[positionNumeroSerie:-3]"*:

fait un découpage de chaîne, depuis positionNumeroSerie, jusqu’à -3

* *"time.sleep(4)"*:

met le programme en pause pendant 4 secondes.

### B. Ajout de code

1- Afficher la puissance apparente

Ajout des lignes:

           "if ligne.find("PAPP") != -1: 
                positionNumeroSerie = ligne.find(' ') + 1
                papp = ligne[positionNumeroSerie :- 3]
        print(f"Puissance apparente : {papp} VA ")"

2- Afficher l'index heures creuses 

Ajout des lignes:
    
                if ligne.find("HCHC") !=-1:
                    positionNumeroSerie = ligne.find(' ') + 1
                    hchc = ligne[positionNumeroSerie :- 3]
            print(f"Index heures creuses : {hchc} Wh ")       

  C. Code final

```python
import socket
import time

ip_serveur = "192.168.1.241"
port = 2300

try:
    # Creation d'une socket client en IPv4 et TCP
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.connect((ip_serveur, port) )
        print("Connecté au serveur teleinfo")
        time.sleep(4)
        trames = s.recv(1024).decode('ascii', errors='ignore' )
        lignes = trames. split("\n")
        #print(lignes)
        for ligne in lignes:
            if ligne.find("ADCO") != -1:
                #print("Trouvé")
                positionNumeroSerie = ligne. find(' ') + 1
                numeroSerie = ligne [positionNumeroSerie :- 3]
            if ligne.find("PAPP") != -1: 
                positionNumeroSerie = ligne.find(' ') + 1
                papp = ligne[positionNumeroSerie :- 3]
            if ligne.find("HCHC") !=-1:
                positionNumeroSerie = ligne.find(' ') + 1
                hchc = ligne[positionNumeroSerie :- 3]
                    
        print(f"Numéro de série : {numeroSerie}")
        print(f"Puissance apparente : {papp} VA ")
        print(f"Index heures creuses : {hchc} Wh ")
except (socket. timeout, socket.error) as e:
    print(f"Erreur de réseau : {e}")
```
2) Physique

 A. Matériel Requis
 ```markdown
| Matériel               | 
|------------------------|
| compteur électrique    | 
| Démodulateur           |
| Oscilloscope numérique |
```

B. Procédure de mise en service du système
* Vérifier la tension d'alimentation du module (3.3V).
* Connecter le câble série-USB au port console.
* Lancer l'outil de terminal (ex: PuTTY ou Minicom).
* Configurer la vitesse de transmission à 115200 bauds.
* Appuyer sur le bouton 'Reset' pour observer le bootloader.

C. Etape à faire
- [x] Initialiser le dépôt local avec `git init`.
- [ ] Vérifier les paramètres réseau (IP et Masque).
- [ ] Programmer le timeout de la socket dans `Demo_socket.py`.
- [ ] Tester la réception des trames sur le programme client.

3) Diagrammes
```mermaid
graph TD
    A[Compteur EDF] -->|Téléinfo| B(Démodulateur)
    B -->|RS 232| C{Passerelle}
    C -->|Réseau local| D[PC de supervision]
```

```mermaid
sequenceDiagram
    PC->>Compteur électrique: Programme: Démo socket
    Compteur électrique-->>PC: Trames
```

```mermaid
stateDiagram-v2
    [*] --> Connection
    Connection --> Compteur_électrique : Time sleep
    Compteur_électrique --> Envoi_Data : Trames
    Envoi_Data --> Repos : Success
    Envoi_Data --> Erreur : Timeout
    Erreur --> Repos : Reset
```
