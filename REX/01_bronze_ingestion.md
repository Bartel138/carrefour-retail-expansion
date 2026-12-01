📘 MANUEL TECHNIQUE & REX EXHAUSTIF : Notebook 1 (Couche Bronze)
🏛️ 1. Philosophie d'Architecture : La Rétro-conception
Un projet de Data Engineering ne commence pas par "Quelles données puis-je télécharger ?", mais par "Quels résultats métier dois-je fournir ?".

La règle du Backward Design (Rétro-conception) : On a d'abord défini la couche Gold (carte interactive, prédictions Random Forest, calcul du ROI). Cela nous a dicté les tables Silver nécessaires (Bassins, Filosofi, Carrefour, Concurrence). Enfin, cela a défini les sources exactes à ingérer dans le Bronze.

Le concept de "Bronze Fidèle" (Raw Data) : La couche Bronze est notre assurance-vie. Elle ne subit aucun filtre, aucune transformation destructive. Si on se rend compte d'une erreur en Silver, on n'a pas besoin de rappeler les API (qui pourraient être fermées ou modifiées), on rejoue le pipeline depuis le Bronze. C'est le principe du GIGO (Garbage In, Garbage Out).

Le format Delta Lake : Utilisé pour stocker nos tables. Il apporte les transactions ACID (pas d'écriture à moitié terminée) et le Time Travel (capacité à revenir à la version de la table d'hier).

🗺️ 2. L'Ingénierie Géospatiale (Les bases indispensables)
La géographie est le cœur de ce projet. Il faut maîtriser ces concepts dès le départ :

Les Systèmes de Référence (CRS) :

EPSG:4326 (WGS84) : C'est le GPS (Latitude, Longitude en degrés). Le standard web. Utilisé pour stocker les données et générer les cartes (Folium/Leaflet).

EPSG:2154 (Lambert 93) : Le système officiel français, exprimé en mètres. Utilisé pour les calculs de distance exacte (ex: un buffer de 10km). GeoSirene livre ses données dans ce format.

Le piège : On ne calcule JAMAIS des distances en degrés (WGS84), car 1 degré de longitude ne fait pas la même distance à Lille (plus court) et à Marseille. La couche Silver fera la conversion.

Points vs Polygones : Un magasin est un Point (X,Y). Un bassin de vie est un Polygone (une zone fermée). Le centroïde est le point central d'un polygone.

BBOX (Bounding Box) : La boîte englobante. Indispensable pour auditer la donnée (ex: identifier qu'un magasin est géolocalisé au Togo à cause d'une erreur GPS).

🧩 3. La Gestion des Dictionnaires Imbriqués (Le défi JSON)
Les API modernes ne renvoient jamais des tableaux plats. Elles renvoient du JSON avec des dictionnaires imbriqués.

Le problème de Spark : Spark est un moteur distribué qui a besoin de connaître à l'avance le type exact de chaque colonne. Face à une colonne remplie de dictionnaires {"a": {"b": 1}}, il ne sait pas l'inférer et plante avec l'erreur CANNOT_INFER_TYPE_FOR_FIELD.

La solution (Pattern "Raw as String") : On ne détruit pas la donnée. On utilise json.dumps() pour transformer l'objet complexe en une simple chaîne de caractères (String). Spark stocke ce texte sans broncher.

Les exemples du projet :

geo_shape (Bassins de vie) : Transformé en texte.

dimensions et measures (Filosofi) : Sérialisés en JSON.

adresseEtablissement et periodesEtablissement (Sirene) : Aplatis en texte.

La suite logique : C'est la couche Silver qui utilisera from_json (ou json.loads en Pandas) pour re-créer les vraies colonnes.

🛡️ 4. Le "Fail-Fast" et la Robustesse des Appels API
Un bon script d'ingestion ne doit pas tourner en boucle s'il y a un problème.

