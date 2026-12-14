# AGENTS.md : M.E.R.L.I.N. (Codex + Claude Code, meme configuration)

> A placer a la racine du depot (`AGENTS.md`). Source unique de verite : `CLAUDE.md`, `PROJECT.md`, `ROADMAP.md`, `.planning/`, `docs/`.
> Ce fichier ne duplique RIEN : il pointe. Si une regle change, on modifie CLAUDE.md, jamais ici.

## 1. Depot
- GitHub : `merlingame-netizen/M.E.R.L.I.N.` (public : AUCUN secret, IP, OCID, token dans un fichier suivi).
- Branche de travail courante cote Claude : `feat/practices-docs` (dernier commit connu : `de9d1385`, registre de continuite / sonde runtime).
- Jeu : Godot 4.6 (GDScript), narration LLM locale (Ollama), cible PS1 druidique celtique.

## 2. Reprendre ou Claude s'est arrete (ordre de lecture obligatoire)
1. `git fetch && git log --oneline -15` sur la branche courante.
2. `CLAUDE.md` (regles obligatoires), puis `PROJECT.md`, `ROADMAP.md`.
3. `progress.md` (journal des sessions, la plus recente en haut), `task_plan.md`, `findings.md`.
4. `.planning/` et `memory/*.md` (`merlin__context.md`, `_shared__context.md`, `_shared__decisions.md`).
5. `docs/70_graphic/VISUAL_DIRECTION_v3.md` (direction artistique) et `docs/GAME_DESIGN_BIBLE.md` (section 9 = architecture LLM).
Ne rien supposer : si le journal et le code divergent, le code fait foi, signale l'ecart dans `progress.md`.

## 3. Regles identiques pour les deux agents (extraites de CLAUDE.md)
- Avant tout test : `.\validate.bat` (parse check Godot). Il ne voit pas les erreurs runtime.
- Avant tout commit touchant le flow demo : smoke runtime par scene (`python tools/cli.py godot smoke --scene res://scenes/<X>.tscn --duration N`). Pass = `passed=true`, `script_errors=[]`, `exit_code=0`.
- Plus de 2 etapes : mettre a jour `task_plan.md`, `progress.md` apres chaque phase, `findings.md` pour les erreurs.
- Commits : `type: description [AI-assisted]`. Pas de `--no-verify`, pas de push force.
- Le jeu ne tourne jamais en compute serveur sur les VM (dev uniquement). Mode LLM strict : pas de fallback silencieux.
- Pas de tiret cadratin. Francais pour docs et commits, accents corrects.

## 4. Protocole de coexistence (JAMAIS en parallele)
Un seul agent ecrit a la fois. Verrou = fichier `.agent-lock` a la racine (gitignore) : `{"agent":"codex|claude","since":"ISO","branch":"..."}`.
- Prise de relais : verifier que `.agent-lock` est absent ou perime (>2 h) ; `git pull --rebase` ; ecrire le verrou.
- Fin de session OBLIGATOIRE : `validate.bat` OK, commit + push, ajouter une entree en tete de `progress.md` (agent, date, fait, reste, prochaine action), supprimer `.agent-lock`.
- Branches : chaque agent travaille sur la branche courante a tour de role, pas de branche parallele. Si un conflit apparait, s'arreter et le signaler a Maxime.
- Memoire de projet : `memory/*.md` et `progress.md` sont communs ; ne pas creer de notes propres a un agent.

## 5. Acces a la VM `merlin-arm-a1` (Oracle, eu-paris-1)
- Oracle Linux 9.8 ARM, 4 OCPU / 24 Go, hostname `merlinarma1`. Hebergee : Godot 4.6, Ollama (Gemma 4), Docker, session Claude "MERLIN VM" (tmux socket `merlin`, session `vm`, dossier `/var/lib/ocarun/canon`).
- Hote et cle : variables d'environnement Codex `MERLIN_SSH_HOST` et `MERLIN_SSH_KEY` (jamais dans le depot).
- Connexion : `ssh -i <cle> -o StrictHostKeyChecking=accept-new ocarun@$MERLIN_SSH_HOST`.
- Meme depot sur la VM : `/var/lib/ocarun/canon` (meme branche, memes regles). Toujours `git pull --rebase` avant d'ecrire, `git push` avant de rendre la main.
- Pas de sudo. Ne jamais arreter la session tmux `vm` de Claude ni toucher a `/var/lib/ocarun/.claude`.
- Verification d'acces : `hostname` doit repondre `merlinarma1`.

## 6. Interdits
- Pas de secret dans un fichier suivi. Pas de DROP/DELETE/rm -rf sans accord de Maxime.
- Pas de nouvelle config d'agent divergente : outils, hooks et skills de Claude restent dans `.claude/`, Codex lit les memes fichiers via ce `AGENTS.md`.
