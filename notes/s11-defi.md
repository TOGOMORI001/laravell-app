# Session 11 - Défi

/mes-articles ne montre que mes articles, brouillons compris : oui
Un visiteur qui ouvre /mes-articles arrive sur /connexion : oui
Le cookie remember_web_ apparaît quand la case est cochée : oui
Les deux nouveaux tests passent et php artisan test est vert : oui

Pourquoi partir de $request->user()->posts() plutôt que de Post::where('user_id', $request->user()->id) ?
La relation limite la requête à l'utilisateur authentifié sans faire confiance à un identifiant fourni par le formulaire ou l'URL.

Pourquoi la case remember ne doit-elle pas être dans le tableau passé à Auth::attempt() ?
Auth::attempt() traite les clés comme des colonnes à rechercher. La table users n'a pas de colonne remember ; la case est donc passée séparément comme second argument booléen.
