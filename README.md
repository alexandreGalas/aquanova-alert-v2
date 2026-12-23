# Alerte séances Aquanova

Ce petit programme vérifie toutes les 30 minutes en journée les pages de réservation
d'Aquanova America. Dès que le planning d'une nouvelle semaine est mis en ligne,
il envoie une **notification sur le téléphone** : « Nouveau planning disponible ».
Toucher la notification ouvre la page de réservation de la semaine.

Il tourne gratuitement sur les serveurs de GitHub : l'ordinateur peut rester éteint.

---

## Sur le téléphone (1 minute)

1. Installer l'app gratuite **ntfy** (App Store ou Google Play).
2. Toucher **+** (« S'abonner à un sujet »), garder le serveur `ntfy.sh` et taper
   le nom du canal (communiqué à l'installation, de la forme `aquanova-xxxxxxxx…`).
3. Autoriser les notifications quand l'app le demande.

Aucun compte n'est nécessaire.

## Sur GitHub

Le nom du canal est calculé à partir du secret `MAIL_TO` (onglet **Settings** →
**Secrets and variables** → **Actions**). On peut aussi le choisir soi-même avec un
secret `NTFY_TOPIC` : un nom long et difficile à deviner, car toute personne qui le
connaît peut s'y abonner.

### Tester

**Actions** → **Surveillance des séances** → **Run workflow** → mode `test`.
Une notification « ✅ Alerte Aquanova : test » arrive dans l'app ntfy.

## Déclencheur fiable (indispensable, 5 minutes)

Le minuteur de GitHub ne garantit pas les horaires : en pratique il ne lance que
2 à 3 vérifications par jour au lieu de 48. Il ne sert que de secours. Le service gratuit
https://cron-job.org lance les vérifications à l'heure.

1. **Créer un jeton GitHub** : photo de profil → **Settings** → **Developer settings** →
   **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
   - Expiration : 1 an (noter la date, il faudra le renouveler).
   - Repository access : **Only select repositories** → `aquanova-alert-v2`.
   - Repository permissions : **Actions** → **Read and write**, rien d'autre.
2. **Créer une tâche sur cron-job.org** :
   - URL : `https://api.github.com/repos/alexandreGalas/aquanova-alert-v2/actions/workflows/surveillance.yml/dispatches`
   - Horaire : tous les jours, heures 7 à 22, minutes 7 et 37, fuseau `Europe/Paris`.
   - Méthode : `POST`
   - En-têtes :
     - `Authorization` : `Bearer LE_JETON`
     - `Accept` : `application/vnd.github+json`
     - `X-GitHub-Api-Version` : `2022-11-28`
     - `Content-Type` : `application/json`
   - Corps : `{"ref":"main","inputs":{"mode":"normal"}}`
   - Activer le mail d'avertissement en cas d'échec.
3. **Vérifier** : lancer un essai depuis cron-job.org. La réponse attendue est `204`, et une
   exécution « workflow_dispatch » apparaît dans l'onglet **Actions**.

Le jeton ne doit être collé que dans cron-job.org, jamais dans ce dépôt, qui est public.

---

## Option : recevoir aussi un mail (Gmail)

Si les secrets `SMTP_USER` (adresse Gmail) et `SMTP_PASSWORD` (mot de passe
d'application de 16 lettres, https://myaccount.google.com/apppasswords) existent, un
mail est envoyé à `MAIL_TO` en plus de la notification. S'il échoue, la notification
part quand même.

## Option : surveiller une semaine précise

Le programme lit déjà les 5 premières semaines affichées par le site.
Pour forcer une semaine : onglet **Variables** → `PERIODES` = le numéro après
`periode=` dans l'adresse de la page (ex. `311502`).

---

## Bon à savoir

- **Quand une alerte est envoyée** : quand une semaine atteint 20 séances (quelques
  activités bien-être sont souvent publiées en avance ; le vrai planning en compte 60 à 70).
  Le seuil se change avec la variable `SEUIL_PLANNING`. Chaque semaine ne déclenche qu'une seule alerte, même si des séances y sont
  ajoutées ensuite. Les semaines déjà publiées au moment de l'installation ne
  déclenchent pas d'alerte.
- **Si le site change ou tombe en panne** plusieurs heures, une alerte « ⚠️ Alerte
  Aquanova en panne » est envoyée une seule fois.
- **Délai** : environ 30 minutes en journée avec cron-job.org ; un planning publié la nuit est
  signalé vers 7h. Sans cron-job.org, le délai peut dépasser 12 heures.
- **Coût** : gratuit.
- **Mettre en pause** : onglet Actions → Surveillance des séances → **⋯** → **Disable workflow**,
  et désactiver aussi la tâche sur cron-job.org.
- **Changer la fréquence** : l'horaire de la tâche sur cron-job.org.
  Éviter de vérifier plus souvent : le site interdit les robots dans ses conditions
  d'utilisation, donc mieux vaut rester discret et réserver cet outil à un usage personnel.
