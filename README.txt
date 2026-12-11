REVIVAL TECH — GUIDE DE MODIFICATION ET MISE EN LIGNE
====================================================

Fichiers
--------
- index.html : page d'accueil, services, tarifs, modalités et contact.
- style.css : couleurs, typographie, mise en page et responsive.
- script.js : menu mobile, année du pied de page et formulaire e-mail.
- mentions-legales.html : mentions à personnaliser avant publication.

À CONFIRMER / REMPLACER AVANT PUBLICATION
-----------------------------------------
1. Identité légale : remplacez [Nom et prénom de l'entrepreneur], le numéro
   SIRET et les autres champs [À COMPLÉTER] dans les deux pages. Complétez
   les coordonnées légales de l'hébergeur réellement choisi.
2. E-mail provisoire : remplacez contact@votredomaine.fr dans index.html,
   mentions-legales.html et script.js, y compris le JSON-LD et les balises
   Open Graph de l'accueil. Vérifiez le lien mailto après modification.
3. Tarifs : les exemples visibles « À partir de XX € » et « Gratuit » pour
   le diagnostic sont des placeholders indicatifs, à confirmer avant mise
   en ligne. Validez chaque montant et ses conditions, puis mettez à jour
   les commentaires de repérage dans index.html et cette note. Le diagnostic
   gratuit est spécifiquement à confirmer. Ne publiez pas de montants
   provisoires comme tarifs définitifs.
4. L'adresse postale et le téléphone sont déjà intégrés. Confirmez qu'ils
   sont exacts. Le site précise prise en charge uniquement sur rendez-vous.
5. Le formulaire est un mailto : il ouvre le logiciel de messagerie de la
   personne et ne garantit pas l'envoi. Pour recevoir les formulaires sans
   logiciel e-mail, remplacez ce mécanisme par un endpoint fiable (par exemple
   Formspree ou Netlify Forms), vérifiez son fonctionnement et adaptez la
   notice RGPD avant activation. Ne laissez pas un endpoint fictif.
6. Témoignages : aucun n'est publié. Un bloc commenté est réservé à un ajout
   ultérieur, uniquement avec des avis authentiques et les accords requis.

Changer l'apparence
-------------------
Modifiez les variables de couleur au début de style.css (--navy, --cream,
--orange) pour ajuster la palette. Les textes, coordonnées, prix et icônes
SVG sont éditables directement dans index.html. Le dessin du circuit est
un SVG inline ; aucune photo ni bibliothèque externe n'est utilisée.

Préparer les fichiers
---------------------
Conservez index.html, style.css et script.js dans le même dossier, avec
mentions-legales.html au même niveau. Testez index.html localement dans un
navigateur (un serveur local est préférable pour tester le comportement).

Déployer avec un domaine OVH
----------------------------
Option A — OVHcloud Web Hosting :
- Activez l'hébergement et le domaine dans votre espace client OVHcloud.
- Envoyez les cinq fichiers dans le répertoire web/public_html indiqué par
  OVH (FTP/SFTP ou gestionnaire de fichiers). index.html doit être à la
  racine publiée. Activez/configurez le certificat HTTPS dans l'espace client.
- Si les DNS OVH sont utilisés, suivez la configuration recommandée par
  OVH pour rattacher le domaine à l'hébergement ; ne remplacez pas les
  serveurs DNS sans avoir prévu les autres services du domaine.

Option B — Netlify :
- Créez un site en déployant le dossier contenant les fichiers statiques.
  Aucun build ni commande de compilation n'est nécessaire.
- Dans Netlify, Domain management, ajoutez votre domaine personnalisé OVH
  (racine et www si souhaité), puis suivez les valeurs DNS affichées par
  Netlify pour CE site et vérifiez le domaine dans le tableau de bord.

Option C — Cloudflare Pages :
- Créez un projet Pages par téléversement du dossier ou via un dépôt. Pour
  un site statique sans framework, configurez la sortie à la racine du
  projet ; aucune commande de build n'est requise.
- Ajoutez le domaine personnalisé dans Pages > Custom domains avant de
  modifier les DNS. Pour un domaine racine, Cloudflare peut demander de
  déléguer les serveurs DNS du domaine à Cloudflare. Pour un sous-domaine,
  utilisez exactement le CNAME fourni par Pages.

DNS OVH : principes généraux
----------------------------
Dans Zone DNS de l'espace OVH, les noms et cibles exacts dépendent de
l'hébergeur et du domaine. Pour un domaine racine (ex. votredomaine.fr),
un enregistrement A pointe vers l'adresse IPv4 fournie par l'hébergeur.
Pour www, un CNAME peut pointer vers la cible canonique fournie par
l'hébergeur. Netlify et Cloudflare peuvent fournir des cibles ou méthodes
spécifiques (plusieurs IP, vérifications, proxy ou délégation DNS) : suivez
leur configuration actuelle, pas une valeur générique. Évitez un CNAME
sur le domaine racine si le fournisseur DNS ne prend pas en charge
l'aplatissement/alias. Supprimez ou corrigez les anciens enregistrements
A/AAAA/CNAME contradictoires, mais ne touchez pas aux enregistrements MX
et TXT liés aux e-mails. Prévoyez la propagation DNS et vérifiez ensuite
le HTTPS et les variantes domaine/www.

Ce guide est général : les panneaux et cibles DNS des hébergeurs peuvent
changer. Utilisez les instructions de l'hébergeur sélectionné au moment du
déploiement.
