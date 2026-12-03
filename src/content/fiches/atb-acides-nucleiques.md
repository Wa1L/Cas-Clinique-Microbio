---
title: "Antibiotiques agissant sur les acides nucléiques"
subtitle: "Fiche de révision – DEMS Microbiologie"
part: "Les Antibiotiques"
order: 155
---

<div class="banner">
  <div class="l1">
    <div class="t">Antibiotiques agissant sur les acides nucléiques</div>
    <div class="s">Fiche de révision – DEMS Microbiologie</div>
  </div>
  <div class="au">Dr. Wail NAMOUNE</div>
  <div class="l2"><b>Module</b> Antibiotiques · <b>Thème</b> Mécanismes d'action et de résistance (ADN / ARN) · <b>Mots-clés</b> gyrase, topo IV, QRDR, rpoB, nitroréductases, CLSI</div>
</div>

<!-- 2. SCHÉMA PRINCIPAL : bactérie Gram− et mécanismes numérotés -->
<div class="box fig pu"><div class="bt">Schéma — Où agissent les antibiotiques, et comment la bactérie résiste</div><div class="bb">
<svg viewBox="0 0 760 280" xmlns="http://www.w3.org/2000/svg" font-family="Liberation Sans, Arial, sans-serif">
  <defs>
    <marker id="ar" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#333"/></marker>
    <marker id="arR" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#b3262c"/></marker>
    <marker id="ao" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#d9731a"/></marker>
    <marker id="inh" markerWidth="6" markerHeight="12" refX="3" refY="6" orient="auto"><path d="M3,0 L3,12" stroke="#b3262c" stroke-width="2.2"/></marker>
  </defs>

  <!-- ===== CELLULE Gram− ===== -->
  <rect x="30" y="48" width="430" height="226" rx="60" fill="#faf6fc" stroke="#6b2a78" stroke-width="3"/>
  <rect x="50" y="68" width="390" height="186" rx="30" fill="#eef5fb" stroke="#1d4f9a" stroke-width="1.8"/>
  <text x="220" y="62" font-size="6.5" fill="#6b2a78" text-anchor="middle" font-weight="700">périplasme</text>
  <text x="240" y="248" font-size="6.5" fill="#1d4f9a" text-anchor="middle" font-weight="700">cytoplasme</text>

  <!-- Porine + quinolone qui entre -->
  <rect x="126" y="44" width="20" height="26" rx="5" fill="#c9b6d9" stroke="#6b2a78" stroke-width="1"/>
  <rect x="104" y="4" width="60" height="16" rx="8" fill="#1d4f9a"/>
  <text x="134" y="15" font-size="6.8" fill="#fff" text-anchor="middle" font-weight="700">quinolone</text>
  <line x1="136" y1="20" x2="136" y2="42" stroke="#1d4f9a" stroke-width="1.2" marker-end="url(#ar)"/>
  <line x1="136" y1="72" x2="158" y2="134" stroke="#1d4f9a" stroke-width="1.2" stroke-dasharray="3,2" marker-end="url(#inh)"/>

  <!-- Pompe d'efflux -->
  <rect x="330" y="62" width="30" height="14" rx="3" fill="#f6d7d8" stroke="#b3262c" stroke-width="1"/>
  <line x1="345" y1="60" x2="345" y2="36" stroke="#b3262c" stroke-width="1.4" marker-end="url(#arR)"/>

  <!-- ADN + gyrase / topo IV -->
  <ellipse cx="240" cy="166" rx="82" ry="44" fill="#fff" stroke="#1d4f9a" stroke-width="2.5"/>
  <ellipse cx="240" cy="166" rx="74" ry="36" fill="none" stroke="#9dbbe6" stroke-width="1" stroke-dasharray="3,2"/>
  <text x="240" y="228" font-size="7" font-weight="700" fill="#1d4f9a" text-anchor="middle">ADN chromosomique surenroulé</text>
  <circle cx="165" cy="142" r="10" fill="#1d4f9a"/>
  <text x="165" y="145" font-size="6" fill="#fff" text-anchor="middle" font-weight="700">G</text>
  <text x="150" y="146" font-size="7" fill="#1d4f9a" text-anchor="end" font-weight="700">gyrase · topo IV</text>

  <!-- Qnr protecteur -->
  <rect x="180" y="96" width="34" height="12" rx="3" fill="#fde9c8" stroke="#d9731a" stroke-width="0.8"/>
  <text x="197" y="105" font-size="6.5" text-anchor="middle" font-weight="700" fill="#8a4a0a">Qnr</text>
  <line x1="190" y1="108" x2="174" y2="134" stroke="#d9731a" stroke-width="1" stroke-dasharray="2,2"/>

  <!-- ARN polymérase + rifampicine -->
  <circle cx="326" cy="160" r="10" fill="#2b8a4c"/>
  <text x="326" y="163" font-size="6" fill="#fff" text-anchor="middle" font-weight="700">P</text>
  <text x="342" y="150" font-size="7" font-weight="700" fill="#2b8a4c">ARN polymérase</text>
  <text x="342" y="160" font-size="6.5" fill="#2b8a4c">sous-unité β (rpoB)</text>
  <rect x="336" y="200" width="84" height="16" rx="8" fill="#2b8a4c"/>
  <text x="378" y="211" font-size="6.8" fill="#fff" text-anchor="middle" font-weight="700">rifampicine</text>
  <line x1="352" y1="200" x2="332" y2="171" stroke="#b3262c" stroke-width="1.2" marker-end="url(#inh)"/>

  <!-- Métronidazole : réduction en anaérobiose -->
  <text x="110" y="188" font-size="6.5" fill="#b3262c" font-weight="700">cassures</text>
  <rect x="62" y="194" width="72" height="14" rx="3" fill="#fdf1e4" stroke="#d9731a" stroke-width="1"/>
  <text x="98" y="204" font-size="6.5" text-anchor="middle" font-weight="700" fill="#8a4a0a">métronidazole</text>
  <line x1="98" y1="208" x2="98" y2="217" stroke="#333" stroke-width="1" marker-end="url(#ar)"/>
  <rect x="62" y="218" width="72" height="22" rx="3" fill="#d9731a"/>
  <text x="98" y="227" font-size="6.2" fill="#fff" text-anchor="middle" font-weight="700">ferrédoxine réduite</text>
  <text x="98" y="236" font-size="6.2" fill="#fff" text-anchor="middle">→ radical nitré</text>
  <line x1="136" y1="226" x2="170" y2="198" stroke="#d9731a" stroke-width="1.6" marker-end="url(#ao)"/>

  <!-- ===== NUMÉROS DE RÉSISTANCE SUR LA CELLULE ===== -->
  <g font-size="8" font-weight="700" text-anchor="middle">
    <circle cx="162" cy="34" r="8" fill="#b3262c"/><text x="162" y="37" fill="#fff">1</text>
    <circle cx="366" cy="34" r="8" fill="#b3262c"/><text x="366" y="37" fill="#fff">2</text>
    <circle cx="76" cy="146" r="8" fill="#b3262c"/><text x="76" y="149" fill="#fff">3</text>
    <circle cx="226" cy="100" r="8" fill="#b3262c"/><text x="226" y="103" fill="#fff">4</text>
    <circle cx="424" cy="166" r="8" fill="#b3262c"/><text x="424" y="169" fill="#fff">5</text>
    <circle cx="150" cy="242" r="8" fill="#b3262c"/><text x="150" y="245" fill="#fff">6</text>
  </g>

  <!-- ===== LÉGENDE DES MÉCANISMES ===== -->
  <line x1="476" y1="14" x2="476" y2="272" stroke="#cfcfcf" stroke-width="0.8" stroke-dasharray="3,2"/>
  <text x="486" y="26" font-size="8.5" font-weight="700" fill="#b3262c">Mécanismes de résistance</text>

  <g font-size="7.2" font-weight="700">
    <circle cx="494" cy="52" r="8" fill="#b3262c"/><text x="494" y="55" font-size="8" fill="#fff" text-anchor="middle">1</text>
    <text x="510" y="50" fill="#1d4f9a">Porines ↓ (OmpF)</text>
  </g>
  <g font-size="6.9" fill="#222">
    <text x="510" y="61">Gram− : moins d'entrée de quinolone</text>
    <text x="510" y="71">→ résistance de bas niveau, souvent associée à l'efflux</text>
  </g>

  <g font-size="7.2" font-weight="700">
    <circle cx="494" cy="90" r="8" fill="#b3262c"/><text x="494" y="93" font-size="8" fill="#fff" text-anchor="middle">2</text>
    <text x="510" y="88" fill="#1d4f9a">Efflux : AcrAB-TolC · NorA · MexAB-OprM</text>
  </g>
  <g font-size="6.9" fill="#222">
    <text x="510" y="99">Expulsion active de la quinolone</text>
    <text x="510" y="109">Pompes multidrogues : Enterobacterales, S. aureus, P. aeruginosa</text>
  </g>

  <g font-size="7.2" font-weight="700">
    <circle cx="494" cy="128" r="8" fill="#b3262c"/><text x="494" y="131" font-size="8" fill="#fff" text-anchor="middle">3</text>
    <text x="510" y="126" fill="#1d4f9a">Cible modifiée : gyrA puis parC</text>
  </g>
  <g font-size="6.9" fill="#222">
    <text x="510" y="137">Mutations QRDR → fixation diminuée</text>
    <text x="510" y="147">Gram− : gyrA d'abord · Gram+ : parC d'abord</text>
  </g>

  <g font-size="7.2" font-weight="700">
    <circle cx="494" cy="166" r="8" fill="#b3262c"/><text x="494" y="169" font-size="8" fill="#fff" text-anchor="middle">4</text>
    <text x="510" y="164" fill="#1d4f9a">Protection de la cible : Qnr (PMQR)</text>
  </g>
  <g font-size="6.9" fill="#222">
    <text x="510" y="175">Qnr protège gyrase / topo IV de la quinolone</text>
    <text x="510" y="185">AAC(6')-Ib-cr : acétyle ciprofloxacine et norfloxacine</text>
  </g>

  <g font-size="7.2" font-weight="700">
    <circle cx="494" cy="204" r="8" fill="#b3262c"/><text x="494" y="207" font-size="8" fill="#fff" text-anchor="middle">5</text>
    <text x="510" y="202" fill="#1d4f9a">Cible modifiée : rpoB (zone RRDR)</text>
  </g>
  <g font-size="6.9" fill="#222">
    <text x="510" y="213">Résistance croisée entre rifamycines</text>
    <text x="510" y="223">Codon 531 (E. coli) = codon 450 (M. tuberculosis)</text>
  </g>

  <g font-size="7.2" font-weight="700">
    <circle cx="494" cy="242" r="8" fill="#b3262c"/><text x="494" y="245" font-size="8" fill="#fff" text-anchor="middle">6</text>
    <text x="510" y="240" fill="#1d4f9a">Activation réduite (rdxA/frxA, nfsA/nfsB)</text>
  </g>
  <g font-size="6.9" fill="#222">
    <text x="510" y="251">H. pylori (métronidazole) · E. coli (nitrofurantoïne)</text>
    <text x="510" y="261">nim (Bacteroides) : réduction directe nitro → amino, non toxique</text>
  </g>
</svg>
<div class="cap"><b>Lecture :</b> barre rouge = inhibition ; flèche orange = activation par réduction ; badges rouges = mécanismes de résistance (légende à droite). Schéma simplifié, non à l'échelle.</div>
</div></div>

<!-- 3. DEUX SCHÉMAS : antibiogramme CLSI et métronidazole -->
<div class="figrow">

<div class="box fig db"><div class="bt">Antibiogramme CLSI — quel test pour quelle espèce ?</div><div class="bb">
<svg viewBox="0 0 370 226" xmlns="http://www.w3.org/2000/svg" font-family="Liberation Sans, Arial, sans-serif">
  <!-- racine -->
  <rect x="115" y="4" width="140" height="22" rx="4" fill="#6b2a78"/>
  <text x="185" y="18" font-size="8" fill="#fff" text-anchor="middle" font-weight="700">Isolat clinique</text>
  <line x1="185" y1="26" x2="185" y2="38" stroke="#555" stroke-width="1"/>
  <line x1="49" y1="38" x2="319" y2="38" stroke="#555" stroke-width="1"/>
  <g stroke="#555" stroke-width="1">
    <line x1="49" y1="38" x2="49" y2="46"/>
    <line x1="139" y1="38" x2="139" y2="46"/>
    <line x1="229" y1="38" x2="229" y2="46"/>
    <line x1="319" y1="38" x2="319" y2="46"/>
  </g>

  <!-- Enterobacterales -->
  <rect x="6" y="46" width="86" height="24" rx="4" fill="#1d4f9a"/>
  <text x="49" y="61" font-size="7" fill="#fff" text-anchor="middle" font-weight="700">Enterobacterales</text>
  <rect x="6" y="74" width="86" height="118" rx="4" fill="#eaf1fb" stroke="#1d4f9a" stroke-width="0.8"/>
  <g font-size="6.2" fill="#111">
    <text x="10" y="86">Ciprofloxacine : S ≤ 0,25</text>
    <text x="10" y="98">Lévofloxacine : S ≤ 0,5</text>
    <text x="10" y="110" font-size="5.9" fill="#444">(seuils abaissés en 2019)</text>
    <text x="10" y="128">Salmonella : ciprofloxacine</text>
    <text x="10" y="138">CMI ≤ 0,06 µg/mL</text>
    <text x="10" y="148">ou disque 5 µg ≥ 31 mm</text>
    <text x="10" y="166">Acide nalidixique : non</text>
    <text x="10" y="176">recommandé</text>
  </g>

  <!-- S. pneumoniae -->
  <rect x="96" y="46" width="86" height="24" rx="4" fill="#2b8a4c"/>
  <text x="139" y="61" font-size="7" fill="#fff" text-anchor="middle" font-weight="700">S. pneumoniae</text>
  <rect x="96" y="74" width="86" height="118" rx="4" fill="#eaf6ee" stroke="#2b8a4c" stroke-width="0.8"/>
  <g font-size="6.2" fill="#111">
    <text x="100" y="86">Pas de seuil CLSI</text>
    <text x="100" y="96">pour la ciprofloxacine</text>
    <text x="100" y="116" font-weight="700">→ tester :</text>
    <text x="100" y="128">lévofloxacine</text>
    <text x="100" y="138">moxifloxacine</text>
    <text x="100" y="148" font-size="5.9" fill="#444">(ou gémifloxacine, ofloxacine)</text>
  </g>

  <!-- Staphylococcus -->
  <rect x="186" y="46" width="86" height="24" rx="4" fill="#8a5a1c"/>
  <text x="229" y="61" font-size="7" fill="#fff" text-anchor="middle" font-weight="700">Staphylococcus</text>
  <rect x="186" y="74" width="86" height="118" rx="4" fill="#f7efe5" stroke="#8a5a1c" stroke-width="0.8"/>
  <g font-size="6.2" fill="#111">
    <text x="190" y="86">Ciprofloxacine, lévofloxacine,</text>
    <text x="190" y="96">moxifloxacine : séparément</text>
    <text x="190" y="116" font-weight="700">Rifampicine :</text>
    <text x="190" y="126">disque 5 µg (S ≥ 20 mm)</text>
    <text x="190" y="136">ou CMI (S ≤ 1 µg/mL)</text>
    <text x="190" y="152" font-size="5.9" fill="#b3262c" font-weight="700">Avertissement :</text>
    <text x="190" y="162" font-size="5.9" fill="#b3262c">jamais en monothérapie</text>
  </g>

  <!-- Anaérobies -->
  <rect x="276" y="46" width="86" height="24" rx="4" fill="#d9731a"/>
  <text x="319" y="61" font-size="7" fill="#fff" text-anchor="middle" font-weight="700">Anaérobies</text>
  <rect x="276" y="74" width="86" height="118" rx="4" fill="#fdf1e4" stroke="#d9731a" stroke-width="0.8"/>
  <g font-size="6.2" fill="#111">
    <text x="280" y="86">Métronidazole : CMI</text>
    <text x="280" y="96">(gélose ou bouillon)</text>
    <text x="280" y="116" font-weight="700">Seulement si isolat</text>
    <text x="280" y="126">critique : hémoculture,</text>
    <text x="280" y="136">abcès cérébral, endocardite,</text>
    <text x="280" y="146">infection sur matériel</text>
    <text x="280" y="160" font-size="5.9" fill="#444">Disque non standardisé</text>
  </g>

  <!-- note urinaire -->
  <rect x="6" y="198" width="356" height="24" rx="4" fill="#fff8e1" stroke="#b8860b" stroke-width="0.8"/>
  <text x="12" y="208" font-size="6.2" fill="#111"><tspan font-weight="700">Urines seules :</tspan> nitrofurantoïne (Enterobacterales, Staphylococcus, Enterococcus)</text>
  <text x="12" y="218" font-size="6.2" fill="#111"><tspan font-weight="700">Résistances naturelles :</tspan> Proteus, Providencia, Morganella, Serratia, P. aeruginosa</text>
</svg>
<div class="cap">Seuils et règles CLSI M100 (M11 pour anaérobies, M24 pour mycobactéries). Pas de règle universelle « une famille = un représentant ».</div>
</div></div>

<div class="box fig or"><div class="bt">Métronidazole — pourquoi n'agit qu'en anaérobiose ?</div><div class="bb">
<svg viewBox="0 0 370 226" xmlns="http://www.w3.org/2000/svg" font-family="Liberation Sans, Arial, sans-serif">
  <defs>
    <marker id="ag2" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#2b8a4c"/></marker>
    <marker id="ag3" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#b3262c"/></marker>
    <marker id="ag4" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#888"/></marker>
  </defs>

  <!-- Rangée anaérobie -->
  <text x="6" y="22" font-size="8" font-weight="700" fill="#2b8a4c">ANAÉROBIE</text>
  <rect x="6" y="28" width="78" height="46" rx="5" fill="#fdf1e4" stroke="#d9731a" stroke-width="1"/>
  <text x="45" y="46" font-size="6.6" text-anchor="middle" font-weight="700" fill="#8a4a0a">Métronidazole</text>
  <text x="45" y="57" font-size="6.2" text-anchor="middle" fill="#8a4a0a">entre (diffusion)</text>
  <line x1="84" y1="51" x2="96" y2="51" stroke="#333" stroke-width="1" marker-end="url(#ag4)"/>

  <rect x="98" y="28" width="78" height="46" rx="5" fill="#2b8a4c"/>
  <text x="137" y="46" font-size="6.6" text-anchor="middle" font-weight="700" fill="#fff">Ferrédoxine réduite</text>
  <text x="137" y="57" font-size="6.2" text-anchor="middle" fill="#fff">(bas potentiel)</text>
  <line x1="176" y1="51" x2="188" y2="51" stroke="#333" stroke-width="1" marker-end="url(#ag4)"/>

  <rect x="190" y="28" width="78" height="46" rx="5" fill="#d9731a"/>
  <text x="229" y="46" font-size="6.6" text-anchor="middle" font-weight="700" fill="#fff">Radical nitré</text>
  <text x="229" y="57" font-size="6.2" text-anchor="middle" fill="#fff">toxique</text>
  <line x1="268" y1="51" x2="280" y2="51" stroke="#333" stroke-width="1" marker-end="url(#ag4)"/>

  <rect x="282" y="28" width="82" height="46" rx="5" fill="#b3262c"/>
  <text x="323" y="46" font-size="6.6" text-anchor="middle" font-weight="700" fill="#fff">Cassures de l'ADN</text>
  <text x="323" y="57" font-size="6.2" text-anchor="middle" fill="#fff">→ mort cellulaire</text>

  <!-- Séparateur -->
  <line x1="6" y1="90" x2="364" y2="90" stroke="#cfcfcf" stroke-width="0.8" stroke-dasharray="3,2"/>

  <!-- Rangée aérobie -->
  <text x="6" y="110" font-size="8" font-weight="700" fill="#b3262c">AÉROBIE (O₂)</text>
  <rect x="6" y="116" width="78" height="46" rx="5" fill="#fdf1e4" stroke="#d9731a" stroke-width="1"/>
  <text x="45" y="134" font-size="6.6" text-anchor="middle" font-weight="700" fill="#8a4a0a">Métronidazole</text>
  <text x="45" y="145" font-size="6.2" text-anchor="middle" fill="#8a4a0a">entre (diffusion)</text>
  <line x1="84" y1="139" x2="96" y2="139" stroke="#333" stroke-width="1" marker-end="url(#ag4)"/>

  <rect x="98" y="116" width="78" height="46" rx="5" fill="#fbe9ea" stroke="#b3262c" stroke-width="1"/>
  <text x="137" y="131" font-size="6.2" text-anchor="middle" font-weight="700" fill="#b3262c">O₂ réoxyde la</text>
  <text x="137" y="141" font-size="6.2" text-anchor="middle" font-weight="700" fill="#b3262c">ferrédoxine</text>
  <text x="137" y="152" font-size="6.2" text-anchor="middle" fill="#b3262c">→ pas de réduction</text>
  <line x1="176" y1="139" x2="188" y2="139" stroke="#b3262c" stroke-width="1" stroke-dasharray="2,2" marker-end="url(#ag3)"/>

  <rect x="190" y="116" width="78" height="46" rx="5" fill="#fbe9ea" stroke="#b3262c" stroke-width="1"/>
  <text x="229" y="134" font-size="6.6" text-anchor="middle" font-weight="700" fill="#b3262c">Métronidazole</text>
  <text x="229" y="145" font-size="6.2" text-anchor="middle" fill="#b3262c">régénéré (cycle futile)</text>
  <line x1="268" y1="139" x2="280" y2="139" stroke="#b3262c" stroke-width="1" stroke-dasharray="2,2" marker-end="url(#ag3)"/>

  <rect x="282" y="116" width="82" height="46" rx="5" fill="#eee" stroke="#888" stroke-width="1"/>
  <text x="323" y="134" font-size="6.6" text-anchor="middle" font-weight="700" fill="#444">Pas d'ADN lésé</text>
  <text x="323" y="145" font-size="6.2" text-anchor="middle" fill="#444">→ inactif</text>
  <text x="323" y="155" font-size="5.9" text-anchor="middle" fill="#444">(aérobies : résistance naturelle)</text>

  <!-- boucle de cycle futile -->
  <path d="M229,164 L229,184 L45,184 L45,164" fill="none" stroke="#b3262c" stroke-width="1" stroke-dasharray="3,2" marker-end="url(#ag3)"/>
  <text x="137" y="196" font-size="6.4" text-anchor="middle" fill="#b3262c" font-weight="700">réoxydation par O₂ : le radical redevient du métronidazole</text>

  <rect x="6" y="206" width="358" height="16" rx="4" fill="#fff8e1" stroke="#b8860b" stroke-width="0.8"/>
  <text x="185" y="217" font-size="6.4" text-anchor="middle" fill="#111"><tspan font-weight="700">Piège :</tspan> Gram+ anaérobies non sporulés (Cutibacterium, Actinomyces, Lactobacillus) naturellement R</text>
</svg>
<div class="cap">Activation réductrice uniquement quand la ferrédoxine réduite est disponible (anaérobiose). Protozoaires : <i>Trichomonas</i>, <i>Giardia</i>, <i>Entamoeba</i>.</div>
</div></div>

</div>

<div class="cols">

<!-- COLONNE GAUCHE -->
<div class="col">

<div class="box bl"><div class="bt">Rappels — topologie de l'ADN bactérien</div><div class="bb">
<ul>
<li><b>Gyrase</b> (topo II, A2B2) : introduit le <b>surenroulement négatif</b> ; seule enzyme capable de le faire.</li>
<li><b>Topo IV</b> (C2E2) : <b>décaténation</b> des chromosomes fils après réplication.</li>
</ul>
<table class="mt">
  <tr><th>Enzyme</th><th>Sous-unités</th><th>Cible primaire</th></tr>
  <tr><td>Gyrase</td><td>GyrA / GyrB</td><td>Bacilles Gram−</td></tr>
  <tr><td>Topo IV</td><td>ParC / ParE</td><td>Cocci Gram+ (pneumocoque, staphylocoques)</td></tr>
</table>
</div></div>

<div class="box rd"><div class="bt">Quinolones — mécanisme d'action</div><div class="bb"><ul>
<li>Liaison au complexe <b>ADN–enzyme</b> → ADN clivé non religué → <b>cassures double brin</b> → mort.</li>
<li>Activité <b>concentration-dépendante</b> (ASC/CMI, Cmax/CMI) ; effet post-antibiotique marqué.</li>
<li><b>Moxifloxacine</b> : meilleure activité Gram+ et anaérobies. <span class="r">Pneumocoque</span> : la moxifloxacine vise d'abord la <b>gyrase</b> (GyrA).</li>
<li><span class="r">Pièges</span> : tendinopathie (tendon d'Achille) ; allongement QT ; <span class="r">chélation par cations bivalents</span> (Ca, Mg, Al, Fe, Zn) → espacer la prise.</li>
</ul></div></div>

<div class="box dr"><div class="bt">Quinolones — résistance</div><div class="bb"><ul>
<li><b>Chromosomique</b> : mutations QRDR de <b>gyrA</b> puis <b>parC</b> (Gram−) ; chez les Gram+, <b>parC</b> est souvent la 1re cible touchée.</li>
<li><span class="r">Résistance croisée fréquente, pas systématique</span> : R à la ciprofloxacine, mais S/I à la lévofloxacine ou moxifloxacine possible (efflux NorA, AAC(6')-Ib-cr, mutation isolée).</li>
<li><b>Efflux</b> et <b>↓ porines</b> : bas niveau, qui favorise la sélection de mutants.</li>
<li><b>PMQR</b> (plasmidiques) : <b>Qnr</b> protège la cible ; <b>AAC(6')-Ib-cr</b> acétyle ciprofloxacine et norfloxacine ; QepA / OqxAB.</li>
</ul></div></div>

<div class="box key"><div class="bt">À retenir / pièges d'examen</div><div class="bb"><ul>
<li>Quinolones : <span class="r">cassures ADN</span> ; gyrase (Gram−), topo IV (Gram+) ; <span class="r">chélation</span>.</li>
<li><span class="r">Moxifloxacine : jamais en infection urinaire</span> (élimination urinaire très faible).</li>
<li>Rifampicine : <span class="r">jamais en monothérapie</span> ; codon 531 (E. coli) = 450 (<i>M. tb</i>).</li>
<li>Métronidazole : <span class="r">inactif en aérobiose</span> ; CMI si isolat critique.</li>
</ul></div></div>
</div>

<!-- COLONNE DROITE -->
<div class="col">

<div class="box gr"><div class="bt">Rifamycines — indications</div><div class="bb"><ul>
<li><b>Tuberculose</b> : rifampicine = pivot du traitement court (toujours en association).</li>
<li><b>Staphylocoques</b> (ostéite, endocardite, prothèses) : <span class="r">jamais en monothérapie</span>, toujours avec un autre antibiotique actif.</li>
<li><b>Chimioprophylaxie</b> des contacts de méningocoque et d'<i>Haemophilus</i> (rifampicine).</li>
<li>Autres : <i>Brucella</i>, <i>Legionella</i> (en association), lèpre (<i>M. leprae</i>).</li>
<li><b>Rifaximine</b> (per os, non absorbée) : diarrhée du voyageur, encéphalopathie hépatique.</li>
</ul></div></div>

<div class="box dr"><div class="bt">Rifamycines — résistance et pièges</div><div class="bb"><ul>
<li><b>Mutations de rpoB</b> → résistance croisée entre rifamycines, pas avec les autres familles. Quelques mutations gardent la rifabutine active.</li>
<li><span class="r">Numérotation</span> : codon <b>531</b> (E. coli) = codon <b>450</b> chez <i>M. tuberculosis</i> (S450L) ; toujours préciser le système utilisé.</li>
<li>Tuberculose : <b>résistance à la rifampicine = marqueur de MDR-TB</b> (si associée à l'isoniazide) ; test rapide <b>GeneXpert MTB/RIF</b> (rpoB).</li>
<li><span class="r">Inducteur enzymatique (CYP3A4)</span> : <span class="r">contraception orale inefficace</span> ; urines et larmes orange-rouge (attendu).</li>
</ul></div></div>

<div class="box or"><div class="bt">Nitro-imidazolés et nitrofuranes</div><div class="bb"><ul>
<li><b>Métronidazole</b> : bactéricide, <span class="r">actif seulement en anaérobiose</span> (cycle futile en aérobiose).</li>
<li>Spectre : anaérobies stricts (<i>Bacteroides</i>, <i>Clostridioides</i>, <i>Fusobacterium</i>), protozoaires, <i>H. pylori</i> (résistance fréquente).</li>
<li><b>Résistance</b> : <i>nim</i> (<i>Bacteroides</i>) réduit directement le nitro en amino non toxique ; <i>rdxA/frxA</i> (<i>H. pylori</i>) et <i>nfsA/nfsB</i> (<i>E. coli</i>) diminuent l'activation.</li>
<li><b>Nitrofurantoïne</b> : bactéricide aux concentrations urinaires ; <span class="r">usage urinaire uniquement</span> (cystite non compliquée).</li>
<li><span class="r">Piège</span> : effet type disulfirame avec l'alcool (classique d'examen, controversé en essais contrôlés).</li>
</ul></div></div>

</div>
</div>
