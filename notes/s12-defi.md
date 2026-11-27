# Session 12 - Défi

1. Pourquoi role n'est-il pas dans #[Fillable], et comment votre contrôleur le modifie-t-il quand même ?
Le rôle ne doit jamais pouvoir être affecté depuis une entrée utilisateur générique. Le contrôleur valide une valeur autorisée, vérifie la policy, puis affecte explicitement $user->role et enregistre le modèle.

2. Pourquoi le callback de Gate::before doit-il renvoyer null, et non false, pour un auteur ?
false est un refus définitif qui empêcherait les règles normales de s'exécuter. null signifie que le callback ne tranche pas et laisse Laravel vérifier le Gate ou la Policy de la capacité demandée.
