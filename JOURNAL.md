| Date | Question posée | Ce que tu as retenu | Ce que tu as écrit toi-même |
|------|----------------|---------------------|-----------------------------|
| 16/11 | Comment écrire `ArticleCard` et l'utiliser dans `Accueil` ? | Un composant est un bloc réutilisable qui reçoit des données (`props`) et s'exporte avec `export default`. | J'ai créé `ArticleCard.jsx` et affiché les trois premiers articles de test sur `Accueil.jsx`. |
| 23/11 | Comment afficher une liste avec `.map()` et filtrer avec une recherche ? | `.map()` génère une carte par élément avec une `key`, et `useState` garde le texte de recherche pour filtrer la liste. | J'ai écrit `ListeArticles.jsx`, `BarreRecherche.jsx` et le filtre sur `Articles.jsx`. |
| 28/11 | *(Avec l'IA — Étape 4)* Comment charger les données de l'API avec `fetch` et gérer chargement et erreur ? | `useEffect` lance `fetch` au chargement ; on gère les données, l'état de chargement et le message d'erreur si la requête échoue. | J'ai ajouté les appels `fetch` et `EtatRequete.jsx` sur les pages avec l'aide de l'IA. |
| 29/11 | *(Avec l'IA — Étape 5)* Comment relier les pages avec React Router et partager les favoris ? | `LayoutPrincipal` affiche la navigation et `<Outlet />`, et `useOutletContext()` partage les favoris sans les dupliquer. | J'ai configuré `LayoutPrincipal.jsx`, les routes et le partage des favoris avec l'aide de l'IA. |
| 29/11 | Pourquoi mon `git clone` échoue ? | La commande doit tenir sur une seule ligne. | J'ai retapé la commande. |
| 29/11 | Erreur `useLocation` | Un seul import pour React Router dans `src/` : `"react-router"`. | J'ai corrigé l'import. |
| 29/11 | Erreur `<!doctype is not valid JSON` | Mauvaise URL : le serveur renvoie du HTML au lieu de JSON. | J'ai utilisé `API_URL`. |
| 30/11 | Comment avoir un design bleu nuit propre et garder chaque page à sa place ? | Les variables CSS gardent les mêmes couleurs ; l'accueil montre les derniers articles, la recherche va sur `Articles`, et les commentaires sur l'article. | J'ai mis à jour le CSS, nettoyé `Accueil.jsx` et vérifié les classes de navigation. |

### Trois complications rencontrées et comment je les ai résolues

* **Logo géant qui décalait les liens de navigation** : l'image du logo s'étirait et poussait le menu en dessous ; j'ai ajouté les classes `nav`, `nav__interieur`, `nav__logo` et `nav__liens` avec `height: 30px; width: auto;`.
* **Recherche placée sur l'accueil et modifications automatiques dans l'éditeur** : j'ai désactivé l'agent dans VS Code, fait un `git commit` de sauvegarde, puis remis `Accueil.jsx` à son rôle d'affichage des derniers articles.
* **Erreurs d'imports (`react-router-dom` et chemins de fichiers)** : j'ai uniformisé les imports sur `react-router` (en gardant `react-router/dom` dans `main.jsx`) et corrigé les chemins vers `../components/` et `../donnees-test`.