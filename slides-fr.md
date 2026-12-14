---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: Chercheur, un métier en pleine mutation
info: |
  ## Démo : review de papier assistée par IA
  Claude Code + Skills académiques + ILaaS — cloud souverain de l'ESR
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
colorSchema: light
highlighter: shiki
mdc: true
pdf: true
export: true
download: true
transition: slide-left
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
# duration of the presentation
duration: 35min
layout: cover
---
# Un voyage au coeur de la vie de laboratoire

## L’IA arrête de "*simplement répondre*". Elle agit, calcule, fabrique des hypothèses, des plans d'expériences ...

*De RAGaRenn vers ILaaS : expérimenter au sein du cloud fédéré de l'ESR*

<div class="pt-12">
<span class="px-2 py-1 rounded">
Démo live
</span>
</div>

<!-- Notes : Accueil. Le titre est volontairement large : c'est le constat de départ. La présentation elle-même est un bout de la démonstration (Slidev + agents, rédigée avec un modèle hébergé sur ILaaS). -->

---
layout: center
---

# Au programme
0. **Disclaimer** 
1. **Quelques rappels sur l'agentique**  — L’IA arrête de simplement répondre. Elle agit, calcule, fabrique des hypothèses, des plans d'expériences ...
2. **Une première démo**
3. **Une trajectoire pour l'ESR** — de RAGaRenn à la fédération ILaaS
     -  Le principe:  votre harnais, vos outils, vos données chez vous, le cerveau dans un cloud souverain
4. **Une seconde démo** — la review d'un article de recherche *(live)*
5. **Ce que ça change** pour l'ESR
6. **Tout cela est-il bien raisonnable ?**
7. **Et maintenant ?**

<!-- Notes : Annoncer qu'on garde la partie technique brève et qu'on se concentre sur le sens. -->


---
layout: image-right
image: /img/olivierbarais.png
---

# Olivier Barais

