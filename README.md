# Projet 1 : analyser un trafic réseau et détecter deux risques

Je capture du trafic dans un environnement de test, puis je l'analyse avec
tcpdump, TShark et un script Python. Le script repère un mot de passe envoyé
en clair et un scan de ports.

Tout le trafic est généré par moi, sur ma propre machine de test.

## Étapes

**1. Installer les outils** (une seule fois)

    bash installer.sh

**2. Terminal A : lancer le site de test**

    python3 site_test.py

**3. Terminal B : lancer la capture**

    sudo tcpdump -i any -w capture.pcap "port 8080 or port 53 or host 127.0.0.1"

**4. Terminal C : générer du trafic**

    dig example.com
    curl http://127.0.0.1:8080
    curl -d "user=test&password=MotDePasseBidon" http://127.0.0.1:8080
    for p in $(seq 20 60); do timeout 1 bash -c "echo > /dev/tcp/127.0.0.1/$p" 2>/dev/null; done

Puis Ctrl+C dans le terminal B.

**5. Regarder la capture**

    tshark -r capture.pcap | head -30
    tshark -r capture.pcap -Y "http.request.method == POST" -V | grep password

**6. Lancer l'analyse**

    python3 analyse.py capture.pcap

La détection de scan ne s'affiche qu'une fois la fonction `scans_de_ports` complétée.

## Ce que j'ai compris

(à remplir avec mes mots)

- Ce que montre la poignée de main TCP (SYN, SYN-ACK, ACK) :
- Pourquoi le mot de passe est lisible en HTTP et pas en HTTPS :
- Ce qui trahit un scan de ports :
- Un problème rencontré et comment je l'ai résolu :