Timeout Systématique : requests.get(url, timeout=(10, 60)). Si l'API met plus de 10s à répondre (connexion) ou 60s à envoyer les données, on coupe. Cela évite de bloquer tout le cluster Spark.

Raise For Status : response.raise_for_status(). Si l'API renvoie une erreur 404 (introuvable) ou 500 (erreur serveur), le script s'arrête immédiatement. Sans ça, on pourrait ingérer une page d'erreur HTML en croyant que c'est de la donnée.

Gestion du Rate Limiting : Les API publiques (INSEE) limitent le nombre de requêtes par minute. D'où l'ajout de time.sleep(2.5) dans nos boucles pour éviter l'erreur 429 (Too Many Requests).

Pagination :

Classique (Bassins) : Avec offset et limit (on saute des lignes).

Curseur (Sirene) : L'API renvoie un jeton (curseurSuivant) pour la page suivante. Indispensable car l'API Sirene bloque la pagination classique au-delà de 10 000 résultats (or on a 165 000 concurrents).

🔐 5. La Sécurité Cloud (Azure Key Vault)
Le problème : L'API Sirene nécessite une clé (API_KEY). Écrire API_KEY = "mon_mot_de_passe" sur GitHub est la pire erreur (les robots volent ces clés en minutes).

La solution : Création d'une ressource Azure Key Vault. La clé est stockée dans un coffre-fort Azure, et Fabric y accède dynamiquement via mssparkutils.credentials.getSecret().

Leçon : C'est le standard Zero Trust. La clé n'existe jamais dans le code source.

📝 6. L'Art du Cadrage (Data Contracts & Documentation)
La documentation dans le Notebook 1 est ce qui permet de construire la Silver sans se perdre.

Cellules Markdown AVANT le code : Décrivent la source, l'objectif métier, les pièges anticipés (ex: la pagination, le GeoJSON). C'est notre check-list.

Cellules Markdown APRÈS le code (REX) : Bilan de ce qui vient d'être fait (volumétrie, anomalies détectées, décisions d'architecture prises). C'est ce qui dira en Silver : "Attention, il y a 78 bassins DROM à exclure".

Le Registre des Sources (sources_registry) : Une table de gouvernance qui garde la trace de l'URL d'origine, de la date d'ingestion (_ingestion_ts) et de la durée de vie de la donnée (TTL). C'est la base de l'auditabilité.

🚧 7. Le Détail des Familles Ingérées (Les Pièges par Source)
Famille A : Bassins de vie (OpenDataSoft) : Le piège était la clé results (pluriel) et les polygones lourds qui nécessitaient une pagination lente (limit=100).

Famille B : Filosofi (API Melodi) : Le piège était le format SDMX (les valeurs cachées dans OBS_VALUE_NIVEAU), le secret statistique (dictionnaires vides {}), le millésime 2023 non comparable aux années précédentes, et la nécessité d'utiliser maxResult au lieu de limit.

Famille C & D : Sirene et GeoSirene :

Sirene : Il faut filtrer sur le SIRET (établissement physique), et non le SIREN (siège social). La syntaxe de filtre periode(...) est complexe. Il faut utiliser les codes NAF (ex: 47.11F pour hypermarché) pour ne pas ramener les stations-service.

GeoSirene : Le piège fatal était les colonnes x_longitude et y_latitude qui contenaient en réalité du Lambert 93 (en mètres), et non des degrés GPS. Il faut utiliser x et y et les convertir avec pyproj en Silver.

🎯 Conclusion : Le Check-up avant la Silver
A la fin de ce Notebook, on a un socle de 8 tables Bronze (Géographie, Socio-démo, Réseau, Concurrence, Population) avec :

Toutes les données brutes (y compris les imbrications JSON en texte).

Les colonnes de traçabilité (_source_url, _ingestion_ts).

Les anomalies connues et documentées (DROM hors BBOX, faux positifs Carrefour, valeurs manquantes Filosofi).

Une architecture sécurisée (Azure Key Vault) et robuste (timeouts, logs).