**Prof. @Univ. Rennes — IRISA/INRIA**  [🌐](https://olivier.barais.fr)


## Mes domaines d'expertise

- 🔒 Secure Software Supply Chain
- 🏗️ Dynamic software architecture
- 🧩 Software language engineering
- 🌐 Distributed systems
- ☁️ Cloud computing
- 📐 Model-driven engineering





---
layout: default
---

<div class="slide-flex">

  <div class="flex-photo-side">
    <img src="/img/notanai.png" class="flex-photo" alt="Olivier Barais en mode flex" />
  </div>

  <div class="flex-text">

# ~~AI~~ Researcher ?


> ⚠️ **Je ne suis pas un chercheur en IA.**

Mes travaux portent sur l'ingénierie logicielle, pas sur l'IA :

- 🔒 Secure Software Supply Chain
- 🏗️ Dynamic software architecture
- 🧩 Software language engineering
- 🌐 Distributed systems
- ☁️ Cloud computing
- 📐 Model-driven engineering
- 🏴󠁵󠁳󠁩󠁡󠁿 ~~IA…~~


</div>
</div>

<style>
del { color: red; text-decoration-thickness: 3px; }
.image-left-container .slidev-layout { background: #fafafa; }

  .slide-flex {
    display: flex;
    align-items: center;        /* centrage vertical */
    justify-content: space-between;
    gap: 2rem;
    height: 100%;
  }
  .flex-photo-side {
    width: 40%;                 /* même proportion que le layout image-left */
    flex-shrink: 0;
  }
  .flex-photo {
    width: 100%;                /* -> on voit toute la largeur de l'image */
    height: auto;               /* hauteur automatique, PAS toute la hauteur */
    max-height: 65vh;           /* limite facultative pour rester compact */
    object-fit: contain;        /* garantit aucune coupure */
    border-radius: 12px;
    box-shadow: 0 8px 20px rgba(0,0,0,0.2);
  }
  .flex-text {
    width: 55%;
  }

</style>








---
layout: two-cols-header
---

# 2. Du Chatbot à l'Agent

La rupture fondamentale : **parler vs agir**.

::left::
### Le Chatbot (Passif)
- **Rôle :** Conseiller, rédacteur, synthétiseur
- **Entrée :** Texte pur (le prompt)
- **Sortie :** Texte pur (la complétion)
- **Monde extérieur :** Hermétique, aucun impact
- **Limites :** 
  - Ne sait pas ce qui s'est passé il y a 5 min
  - Ne peut pas réserver un billet ou fermer un ticket GitHub

::right::
<div class="ml-4">

### L'Agent (Actif)
- **Rôle :** Opérateur orienté vers un **objectif**
- **Actions :** Dispose d'**effets de bord**
  - Lit une base de données
  - Écrit un fichier sur disque
  - Appelle une API de paiement
- **Rétroaction :** Observe le résultat de son action et corrige sa trajectoire en cas d'erreur

</div>

---
layout: default
---

# 2.1. Vue d'ensemble : Les 5 piliers de l'agent

Un agent n'est pas un bloc monolithique, mais un assemblage de 5 composants interconnectés :

<div class="mt-4 flex justify-center">

```mermaid {scale: 0.75}
graph LR
    subgraph AGENT ["Système Agentique"]
        G[🎯 But / Objectif] --> B[🧠 Cerveau : LLM]
        M[(💾 Mémoire)] <--> B
        B <--> T[🛠️ Outils / Tools]
    end
    T <--> E[🌍 Monde Extérieur / APIs / OS]
    
    style B fill:#0d9488,stroke:#14b8a6,stroke-width:2px,color:#fff
    style AGENT fill:#f8fafc,stroke:#cbd5e1,stroke-width:1px
    style G fill:#f1f5f9,stroke:#94a3b8,color:#000
    style M fill:#f1f5f9,stroke:#94a3b8,color:#000
    style T fill:#f1f5f9,stroke:#94a3b8,color:#000
    style E fill:#e2e8f0,stroke:#64748b,color:#000
```

</div>

<div class="grid grid-cols-5 gap-2 mt-6 text-center text-xs">
  <div class="p-2 border rounded bg-gray-50 dark:bg-gray-800"><b>1. Le But</b><br/>La mission & ses critères de succès</div>
  <div class="p-2 border rounded bg-teal-50 dark:bg-teal-950 font-bold border-teal-500">2. Le Cerveau<br/>Raisonnement & planification</div>
  <div class="p-2 border rounded bg-gray-50 dark:bg-gray-800"><b>3. Les Outils</b><br/>Capacité d'agir et d'observer</div>
  <div class="p-2 border rounded bg-gray-50 dark:bg-gray-800"><b>4. La Mémoire</b><br/>Court terme vs Long terme</div>
  <div class="p-2 border rounded bg-gray-50 dark:bg-gray-800"><b>5. La Boucle</b><br/>Percevoir ➔ Décider ➔ Agir</div>
</div>

---
layout: two-cols-header
---

# 2.2. Le Cerveau : Le LLM comme moteur cognitif

Dans l'agent, le LLM n'est pas utilisé pour sa "culture", mais comme **orchestrateur**.

::left::
### Ses responsabilités :
- **Compréhension d'intention :** Traduire un besoin flou en action précise.
- **Planification (Task Planning) :** Décomposer un problème complexe en étapes séquentielles.
- **Sélection d'outils :** Choisir *quel* outil appeler avec *quels* paramètres formels.
- **Auto-évaluation :** Juger si l'observation reçue résout le problème ou s'il faut changer de stratégie.

::right::
<div class="ml-4 p-4 rounded-xl border border-teal-500/30 bg-teal-50 dark:bg-teal-950">
  <div class="font-bold text-teal-600 mb-2">Le bon modèle pour le bon rôle</div>
  <p class="text-xs text-gray-600 dark:text-gray-300 leading-relaxed">
    Tous les modèles ne font pas de bons "cerveaux" d'agents :
  </p>
  <ul class="text-xs mt-2 space-y-2">
    <li><b>Modèles rapides (ex. Haiku, GPT-4o-mini) :</b> très bons pour les sous-tâches simples (extraction, résumé d'un outil).</li>
    <li><b>Modèles de raisonnement (<i>ex.</i> o1, R1, Sonnet, (coûteux)) :</b> indispensables pour l'orchestration principale, le backtracking et la détection d'erreurs d'exécution.</li>
  </ul>
</div>

---
layout: default
---

# 2.3. Les Mains et les Sens : Les Outils (Tools)

Sans outils, un LLM n'a aucun effet de bord. Les outils transforment une intention en calcul déterministe.

<div class="grid grid-cols-4 gap-4 mt-6 text-xs">
  <div class="p-3 border rounded bg-gray-50 dark:bg-gray-800">
    <div class="font-bold text-teal-600 text-sm mb-1">🌐 Recherche Web & Scraping</div>
    Accès à l'information en temps réel, documentation technique fraîche, vérification de faits.
    <div class="mt-2 text-gray-400 font-mono text-[10px]">Tavily, Perplexity API, Playwright</div>
  </div>
  <div class="p-3 border rounded bg-gray-50 dark:bg-gray-800">
    <div class="font-bold text-teal-600 text-sm mb-1">💻 Interpréteur de code</div>
    Exécution sandboxée de code généré pour faire des calculs précis, manipuler des fichiers ou tracer des graphes.
    <div class="mt-2 text-gray-400 font-mono text-[10px]">Python REPL, E2B, Docker sandbox</div>
  </div>
  <div class="p-3 border rounded bg-gray-50 dark:bg-gray-800">
    <div class="font-bold text-teal-600 text-sm mb-1">🗄️ Accès Données / SQL</div>
    Interrogation de bases relationnelles ou d'APIs métiers internes (CRM, ERP, Jira).
    <div class="mt-2 text-gray-400 font-mono text-[10px]">Text-to-SQL, GraphQL, REST connectors</div>
  </div>
  <div class="p-3 border rounded bg-gray-50 dark:bg-gray-800">
    <div class="font-bold text-teal-600 text-sm mb-1">🔌 Connecteurs Système</div>
    Intéraction directe avec le système de fichiers, git, ou l'envoi d'e-mails.
    <div class="mt-2 text-gray-400 font-mono text-[10px]">MCP Servers, Bash CLI, GitHub API</div>
  </div>
</div>

<div class="mt-6 p-3 bg-amber-50 dark:bg-amber-950 border border-amber-400 rounded text-xs">
  ⚠️ <b>Règle de conception (heuristique) :</b> En prompting direct (toutes les signatures d'outils dans le contexte), visez moins de <b>10-15 outils par agent</b> : au-delà, le taux d'erreur de sélection grimpe. Si vous devez exposer bien plus d'outils, ne gonflez pas le contexte : adossez un <b>retriever d'outils</b> (sous-ensemble pertinent sélectionné par recherche avant l'appel LLM) — on tient alors des catalogues de plusieurs centaines d'outils.
</div>

---
layout: two-cols-header
---

# 2.4. Zoom Protocole : MCP (Model Context Protocol)

Comment éviter l'enfer d'intégration des $N$ modèles avec les $M$ outils ?

::left::

<div>

### Le standard ouvert (Anthropic, 2024)
- **Le problème historique :** Chaque framework (LangChain, LlamaIndex, CrewAI) réécrivait ses propres connecteurs Jira, GitHub, Postgres...
- **La solution MCP :** Le « port USB-C » de l'IA. Un protocole universel basé sur **JSON-RPC 2.0**.
- **Les primitives de base d'un serveur MCP :**
  - 🛠️ **Tools :** Fonctions exécutables par le modèle (*actions*)
  - 📄 **Resources :** Données en lecture seule (*contexte, logs, fichiers*)
  - 💬 **Prompts :** Modèles d'instructions pré-paramétrés
  - 🤖 **Sampling :** le serveur peut aussi demander une inférence LLM au client
</div>

> ⚠️ *Précision : protocole open-source (Anthropic, 2024), pas une norme d'organisme de standardisation (IETF/W3C). L'écosystème évolue vite : interopérabilité agent↔agent via A2A (2025).*



::right::


```mermaid
graph TD
    subgraph CLIENT ["Hôte / Client Agent"]
        LLM[Agent / IDE / Claude Desktop]
    end

    subgraph PROTOCOL ["Protocole MCP (JSON-RPC)"]
        direction TB
        LLM <-->|Découverte & Appels| S1[Serveur MCP GitHub]
        LLM <-->|Découverte & Appels| S2[Serveur MCP Postgres]
        LLM <-->|Découverte & Appels| S3[Serveur MCP Fichiers Locaux]
    end

    style CLIENT fill:#f8fafc,stroke:#94a3b8
    style PROTOCOL fill:#f0fdfa,stroke:#0d9488
    style LLM fill:#0d9488,color:#fff
```

<div class="mt-2 p-2 bg-teal-50 dark:bg-teal-950 border border-teal-500/40 rounded text-[11px] text-gray-600 dark:text-gray-300">
  💡 <b>Bénéfice :</b> Vous développez un serveur MCP pour votre outil interne <i>une seule fois</i>, et il devient instantanément utilisable par n'importe quel agent ou IDE compatible.

</div>
<style>
li {
  font-size: 0.85em;
}
</style>


---
layout: default
---

# 2.5. Les Skills (Agent Skills) : la mémoire procédurale

Les Skills ne connectent pas un agent à des outils : ils lui apprennent **comment faire son travail**. Lancés par Anthropic en octobre 2025, publiés en **standard ouvert le 18 déc. 2025** (agentskills.io), aujourd'hui supportés par **40+ produits** (Claude Code, Copilot, pi.dev, Opencode, Hermes, VS Code, Codex, Cursor, Gemini CLI…).

<div class="grid grid-cols-2 gap-6 mt-4 text-xs">

<div class="p-4 border rounded-xl bg-gray-50 dark:bg-gray-800">

### Principe

- Un **Skill = un dossier** contenant un fichier **`SKILL.md`** (frontmatter YAML `name` + `description`, puis des instructions Markdown) + scripts, références et assets optionnels.
- **Chargement progressif :** au démarrage, l'agent ne charge que le **frontmatter** (≈ 100 tokens par Skill). Les instructions complètes ne sont lues que **si la demande de l'utilisateur « matche » la description**.
- ➜ On peut installer des dizaines de Skills **à coût de contexte quasi nul**.

### Où les ranger
- `.claude/skills/`, `.github/skills/`, `.agents/skills/`
- Commités dans le repo git → **partage d'équipe immédiat, versionnés**.

</div>

<div class="p-1 border-1 border-sky-500 rounded-xl bg-sky-50 dark:bg-sky-950">

### La différence avec MCP (à retenir)

<table class="text-xs w-full">
  <thead>
    <tr class="border-b">
      <th class="text-left py-1">Primitive</th>
      <th class="text-left py-1">Rôle</th>
      <th class="text-left py-1">Coût de contexte</th>
    </tr>
  </thead>
  <tbody>
    <tr class="border-b">
      <td class="py-1 font-bold">Skills</td>
      <td class="py-1">Savoir-faire procédural (comment faire)</td>
      <td class="py-1">≈ 0 token au repos, chargé à la demande</td>
    </tr>
    <tr class="border-b">
      <td class="py-1 font-bold">MCP</td>
      <td class="py-1">Connectivité externe (outils, données, APIs)</td>
      <td class="py-1">Lourd : ~55k tokens pour 5 serveurs / 58 outils (avant <i>tool search</i> −85 %)</td>
    </tr>
    <tr>
      <td class="py-1 font-bold">CLAUDE.md</td>
      <td class="py-1">Contexte permanent (chargé à chaque session)</td>
      <td class="py-1">Toujours chargé → à garder court</td>
    </tr>
  </tbody>
</table>

### Ils se composent
Un Skill peut <b>pilotater un serveur MCP</b> : définir quels outils appeler, dans quel ordre et avec quelles vérifications intercalées (référence par nom complet, ex. `BigQuery:bigquery_schema`).

</div>

</div>


<style>
h3 {
  font-size:1.4em;
}
p{
  margin-top:0em;
  margin-bottom:0em;
  font-size:0.85em;
}
td {
  padding-top:0.5em;
  padding-bottom:0.5em;
}
  </style>




---
layout: default
---

# 2.5. Écrire un Skill : anatomie d'un `SKILL.md`

La **description** est la clé de routage : c'est sur elle seule que l'agent décide de charger le Skill. Elle doit décrire *ce que fait* le Skill **et** *quand l'utiliser*, à la 3ᵉ personne, avec le vocabulaire que tape réellement l'utilisateur.

<div class="grid grid-cols-2 gap-6 mt-4 items-start">

<div class="p-3 bg-gray-900 text-gray-100 rounded-lg font-mono text-[11px] leading-relaxed overflow-auto">

<div class="text-sky-400 font-bold">// .claude/skills/document-academique/SKILL.md</div>
--<br/>
name: document-academique<br/>
description: Rédiger et mettre en forme un document <br/>
&nbsp;&nbsp;pédagogique (capsule, cours, mémoire) aux normes<br/>
&nbsp;&nbsp;de l'université. À utiliser dès qu'un fichier .md<br/>
&nbsp;&nbsp;de cours, une synthèse ou une soutenance est<br/>
&nbsp;&nbsp;demandé(e).<br/>
allowed-tools: Bash Read Write<br/>
--<br/>
<br/>
# Rédaction d'un document académique<br/>
1. Lire le référentiel de style : `references/style-guide.md`.<br/>
2. Récupérer le plan thématique dans `references/plan.md`.<br/>
3. Structurer : intro ➔ 3 parties ➔ synthèse ➔ quiz.<br/>
4. Respecter le vocabulaire du domaine (pas de marketing).<br/>
5. Terminer par un appel à « vérification factuelle ».<br/>

<div class="text-sky-400 font-bold">// references/style-guide.md (chargé à la demande)</div>
Capsule ≤ 12 min, slides ≤ 15, code doit être exécutable…

</div>

<div class="text-xs space-y-2">

<div class="p-3 border rounded bg-gray-50 dark:bg-gray-800">
  <b>✍️ Bonnes pratiques</b>
  <ul class="mt-1 space-y-1">
    <li>Garde un corps <b>< 500 lignes / ~5 000 tokens</b> ; découpe le reste en fichiers de référence liés à 1 niveau.</li>
    <li>Restreins avec `allowed-tools` (ex. `Bash Read`) : limite d'écriture = limite de sécurité.</li>
    <li>Partage par versionnement via `.claude/skills/` ; génère le scaffold avec le Skill officiel `skill-creator`.</li>
  </ul>
</div>


</div>

</div>

<style>
h3 {
  font-size:1.4em;
}
p{
  margin-bottom:0em;
  font-size:0.85em;
}
td {
  padding-top:0.5em;
  padding-bottom:0.5em;
}
  </style>

---
layout: default
---

# 2.5. Écrire un Skill : anatomie d'un `SKILL.md`

La **description** est la clé de routage : c'est sur elle seule que l'agent décide de charger le Skill. Elle doit décrire *ce que fait* le Skill **et** *quand l'utiliser*, à la 3ᵉ personne, avec le vocabulaire que tape réellement l'utilisateur.

<div class="grid grid-cols-2 gap-6 mt-4 items-start">

<div class="p-3 bg-gray-900 text-gray-100 rounded-lg font-mono text-[11px] leading-relaxed overflow-auto">

<div class="text-sky-400 font-bold">// .claude/skills/document-academique/SKILL.md</div>
--<br/>
name: document-academique<br/>
description: Rédiger et mettre en forme un document <br/>
&nbsp;&nbsp;pédagogique (capsule, cours, mémoire) aux normes<br/>
&nbsp;&nbsp;de l'université. À utiliser dès qu'un fichier .md<br/>
&nbsp;&nbsp;de cours, une synthèse ou une soutenance est<br/>
&nbsp;&nbsp;demandé(e).<br/>
allowed-tools: Bash Read Write<br/>
--<br/>
<br/>
# Rédaction d'un document académique<br/>
1. Lire le référentiel de style : `references/style-guide.md`.<br/>
2. Récupérer le plan thématique dans `references/plan.md`.<br/>
3. Structurer : intro ➔ 3 parties ➔ synthèse ➔ quiz.<br/>
4. Respecter le vocabulaire du domaine (pas de marketing).<br/>
5. Terminer par un appel à « vérification factuelle ».<br/>

<div class="text-sky-400 font-bold">// references/style-guide.md (chargé à la demande)</div>
Capsule ≤ 12 min, slides ≤ 15, code doit être exécutable…

</div>

<div class="text-xs space-y-2">


<div class="p-3 border-2 border-amber-400 rounded bg-amber-50 dark:bg-amber-950">
  <b>⚠️ Sécurité (chaîne d'approvisionnement)</b>
  <ul class="mt-1 space-y-1">
    <li>Un SKILL.md est du Markdown lisible : **lisez-le avant installation**, auditez les scripts embarqués (appels réseau non documentés, métadonnées auto-déclarées).</li>
    <li>Gardez des garde-fous Hooks `PreToolUse` (bloquer `rm`, `curl | sh`) et un répertoire de travail limité au projet.</li>
    <li>Privilégiez `anthropics/skills` et les éditeurs vérifiés (Vercel, Trail of Bits…).</li>
  </ul>
</div>
<div class="mt-3 p-2 bg-sky-50 dark:bg-sky-950 border border-sky-400/40 rounded text-center text-xs">
  💡 un Skill est un fichier texte <i>souverain, portable, versionné</i>, il fonctionne avec 40+ agents, chez nous comme dans le cloud.  <BR/>
  C'est notre « procédure métier » partagée.
</div>

</div>

</div>


<style>
h3 {
  font-size:1.4em;
}
p{
  margin-bottom:0em;
  font-size:0.85em;
}
td {
  padding-top:0.5em;
  padding-bottom:0.5em;
}
  </style>



---
layout: default
---

# 2.6. Le Harnais (Harness) : L'armure de l'agent

<div class="text-teal-600 font-semibold mb-1">
  « On ne lâche jamais un LLM nu dans la nature : on l'enferme dans un harnais logiciel strict. »
</div>

Le **harnais** est le cadre logiciel déterministe qui pilote, bride et surveille l'agent pendant son cycle de vie. Il remplit deux fonctions vitales :

<div class="grid grid-cols-2 gap-2 mt-1 text-xs">

<div class="p-2 border-2 border-teal-500 rounded-xl bg-teal-50 dark:bg-teal-950">
  <div class="font-bold text-sm text-teal-600 mb-1">🛡️ 1. Le Harnais d'Exécution (Runtime)</div>
  <div class="text-gray-500 mb-3 italic">Garantir la sécurité et la stabilité en production</div>

  <ul class="space-y-1">
    <li><b>Garde-fous de budget :</b> Plafond strict de tokens ($) et timeout temporel par session.</li>
    <li><b>Interception des actions critiques :</b> Bloquer les commandes destructrices (<code>DROP TABLE</code>, <code>rm</code>) et forcer une validation humaine (*Human-in-the-loop*).</li>
    <li><b>Isolation d'environnement :</b> Exécution du code dans une sandbox étanche (MicroVM / Docker éphémère).</li>
    <li><b>Télémétrie & Tracing :</b> Capture pas-à-pas (OpenTelemetry) pour rejouer les runs en cas de bug.</li>
  </ul>
</div>

<div class="p-2 border rounded-xl bg-gray-50 dark:bg-gray-800">
  <div class="font-bold text-sm text-indigo-500 mb-2">🧪 2. Le Harnais d'Évaluation (Eval)</div>
  <div class="text-gray-500 mb-3 italic">Mesurer scientifiquement la performance</div>

  <ul class="space-y-1">
    <li><b>Banc d'épreuve reproductible :</b> Rejouer l'agent sur un ensemble de scénarios figés (ex. benchmarks style SWE-bench).</li>
    <li><b>Détection de régressions :</b> Vérifier qu'un changement de prompt ou de modèle ne casse pas 15% des cas passants.</li>
    <li><b>Asserters automatisés :</b> Vérifier l'état final du système plutôt que le texte produit (ex: <i>« le test unitaire du repo passe-t-il au vert ? »</i>).</li>
  </ul>
</div>

</div>

<div class="mt-6 p-2 bg-gray-100 dark:bg-gray-800 rounded text-center text-xs font-mono">
  👉 <b>Retenez cette règle d'ingénieur :</b> L'intelligence est dans le modèle, mais la fiabilité industrielle est dans le <u>harnais</u>.
</div>

<style>
.text-xs {
  font-size: 0.8em;
}
.text-sm {
  font-size: 0.8em;
}
li {
  font-size: 0.8em;
}
p {
  font-size: 0.8em;
}


</style>


---
layout: default
zoom: 0.98
---


# 2.7. Synthèse du Vocabulaire Agentique

<div class="p-2 bg-teal-50 dark:bg-teal-950 border border-teal-500 rounded-xl space-y-1">
  <div class="font-bold text-teal-600 text-lg">L'anatomie complète d'un Agent :</div>
  <ul class="text-sm space-y-2">
    <li>🧠 <b>Cerveau :</b> Le LLM pilote le <i>contrôle</i> (plan, sélection, transition) ; sa « culture » sert ses décisions, pas la sortie. Déléguez le calcul exact aux outils — par fiabilité, pas par incapacité.</li>
    <li>🛠️ <b>Outils :</b> Fonctions typées rigoureuses (API, Sandbox, SQL) qui fournissent l'<b>action</b>, l'<b>observation</b> et l'exactitude déterministe.</li>
    <li>💾 <b>Mémoire :</b> Court terme (scratchpad élagué) pour l'exécution en cours ; Long terme (Vector / Key-Value / Graph) pour la persistance.</li>
    <li>🎯 <b>But :</b> Objectif mesurable, décomposé en sous-étapes, avec conditions d'arrêt explicites (<code>FINAL_ANSWER</code>, <code>max_iterations</code>).</li>
    <li>🔁 <b>Cycle :</b> Boucle itérative <code>Percevoir ➔ Raisonner ➔ Agir ➔ Observer</code> — structurée, encadrée, mais dont chaque décision reste <b>stochastique</b>.</li>
    <li>🛡️ <b>Harnais :</b> L'armure <u>transversale</u> qui <b>pilote, bride, isole et évalue</b> l'agent — c'est lui qui garantit la fiabilité industrielle (le modèle est intelligent, le harnais est sûr).</li>
    <li>🔒 <b>Sécurité :</b> Toute sortie d'outil est une <b>donnée, jamais une instruction</b> (anti-injection) — privilèges minimaux, validation humaine sur les actions sensibles.</li>
  </ul>
</div>

<div class="mt-6 text-center text-sm text-gray-500">
  <div class="font-medium text-teal-600">En une phrase : <i>un agent = un LLM sous contrôle, une mémoire, des outils — et un harnais qui rend l'ensemble fiable.</i></div>
</div>




----

# 3. 🎬 Démo live & en route vers la stratégie nationale

<div class="grid grid-cols-2 gap-4 text-sm mt-4">

<div class="border-t-4 border-green-500 rounded-lg p-4 shadow-sm">
  <div class="font-bold text-green-700 mb-2">✍️ Démo — la lettre de remerciement</div>
  <ul class="space-y-1.5">
    <li>Un harnais (<b>Hermes</b>), le cerveau (<b>ILaaS</b>)</li>
    <li>Aucun skill mais un mcp avec wordcraft</li>
    <li>L'agent <b>draft une lettre de remerciement</b> — ton adapté, structure propre, en quelques secondes/minutes</li>
    <li><b>Humain dans la boucle</b> : la signature et le dernier mot restent nôtres</li>
  </ul>
  <div class="mt-3 text-xs opacity-70">→ Le même dispositif produit des artefacts très différents : seule la <b>compétence</b> ou les <b>outils</b> à disposition de l'agent changent.</div>
</div>

<div v-click class="border-t-4 border-blue-500 rounded-lg p-4 shadow-sm">
  <div class="font-bold text-blue-700 mb-2">Quelle trajectoire pour l'ESR</div>
  <ul class="space-y-1.5">
    <li>Vers une infrastructure fédérée <b>ouverte à l'ensemble de l'ESR</b></li>
  </ul>
  <div class="mt-3 text-xs opacity-70">→ D'un ensemble d'initiatives locales (<i>e.g.</i> RAGaRenn) à un <b>socle national, mutualisé et souverain</b>.</div>
</div>

</div>


<!-- Notes : Cette slide fait le pont entre la technique (l'agent) et le politique (l'échelle). La lettre de remerciement montre que le dispositif s'applique à la besogne administrative du labo, pas seulement à la recherche. On relie au projet national : même infrastructure, mêmes compétences, mutualisées. -->

---

# 3. Et pourquoi pas tout simplement s'abonner ?

<div class="text-lg text-gray-600 mb-4">
La question honnête à se poser. Et la réponse tient moins au <b>modèle</b> qu'à <b>qui l'héberge</b>?
</div>

<div class="grid grid-cols-2 gap-4 text-sm mt-4">

<div class="border-t-4 border-green-500 rounded-lg p-4 shadow-sm">
  <div class="font-bold text-green-700 mb-2">D'accord : oui, c'est excellent</div>
  <ul class="space-y-1.5">
    <li>🥇 Des modèles au meilleur niveau mondial</li>
    <li>🎨 Un outillage soigné et prêt à l'emploi</li>
    <li>⚡ Une mise en route quasi immédiate</li>
  </ul>
  <div class="mt-3 text-xs opacity-70">Le chemin de moindre résistance est réel — c'est pourquoi il faut un <b>argument de fond</b>, pas un réflexe.</div>
</div>

<div class="border-t-4 border-amber-500 rounded-lg p-4 shadow-sm">
  <div class="font-bold text-amber-700 mb-2">Mais, pour un service public : trois freins</div>
  <ul class="space-y-1.5">
    <li>🔒 <b>Souveraineté</b> — articles, données médicales ou étudiantes, code, négociations… transitent hors de notre contrôle, vers un acteur privé étranger.</li>
    <li>💶 <b>Coût</b> — une licence par tête, ~1000+ personnels, facture qui croît avec l'usage et une dépendance à l'abonnement.</li>
    <li>🕳️ <b>Fuite de données</b> — chaque prompt expose des fragments sensibles qu'on ne maîtrise ni ne récupère.</li>
  </ul>
</div>

</div>

<div class="mt-6 p-3 bg-gray-100 rounded-lg text-center text-sm">
C'est le cœur de la réponse ILaaS : <b>des modèles <i>poids ouverts</i>, les mêmes outils</b>, hébergés dans une infrastructure que l'ESR maîtrise
</div>

<!-- Notes : On anticipe la contre-argumentation la plus fréquente (« pourquoi se compliquer la vie ? »). On concède d'emblée la qualité pour ne pas être caricatural, puis on pose les trois freins qui relèvent de la mission de service public : souveraineté, coût mutualisable, confidentialité. Enchaîne naturellement sur la trajectoire RAGaRenn → ILaaS. -->

---

# 4. La trajectoire : de RAGaRenn à ILaaS

<div class="grid grid-cols-4 gap-3 text-sm mt-6">

<div class="border rounded-lg p-3 shadow-sm">
<b>2024</b><br/>🚀 <b>RAGaRenn</b> (Univ. Rennes)<br/><span class="text-xs">Assistant RAG open source, hébergé au datacenter régional de l'ESR breton (Eskemm Data)</span>
</div>

<div class="border rounded-lg p-3 shadow-sm">
<b>Début 2025</b><br/>🤝 <b>Fédération ILaaS</b><br/><span class="text-xs">Mutualisation d'établissements partageant les mêmes constats</span>
</div>

<div class="border rounded-lg p-3 shadow-sm">
<b>Aujourd'hui</b><br/>🌍 <b>~80 établissements</b><br/><span class="text-xs">Une infrastructure fédérée opérationnelle, ouverte à l'ensemble de l'ESR, 200+ applications
Extension du consortium de 5 à 24 partenaires</span>

</div>

<div class="border rounded-lg p-3 shadow-sm">
<b>Demain</b><br/>🛣️ <b>Feuille de route 2026</b><br/><span class="text-xs">Perspectives de mutualisation nationale —  CINES (GENCI), AMUE, DINUM</span>
</div>

</div>

<div class="mt-6 p-3 bg-gray-100 rounded-lg text-center">
Une IA alternative : <b>souveraine, sobre, résiliente, de confiance</b> — face aux solutions commerciales
</div>

<div class="mt-6 p-3 bg-gray-100 rounded-lg text-center">
Une dynamique  : <b>à l'origine portée par l'Université</b> — avec un soutien de collègues du laboratoire à leurs heures perdues
</div>


<!-- Notes : RAGaRenn = le point de départ local. ILaaS = la mise à l'échelle collective. On souligne : même constat, démarche ascendante et fédérative, soutien du ministère. -->

---
layout: center
---

# 4. ILaaS, le principe en une phrase

<div class="text-xl font-bold my-4">
Votre <span class="text-primary">interface</span> reste chez vous,<br/>
l'<span class="text-primary">intelligence</span> part dans un cloud fédéré et souverain.
</div>

<div class="grid grid-cols-3 gap-4 text-sm mt-6">
  <div class="border rounded-lg p-3 shadow-sm">💻 <b>Le logiciel client</b><br/>AnythingLLM, Claude Code, Hermes, pi.dev, … installés sur votre machine, avec vos habitudes</div>
  <div class="border rounded-lg p-3 shadow-sm">🔌 <b>L'API</b><br/>un simple « lien », un standard ouvert (format OpenAI / Anthropic)</div>
  <div class="border rounded-lg p-3 shadow-sm">🧠 <b>Le modèle</b><br/>hébergé sur l'infrastructure fédérée ILaaS</div>
</div>

<div class="mt-6 text-sm opacity-80">
Comme la TV branchée sur un service de streaming : le contenu est produit ailleurs, on le consomme chez soi avec sa télécommande — sans verrouillage.
</div>

<!-- Notes : Analogie messagerie aussi possible (Thunderbird + serveur de mail). Le point clé : on découple l'outil du cerveau. C'est ce qui rend la mutation du métier absorbable. -->

---
layout: two-cols-header
---

# 4. L'architecture


::left::

<diagramme>
<div class="border rounded-lg p-4 mb-3 shadow-sm bg-white">
  <b>VOTRE MACHINE</b><br/>
  · Claude Code / Hermes / Pi (harnais + boucle agentique)<br/>
  · Skills académiques (markdown)<br/>
  · Fichiers, code, données <i>restent ici</i>
</div>
<div class="text-center text-2xl">⬇ 🔑 API (Bearer)</div>
<div class="border rounded-lg p-4 shadow-sm bg-white">
  <b>ILaaS — cloud souverain et fédéré de l'ESR</b><br/>
  · Passerelle LiteLLM<br/>
  · Modèles : Qwen, Mistral, Gemma…<br/>
  · <i>devllm.ilaas.fr</i>
</div>
</diagramme>

::right::

<div class="pl-6">

### Ce qui reste chez nous
- Documents, base vectorielle, embeddings
- Code, dépôt, hooks de sécurité
- Le raisonnement *visible*, étape par étape

### Ce qui part dans le cloud
- Uniquement le **contexte nécessaire**
- Extraits de documents, snippets de code
- Le calcul du modèle, puis le retour

<br/>

✓ Confidentialité un peu mieux maîtrisée — on n'expose jamais tout, seulement le strict nécessaire. Mais beaucoup d'autres risques ...

</div>

<!-- Notes : L'important à faire passer : seuls des fragments utiles quittent la machine. On ne « donne pas ses données » à l'IA. -->

---

# 4. Evolution des modèles ouverts


![](/img/d7.png)

---
layout: section
---

# 5. 🎬 Une seconde démo

## La review d'un article de recherche, en direct

<!-- Notes : Transition vers le live. On fait de la place : la partie la plus parlante est celle qui vient. -->

---

# 5. Le dispositif de la démo

<div class="grid grid-cols-3 gap-4 text-sm mt-4">

<div class="border-t-4 border-blue-500 rounded-lg p-4 shadow-sm">
  <b>1. Le harnais</b><br/>
  <b>Claude Code</b> — l'agent local qui observe, raisonne, agit, vérifie (boucle) et s'arrête à chaque étape pour notre confirmation.
</div>

<div class="border-t-4 border-green-500 rounded-lg p-4 shadow-sm">
  <b>2. La compétence</b><br/>
  <b>« Academic Paper Reviewer »</b> — un skill qui transforme l'agent en comité de lecture : 7 relecteurs spécialisés.
</div>

<div class="border-t-4 border-purple-500 rounded-lg p-4 shadow-sm">
  <b>3. Le cerveau</b><br/>
  <b>ILaaS</b> — le modèle tourne dans un cloud souverain de l'ESR. On change de modèle sans changer d'outil, ni de réflexes.
</div>

</div>

<div class="mt-6 p-3 bg-amber-50 border border-amber-200 rounded-lg text-sm">
⚠️ Rappel essentiel : <b>humain dans la boucle</b>. La question de recherche, l'argument et l'interprétation restent les nôtres — l'IA aide sur la besogne.
</div>

<!-- Notes : Trois briques indépendantes qui se composent : harnais, compétence, cerveau. C'est le fil rouge de toute la présentation. -->

---

# 5. Ce que fait le skill « Paper Reviewer »

<div class="grid grid-cols-2 gap-4 text-sm mt-4">
  <div class="border rounded-lg p-4 shadow-sm">
  👨‍🏫 <b>7 agents de relecture</b>, comme un vrai comité de rédaction :
  <ul>
  <li>3 relecteurs thématiques</li>
  <li>1 relecteur méthodologique</li>
  <li>1 vérificateur de citations — interroge Semantic Scholar pour traquer les références inventées</li>
  </ul>
  </div>
  <div class="border rounded-lg p-4 shadow-sm">
  🥊 <b>Un « Devil's Advocate »</b> qui attaque la thèse :
  <ul>
  <li>protocole <b>anti-sycophantie</b> — il ne peut pas se rétracter trop vite sous la pression</li>
  <li>seuil de concession noté, pour éviter le biais de complaisance</li>
  </ul>
  </div>
</div>

<div class="mt-6 p-3 bg-gray-100 rounded-lg text-center text-sm">
⚙️ <b>Frame-lock</b> : une IA qui critique une thèse reste souvent dans le cadre qu'on lui a donné — d'où un regard externe structuré. <br/>Le pipeline <b>s'arrête à chaque étape</b> pour notre validation.
</div>

<!-- Notes : C'est le cœur « scientifique » de la démo. On insiste sur les garde-fous : anti-sycophantie, vérification des citations, human-in-the-loop. -->

---

# 5. Déroulé de la démo *(live)*

1. On lance **Claude Code** pointé vers ILaaS (une clé API, pas de GPU chez nous)
2. On charge le skill « Academic Paper Reviewer »
3. On lui soumet l'article — le fichier reste **local**
4. **Observer** : l'agent lit l'article, découpe, cherche les faiblesses
5. **Raisonner → agir → vérifier** : il produit une review structurée, critères par critères
6. On **valide chaque étape** avant qu'il ne poursuive

<div class="mt-8 text-sm opacity-70 text-center">
⏱️ En autonomie sur la besogne ; le jugement scientifique reste nôtre.
</div>

<!-- Notes : Ici on fait la démo réelle. Le reste du discours tient en une phrase : regardez la besogne qu'on nous enlève, pas la décision. -->

---

# 5. Meta-démo : la boucle est bouclée

<div class="mt-4 p-4 border rounded-lg shadow-sm text-sm">
Cette présentation elle-même a été <b>rédigée, relue et structurée</b> avec le même dispositif :
</div>

<div class="grid grid-cols-3 gap-4 text-sm mt-4">
  <div class="border rounded-lg p-3 shadow-sm">🛠️ <b>L'outil</b><br/>Slidev — des slides écrites en Markdown, versionnées, relues comme du code</div>
  <div class="border rounded-lg p-3 shadow-sm">🤖 <b>L'agent</b><br/>Claude Code, qui a drafté et auto-reviewé ce support</div>
  <div class="border rounded-lg p-3 shadow-sm">🧠 <b>Le cerveau</b><br/>des modèles du catalogue ILaaS, en infrastructure souveraine</div>
</div>

<div class="mt-4 text-sm opacity-80">
Demain, « faire sa présentation » ou « relire un papier » se fera ainsi : <b>l'outil change, l'habitude reste, le cerveau est mutualisé.</b>
</div>

<!-- Notes : Effet démonstratif fort. On montre que le dispositif n'est pas un gadget de technicien : il produit ici, sous vos yeux, le support que vous regardez. -->


---
layout: center
---

# 6. Ce que ça change pour l'ESR

<div class="grid grid-cols-2 gap-4 text-sm mt-4">
  <div Uenclass="border-l-4 border-blue-500 pl-3">
  🛡️ <b>Souveraineté & confiance</b><br/>composants open source, données gérées dans l'ESR, cadre d'usage co-construit
  </div>
  <div class="border-l-4 border-green-500 pl-3">
  🌱 <b>Sobriété</b><br/>zéro GPU individuel ; mutualisation et frugalité (choix de modèles efficients)
  </div>
  <div class="border-l-4 border-purple-500 pl-3">
  🔓 <b>Pas de verrouillage</b><br/>l'interface et le modèle évoluent indépendamment ; on change de modèle sans changer d'habitudes
  </div>
  <div class="border-l-4 border-amber-500 pl-3">
  💶 <b>Coûts lisibles</b><br/>quotas et consommation maîtrisés, pas d'abonnement tout-compris chez un seul fournisseur
  </div>
</div>

<div class="mt-6 p-3 bg-gray-100 rounded-lg text-center text-sm">
Le meilleur des deux mondes : des outils familiers et soignés, adossés à des modèles puissants, <b>sans dépendance commerciale</b>.
</div>


---

## 6. Où en est on ?


![](/img/d16.png)





---
layout: section
---

# 7. 🚨 Mais à quel prix ? Les problèmes de l'IA & de l'agentique

## Une technologie qui va trop vite pour être soutenable ?

<!-- Notes : Tournant de la présentation. Après avoir montré ce que la technologie permet, on pose lucidement la facture : rythme, énergie, ressources, et une cascade de risques. C'est ce qui justifie un cadre d'usage, pas un rejet ni un emballement. -->

---
zoom: 0.91
---

# 7. Une technologie qui va très vite (trop?)

<div class="text-lg text-gray-600 mb-4">
Chaque semaine apporte un nouveau modèle, une nouvelle capacité. Le rythme de l'innovation dépasse celui des <b>cadres</b> qui devraient l'encadrer.
</div>

<div class="grid grid-cols-3 gap-4 text-sm mt-4">

<div class="border-t-1 border-red-500 rounded-lg p-1 shadow-sm">
  <div class="font-bold text-red-700 mb-2">⚡ Un marché en accélération permanente</div>
  <ul class="space-y-0.5">
    <li>Nouveaux modèles, outils et agents chaque semaine</li>
    <li>Les besoins matériels et logiciels évoluent d'un mois à l'autre</li>
    <li>Difficile de suivre, évaluer et maîtriser dans le temps</li>
  </ul>
</div>

<div class="border-t-1 border-red-500 rounded-lg p-1 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🚀 Déployer avant d'évaluer</div>
  <ul class="space-y-0.5">
    <li>Les systèmes sortent avant d'être suffisamment testés</li>
    <li>Risque de confiance aveugle dans des résultats non vérifiés</li>
    <li>Les garde-fous se construisent après coup</li>
  </ul>
</div>

<div class="border-t-1 border-red-500 rounded-lg p-1 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🏛️ Un cadre qui court après</div>
  <ul class="space-y-0.5">
    <li>Juridique (RGPD, AI Act) et éthique en rattrapage permanent</li>
    <li>Institutions, formation, culture du risque en retard</li>
    <li>Normes socles fixées par les entreprises, pas par la puissance publique</li>
  </ul>
</div>

</div>

<div class="border-t-1 border-amber-500 rounded-lg mt-4 ">
  <div class="font-bold text-amber-700 mb-2">🧠 Le facteur humain : pas <b>QU</b>'une capacité collective</div>
  <ul>
    <li><b>Maîtrise individuelle</b> : notre capacité à appréhender, utiliser et garder la main sur les outils: <i>pas seulement un garde-fou institutionnel</i></li>
    <li><b>Sens du travail</b>, en particulier de recherche : comprendre, vérifier, corriger, apprendre: <i>pas juste produire</i></li>
    <li>Si l'outil fait tout à notre place, <b>qu'aurons-nous appris</b> ? Un usage qui délègue sans comprendre appauvrit la formation et l'expertise</li>
  </ul>
</div>

<div class="mt-4 p-1 bg-red-50 border border-red-200 rounded-lg text-sm text-center">
⚠️ L'efficacité n'est pas la soutenabilité : la performance de la technologie dépasse notre capacité à l'assumer <BR></BR>
 <b>collectivement</b> (cadres, énergie) mais aussi <b>individuellement</b> (maîtrise, sens du travail, apprentissage).
</div>

<!-- Notes : Premier volet de la facture : le rythme. Rappeler que l'AI Act européen entre en application progressivement, et ne couvre qu'une partie du champ. -->

<style>
li {
  margin-bottom:0em;
  margin-top:0em;
  padding:0em;

}
p{
  margin-bottom:0em;
}
td {
  padding-top:0.5em;
  padding-bottom:0.5em;
}
.slidev-layout li {
  line-height: 1.5rem;
  font-size: 1rem;
}
  </style>

---
zoom: 0.92
---

# 7. Le coût environnemental et matériel de l'IA

<div class="text-lg text-gray-600 mb-2">
Derrière le « cloud » et le « gratuit », il y a de vastes infrastructures bien physiques, gourmandes en <b>énergie</b>, en <b>eau</b> et en <b>matériaux</b>.
</div>

<div class="grid grid-cols-2 gap-4 text-sm mt-2">

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">⚡ Une consommation d'énergie qui explose</div>
  <ul class="space-y-1">
    <li>Entraîner un grand modèle consomme l'électricité de centaines de foyers sur un an</li>
    <li>L'usage (chaque requête) ajoute une consommation permanente en croissance</li>
    <li>Les data centers dopent la demande électrique dans le monde entier</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">💧 De l'énergie… mais aussi de l'eau</div>
  <ul class="space-y-1">
    <li>Énormes volumes d'eau pour refroidir les machines</li>
    <li>Concurrence directe avec les usages humains et agricoles locaux</li>
    <li>Empreinte croissante dans des régions déjà en stress hydrique</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">⛏️ Des ressources naturelles en jeu</div>
  <ul class="space-y-1">
    <li>Minerais et terres rares pour les puces et l'équipement</li>
    <li>Renouvellement rapide du matériel → surconsommation</li>
    <li>Empreinte carbone et déchets de la chaîne d'extraction au démantèlement</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🌍 Un modèle peu soutenable</div>
  <ul class="space-y-1">
    <li>Objectif d'« IA souveraine » mais dépendance accrue aux infrastructures</li>
    <li>Le coût environnemental est largement invisibilisé (externalisé)</li>
    <li>Courbe de croissance incompatible avec les engagements climatiques</li>
  </ul>
</div>

</div>

<div class="mt-3 p-1 bg-red-50 border border-red-200 rounded-lg text-sm text-center">
💡 Les outils d'IA doivent répondre aussi à la question <b>« à quel prix ? »</b> — énergie, eau, carbone, matériaux. <BR></BR>
Il faut rendre le coût <b><i>visible</i></b> pour l'utilisateur final.
</div>

<!-- Notes : Deuxième volet de la facture, le plus dur à faire passer : le coût matériel et environnemental. Chiffres à actualiser selon les dernières études (entraînement vs inférence, eau des data centers). -->
<style>
li {
  font-size: 1em;
  padding:0em;
  margin-top: 0em;
  margin-bottom: 0em;

}
</style>

---
zoom: 0.95
---

# 7. Au-delà de l'environnement, une cascade de risques

<div class="grid grid-cols-3 gap-4 text-sm mt-2">

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🎯 Fiabilité & hallucinations</div>
  <ul class="space-y-1">
    <li>Des réponses fausses, pourtant très convaincantes</li>
    <li>Difficile à détecter sans expertise humaine</li>
    <li>Risque accru quand l'agent <b>agit</b> de manière autonome</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🔒 Sécurité & souveraineté</div>
  <ul class="space-y-1">
    <li>Fuites de données sensibles via les requêtes</li>
    <li>Dépendance à des acteurs privés étrangers</li>
    <li>Agents capables d'actions : surface d'attaque élargie</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🧑‍💻 Emploi & compétences</div>
  <ul class="space-y-1">
    <li>Transformation profonde de certains métiers</li>
    <li>Risque de déqualification / d'érosion des savoir-faire</li>
    <li>Inégalités d'accès à la formation et aux outils</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🧭 Biais & discrimination</div>
  <ul class="space-y-1">
    <li>Des biais hérités des données d'entraînement</li>
    <li>Amplification de stéréotypes à grande échelle</li>
    <li>Difficulté d'auditer et de garantir l'équité</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">📰 Désinformation</div>
  <ul class="space-y-1">
    <li>Génération massive de contenus faux ou trompeurs</li>
    <li>Fraude, deepfakes, manipulation de l'opinion</li>
    <li>Coût de la vérification et de la confiance</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">⚖️ Responsabilité & éthique</div>
  <ul class="space-y-1">
    <li>Qui est responsable d'une décision agentique ?</li>
    <li>Manque de transparence et d'explicabilité</li>
    <li>Cadre éthique et réglementaire encore incomplet</li>
  </ul>
</div>

</div>

<div class="mt-2 p-2 bg-red-50 border border-red-200 rounded-lg text-sm text-center">
🚨 Autant de raisons de ne pas s'emballer ni rejeter : mais de <b>cadrer, mesurer et utiliser avec sobriété et esprit critique</b>.
</div>

<!-- Notes : Troisième volet : les autres risques. Enchaîne sur « Et maintenant ? » — un agenda de recherche et d'usage responsable (mitigation, charte, formation). -->

<style>
li {
  font-size: 1em;
  padding:0em;
  margin-top: 0em;
  margin-bottom: 0em;

}
</style>

---

# 8. La supply chain logicielle sous pression des agents

<div class="text-sm text-gray-600 mb-2">
Les agents compressent le cycle « écrire → commit → push » : un gain de productivité, mais qui court-circuite les garde-fous de la chaîne d'approvisionnement logicielle.
</div>

<div class="grid grid-cols-3 gap-4 text-sm mt-2">

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🔀 Réutilisation stochastique</div>
  <ul class="space-y-1">
    <li>L'agent pioche, par ressemblance, dans des paquets et extraits qu'il comprend mal</li>
    <li>Risque de <b>dependency confusion</b> : un composant interne remplacé par un homonyme malveillant sur un registre public</li>
    <li>Du code généré et répliqué en masse = amplification de la surface d'attaque</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🧾 Chaîne de provenance non vérifiée</div>
  <ul class="space-y-1">
    <li>Origine et intégrité du code et des dépendances non vérifiées (SBOM, signatures)</li>
    <li>Traçabilité faible : qui a produit quoi, quand, à partir de quelle source ?</li>
    <li>Empoisonnement possible en amont : des pièges que l'agent réutilise « par confiance »</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">⚡ Commit / push accéléré</div>
  <ul class="space-y-1">
    <li>L'agent commit et pousse à grande vitesse, souvent sans revue humaine systématique</li>
    <li>Propagation quasi instantanée des vulnérabilités dans tout le parc</li>
    <li>Dette de sécurité invisible : des « correctifs » automatisés qui en introduisent de nouveaux</li>
  </ul>
</div>

</div>

<div class="mt-2 p-2 bg-red-50 border border-red-200 rounded-lg text-sm text-center">
🚨 Les agents déplacent le risque : d'une vulnérabilité <b>analyse par analyse</b> vers une contamination <b>systémique de la chaîne d'approvisionnement</b>.
</div>

---
layout: center
---

# 9. Et maintenant ?

1. 🔬 **Poursuivre la recherche** — <i>e.g.</i> création de 2 nouvelles équipes de recherche commune **IRISA/centre INRIA** (IA générative, reproductibilité & découvertes scientifiques) ; **un PEPR en cours d'écriture**

   <div class="flex items-center justify-center gap-8 mt-4">
     <a href="https://hywokx.alaua.fr/" target="_blank" class="flex flex-col items-center gap-2">
       <img src="/img/qrcode-eq1.png" class="h-24 w-24" alt="Équipe 1"/>
       <span class="text-xs font-bold text-emerald-300">site équipe 1</span>
     </a>
     <a href="https://blog.mathieuacher.com/talk-enhancer-2026" target="_blank" class="flex flex-col items-center gap-2">
       <img src="/img/qrcode-eq2.png" class="h-24 w-24" alt="Équipe 2"/>
       <span class="text-xs font-bold text-sky-300">pres équipe 2</span>
     </a>
   </div>

2. 📈 **Étendre** l'expérimentation de manière raisonnée — doctorants, équipes, services
3. 🤝 **Mutualiser** les ressources à l'échelle nationale — CINES (GENCI), AMUE, DINUM
4. 📋 **Formaliser** les usages — charte, cadre d'usage
5. 🎓 **Former** personnels et étudiants (sur la technologie et son usage)
6. ⚠️ **Comprendre et essayer de mitiger** l'ensemble des risques liés à l'agentique
7. 🧩 **Réinventer notre système** — Course aux articles, aux citations, appel à projets, ...



<!-- Notes : Ouverture. Si la rectrice le souhaite, proposer un atelier de prise en main pour ses équipes. -->



---
layout: cover
---

<div class="mt-8 text-xl font-bold">

## Merci — place à vos questions.

</div>

<div v-click class="mt-8 text-sm font-bold">

[Et si on allait plus loin ...](https://olivier.barais.fr/agentic.module0)


</div>
