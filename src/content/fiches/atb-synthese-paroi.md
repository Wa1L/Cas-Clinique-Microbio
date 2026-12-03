---
title: "Antibiotiques agissant sur la synthèse de la paroi"
subtitle: "Fiche de révision – DEMS Microbiologie"
part: "Les Antibiotiques"
order: 152
---

<div class="banner">
  <div class="l1">
    <div class="t">Antibiotiques agissant sur la synthèse de la paroi</div>
    <div class="s">Fiche de révision – DEMS Microbiologie</div>
  </div>
  <div class="au">Dr. Wail NAMOUNE</div>
  <div class="l2"><b>Module</b> Antibiotiques et résistance · <b>Thème</b> Mécanismes d'action et de résistance · <b>Mots-clés</b> PLP, lipide II, D-Ala-D-Ala, β-lactamases, VanA · <b>Référentiel</b> CLSI M100</div>
</div>

<!-- SCHÉMA PRINCIPAL -->
<div class="box fig pu"><div class="bt">Schéma 1 — Synthèse du peptidoglycane : 3 étapes, 3 compartiments, 5 cibles antibiotiques</div><div class="bb">
<svg viewBox="0 0 760 210" xmlns="http://www.w3.org/2000/svg" font-family="Liberation Sans, Arial, sans-serif">
<defs>
  <marker id="a1" markerWidth="7" markerHeight="7" refX="6.2" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#555"/></marker>
  <marker id="a2" markerWidth="7" markerHeight="7" refX="6.2" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#6b2a78"/></marker>
  <g id="stop">
    <circle r="7.5" fill="#b3262c" stroke="#fff" stroke-width="1.2"/>
    <path d="M-3.4,-3.4 L3.4,3.4 M3.4,-3.4 L-3.4,3.4" stroke="#fff" stroke-width="2.1" stroke-linecap="round"/>
  </g>
</defs>

<!-- bandes de compartiment -->
<rect x="0" y="0" width="258" height="210" rx="5" fill="#eef3fb"/>
<rect x="262" y="0" width="236" height="210" rx="5" fill="#fdf3e1"/>
<rect x="502" y="0" width="258" height="210" rx="5" fill="#fbeaea"/>
<rect x="0" y="0" width="258" height="15" rx="5" fill="#1d4f9a"/><rect x="0" y="9" width="258" height="6" fill="#1d4f9a"/>
<rect x="262" y="0" width="236" height="15" rx="5" fill="#8a5a1c"/><rect x="262" y="9" width="236" height="6" fill="#8a5a1c"/>
<rect x="502" y="0" width="258" height="15" rx="5" fill="#b3262c"/><rect x="502" y="9" width="258" height="6" fill="#b3262c"/>
<text x="7" y="11" font-size="8.6" font-weight="700" fill="#fff">① CYTOPLASME — précurseurs nucléotidiques</text>
<text x="269" y="11" font-size="8.6" font-weight="700" fill="#fff">② MEMBRANE — cycle du transporteur C55</text>
<text x="509" y="11" font-size="8.6" font-weight="700" fill="#fff">③ PAROI / FACE EXTERNE — polymérisation</text>

<!-- ===== ZONE 1 ===== -->
<rect x="8" y="26" width="96" height="19" rx="3" fill="#8fb4e3" stroke="#1d4f9a" stroke-width="0.8"/>
<text x="56" y="39" font-size="8.4" font-weight="700" text-anchor="middle" fill="#0b2a55">UDP-GlcNAc</text>
<line x1="56" y1="45" x2="56" y2="66" stroke="#555" stroke-width="1.1" marker-end="url(#a1)"/>
<use href="#stop" x="56" y="55"/>
<text x="68" y="52" font-size="7.2" fill="#444">MurA · MurB</text>
<text x="68" y="62" font-size="7.6" font-weight="700" fill="#b3262c">FOSFOMYCINE</text>
<rect x="8" y="70" width="96" height="19" rx="3" fill="#8fb4e3" stroke="#1d4f9a" stroke-width="0.8"/>
<text x="56" y="83" font-size="8.4" font-weight="700" text-anchor="middle" fill="#0b2a55">UDP-MurNAc</text>
<line x1="56" y1="89" x2="56" y2="124" stroke="#555" stroke-width="1.1" marker-end="url(#a1)"/>
<text x="62" y="100" font-size="7.2" fill="#444">MurC → MurF</text>
<text x="62" y="109" font-size="7.2" fill="#444">+ L-Ala, D-Glu,</text>
<text x="62" y="118" font-size="7.2" fill="#444">DAP ou L-Lys</text>

<!-- voie D-Ala -->
<rect x="140" y="24" width="112" height="46" rx="3" fill="#fff" stroke="#777" stroke-width="0.7"/>
<text x="146" y="35" font-size="7.3" fill="#222">L-Ala <tspan fill="#555">—Alr→</tspan> D-Ala</text>
<text x="146" y="46" font-size="7.3" fill="#222">2 D-Ala <tspan fill="#555">—Ddl→</tspan> D-Ala-D-Ala</text>
<use href="#stop" x="153" y="59"/>
<text x="164" y="62" font-size="7.5" font-weight="700" fill="#b3262c">D-CYCLOSÉRINE</text>
<path d="M196,70 L196,116" stroke="#555" stroke-width="1.1" fill="none" marker-end="url(#a1)"/>
<text x="200" y="92" font-size="7.2" fill="#444">dipeptide</text>
<text x="200" y="101" font-size="7.2" fill="#444">terminal</text>

<!-- Park -->
<rect x="8" y="128" width="244" height="34" rx="3" fill="#8fb4e3" stroke="#1d4f9a" stroke-width="1"/>
<text x="130" y="140" font-size="8.4" font-weight="700" text-anchor="middle" fill="#0b2a55">UDP-MurNAc-pentapeptide (nucléotide de Park)</text>
<text x="130" y="155" font-size="7.6" text-anchor="middle" fill="#0b2a55">L-Ala · D-Glu · <tspan font-weight="700">DAP ou L-Lys</tspan> · D-Ala · <tspan font-weight="700" fill="#b3262c">D-Ala</tspan></text>
<rect x="8" y="166" width="244" height="26" rx="3" fill="#fdeaea" stroke="#b3262c" stroke-width="0.7"/>
<text x="13" y="177" font-size="7.4" font-weight="700" fill="#b3262c">D-Ala-D-Ala terminal = cible des glycopeptides</text>
<text x="13" y="187" font-size="7.1" fill="#444">3<tspan baseline-shift="super" font-size="5">e</tspan> acide aminé : méso-DAP (Gram– <tspan font-style="italic">et</tspan> bacilles Gram+) · L-Lys (cocci Gram+)</text>
<path d="M252,145 L268,145" stroke="#6b2a78" stroke-width="1.4" marker-end="url(#a2)"/>

<!-- ===== ZONE 2 ===== -->
<!-- bicouche -->
<rect x="266" y="92" width="228" height="7" fill="#c8b48a"/>
<rect x="266" y="121" width="228" height="7" fill="#c8b48a"/>
<rect x="266" y="99" width="228" height="22" fill="#f3e4c4"/>
<text x="270" y="89" font-size="6.8" fill="#8a5a1c">face externe (périplasme / paroi)</text>
<text x="270" y="138" font-size="6.8" fill="#8a5a1c">face interne (cytoplasme)</text>

<!-- bas : lipide I / II -->
<rect x="268" y="146" width="74" height="19" rx="3" fill="#e8a33d" stroke="#8a5a1c" stroke-width="0.8"/>
<text x="305" y="159" font-size="8.4" font-weight="700" text-anchor="middle">Lipide I</text>
<text x="268" y="176" font-size="7.2" fill="#444">MraY : Park + <tspan font-weight="700">C55-P</tspan></text>
<path d="M342,155 L376,155" stroke="#555" stroke-width="1.1" marker-end="url(#a1)"/>
<text x="359" y="150" font-size="7.2" text-anchor="middle" fill="#444">MurG</text>
<text x="359" y="168" font-size="7.2" text-anchor="middle" fill="#444">+ GlcNAc</text>
<rect x="378" y="146" width="80" height="19" rx="3" fill="#e8a33d" stroke="#8a5a1c" stroke-width="1"/>
<text x="418" y="159" font-size="8.4" font-weight="700" text-anchor="middle">Lipide II</text>
<text x="268" y="190" font-size="7.1" fill="#444">Lipide II = disaccharide-pentapeptide + <tspan font-weight="700">C55-PP</tspan></text>
<text x="268" y="200" font-size="7.1" fill="#444">(undécaprényl-pyrophosphate = transporteur lipidique)</text>

<!-- flip -->
<path d="M418,146 L418,104" stroke="#555" stroke-width="1.1" marker-end="url(#a1)"/>
<text x="424" y="134" font-size="7.2" fill="#444">flippase</text>
<text x="424" y="143" font-size="7.2" fill="#444">MurJ</text>
<rect x="378" y="74" width="80" height="19" rx="3" fill="#e8a33d" stroke="#8a5a1c" stroke-width="1"/>
<text x="418" y="87" font-size="8.4" font-weight="700" text-anchor="middle">Lipide II</text>
<path d="M458,83 L504,83" stroke="#6b2a78" stroke-width="1.4" marker-end="url(#a2)"/>

<!-- cycle C55 -->
<rect x="268" y="22" width="62" height="18" rx="3" fill="#cfcfcf" stroke="#777" stroke-width="0.7"/>
<text x="299" y="35" font-size="8.2" font-weight="700" text-anchor="middle">C55-PP</text>
<path d="M330,31 L372,31" stroke="#555" stroke-width="1.1" marker-end="url(#a1)"/>
<use href="#stop" x="351" y="31"/>
<rect x="374" y="22" width="56" height="18" rx="3" fill="#cfcfcf" stroke="#777" stroke-width="0.7"/>
<text x="402" y="35" font-size="8.2" font-weight="700" text-anchor="middle">C55-P</text>
<path d="M402,40 C402,58 330,58 305,58 L305,142" stroke="#555" stroke-width="1" fill="none" stroke-dasharray="3 2" marker-end="url(#a1)"/>
<text x="310" y="68" font-size="7" fill="#666">recyclage du transporteur</text>
<text x="268" y="52" font-size="7.4" font-weight="700" fill="#b3262c">BACITRACINE : séquestre le C55-PP</text>
<text x="436" y="31" font-size="7" fill="#444">dé-P</text>

<!-- ===== ZONE 3 ===== -->
<!-- chaînes glycanes -->
<g>
<line x1="516" y1="30" x2="744" y2="30" stroke="#888" stroke-width="1"/>
<line x1="516" y1="54" x2="744" y2="54" stroke="#888" stroke-width="1"/>
<g>
<circle cx="524" cy="30" r="4.6" fill="#1d4f9a"/><circle cx="542" cy="30" r="4.6" fill="#b3262c"/>
<circle cx="560" cy="30" r="4.6" fill="#1d4f9a"/><circle cx="578" cy="30" r="4.6" fill="#b3262c"/>
<circle cx="596" cy="30" r="4.6" fill="#1d4f9a"/><circle cx="614" cy="30" r="4.6" fill="#b3262c"/>
<circle cx="632" cy="30" r="4.6" fill="#1d4f9a"/><circle cx="650" cy="30" r="4.6" fill="#b3262c"/>
<circle cx="668" cy="30" r="4.6" fill="#1d4f9a"/><circle cx="686" cy="30" r="4.6" fill="#b3262c"/>
<circle cx="704" cy="30" r="4.6" fill="#1d4f9a"/><circle cx="722" cy="30" r="4.6" fill="#b3262c"/>
<circle cx="524" cy="54" r="4.6" fill="#1d4f9a"/><circle cx="542" cy="54" r="4.6" fill="#b3262c"/>
<circle cx="560" cy="54" r="4.6" fill="#1d4f9a"/><circle cx="578" cy="54" r="4.6" fill="#b3262c"/>
<circle cx="596" cy="54" r="4.6" fill="#1d4f9a"/><circle cx="614" cy="54" r="4.6" fill="#b3262c"/>
<circle cx="632" cy="54" r="4.6" fill="#1d4f9a"/><circle cx="650" cy="54" r="4.6" fill="#b3262c"/>
<circle cx="668" cy="54" r="4.6" fill="#1d4f9a"/><circle cx="686" cy="54" r="4.6" fill="#b3262c"/>
<circle cx="704" cy="54" r="4.6" fill="#1d4f9a"/><circle cx="722" cy="54" r="4.6" fill="#b3262c"/>
</g>
<line x1="578" y1="34" x2="578" y2="50" stroke="#2b8a4c" stroke-width="2"/>
<line x1="650" y1="34" x2="650" y2="50" stroke="#2b8a4c" stroke-width="2"/>
<line x1="722" y1="34" x2="722" y2="50" stroke="#2b8a4c" stroke-width="2"/>
<line x1="506" y1="30" x2="516" y2="30" stroke="#888" stroke-width="1" stroke-dasharray="2 2"/>
<line x1="506" y1="54" x2="516" y2="54" stroke="#888" stroke-width="1" stroke-dasharray="2 2"/>
</g>
<text x="508" y="68" font-size="7.1"><tspan fill="#1d4f9a" font-weight="700">● GlcNAc</tspan>  <tspan fill="#b3262c" font-weight="700">● MurNAc</tspan>  <tspan fill="#2b8a4c" font-weight="700">│ pont peptidique</tspan> <tspan fill="#444">(réticulation)</tspan></text>

<rect x="506" y="74" width="248" height="46" rx="3" fill="#fde9d0" stroke="#d9731a" stroke-width="0.9"/>
<text x="512" y="84" font-size="8" font-weight="700" fill="#7a3d00">A · TRANSGLYCOSYLATION (TG)</text>
<text x="512" y="94" font-size="7.3" fill="#222">Lipide II → allongement de la chaîne glycane</text>
<text x="512" y="103" font-size="7.3" fill="#222">PLP1a / 1b bifonctionnelles · RodA, FtsW (SEDS)</text>
<use href="#stop" x="520" y="113"/>
<text x="531" y="116" font-size="7.5" font-weight="700" fill="#b3262c">GLYCOPEPTIDES — fixent le substrat D-Ala-D-Ala</text>

<rect x="506" y="124" width="248" height="55" rx="3" fill="#fde9d0" stroke="#d9731a" stroke-width="0.9"/>
<text x="512" y="134" font-size="8" font-weight="700" fill="#7a3d00">B · TRANSPEPTIDATION (TP) = réticulation</text>
<text x="512" y="144" font-size="7.3" fill="#222">PLP (sérine-transpeptidases) : clivage du D-Ala terminal (5)</text>
<text x="512" y="153" font-size="7.3" fill="#222">→ pont D-Ala(4) — DAP / L-Lys de la chaîne voisine</text>
<text x="512" y="162" font-size="7.3" fill="#222">Intermédiaire acyl-enzyme transitoire sur la sérine</text>
<use href="#stop" x="520" y="172"/>
<text x="531" y="175" font-size="7.5" font-weight="700" fill="#b3262c">β-LACTAMINES — mime du D-Ala-D-Ala : PLP acylée stable</text>

<path d="M630,179 L630,184" stroke="#555" stroke-width="1.1" marker-end="url(#a1)"/>
<rect x="506" y="186" width="248" height="22" rx="3" fill="#fff" stroke="#b3262c" stroke-width="0.9"/>
<text x="630" y="195" font-size="7.5" font-weight="700" text-anchor="middle" fill="#b3262c">Paroi non réticulée → fragilité osmotique</text>
<text x="630" y="204" font-size="7.5" font-weight="700" text-anchor="middle" fill="#b3262c">+ activation des autolysines → LYSE (bactéricidie)</text>
</svg>
<div class="cap"><b style="color:#1d4f9a">cytoplasme</b> · <b style="color:#8a5a1c">membrane (C55)</b> · <b style="color:#b3262c">paroi</b> · <b style="color:#d9731a">réactions des PLP</b> · <b style="color:#b3262c">⊗ = blocage par un ATB</b>. <b>Molécules</b> — β-lactamines : pénames, céphèmes C1G–C5G, carbapénèmes, aztréonam · glycopeptides : vancomycine, teicoplanine, lipoglycopeptides (dalbavancine, oritavancine) · fosfomycine-trométamol · D-cyclosérine (2<sup>e</sup> ligne antituberculeuse) · bacitracine (topique).</div>
</div></div>

<!-- SCHÉMAS DE RÉSISTANCE -->
<div class="figrow">
<div class="box fig dr"><div class="bt">Schéma 2 — β-lactamines : 4 mécanismes de résistance</div><div class="bb">
<svg viewBox="0 0 380 118" xmlns="http://www.w3.org/2000/svg" font-family="Liberation Sans, Arial, sans-serif">
<defs>
  <marker id="b1" markerWidth="7" markerHeight="7" refX="6.2" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#555"/></marker>
  <marker id="b2" markerWidth="7" markerHeight="7" refX="6.2" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#a02024"/></marker>
  <marker id="b3" markerWidth="7" markerHeight="7" refX="6.2" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#6b2a78"/></marker>
</defs>
<!-- enveloppe Gram– -->
<rect x="0" y="26" width="380" height="8" fill="#9aa6b2"/>
<rect x="0" y="96" width="380" height="8" fill="#9aa6b2"/>
<rect x="0" y="34" width="380" height="62" fill="#f2f5f8"/>
<text x="3" y="12" font-size="7" font-weight="700" fill="#555">MILIEU EXTÉRIEUR</text>
<text x="3" y="44" font-size="6.9" fill="#667">membrane externe</text>
<text x="3" y="114" font-size="6.9" fill="#667">membrane interne</text>
<text x="3" y="70" font-size="6.9" font-style="italic" fill="#667">périplasme</text>

<!-- antibiotique -->
<ellipse cx="78" cy="12" rx="17" ry="7" fill="#2b8a4c"/><text x="78" y="15" font-size="7.2" font-weight="700" fill="#fff" text-anchor="middle">β-lact</text>

<!-- 2 : porines -->
<rect x="66" y="24" width="24" height="12" rx="2" fill="#e8a33d" stroke="#8a5a1c" stroke-width="0.7"/>
<path d="M78,36 L78,54" stroke="#555" stroke-width="1.2" marker-end="url(#b1)"/>
<rect x="104" y="24" width="24" height="12" rx="2" fill="#dcdcdc" stroke="#999" stroke-width="0.7" stroke-dasharray="2 1.5"/>
<circle cx="138" cy="18" r="7.5" fill="#a02024"/><text x="138" y="21" font-size="8.6" font-weight="700" fill="#fff" text-anchor="middle">2</text>
<text x="149" y="16" font-size="7.5" font-weight="700" fill="#a02024">Imperméabilité</text>
<text x="149" y="25" font-size="7" fill="#333">perte de porines (OmpK35/36, OprD)</text>

<!-- 1 : enzyme -->
<ellipse cx="96" cy="68" rx="42" ry="13" fill="#a02024"/>
<text x="96" y="71" font-size="8" font-weight="700" fill="#fff" text-anchor="middle">β-lactamase</text>
<path d="M78,54 L78,55" stroke="none"/>
<circle cx="150" cy="68" r="7.5" fill="#a02024"/><text x="150" y="71" font-size="8.6" font-weight="700" fill="#fff" text-anchor="middle">1</text>
<text x="161" y="66" font-size="7.5" font-weight="700" fill="#a02024">Inactivation enzymatique</text>
<text x="161" y="75" font-size="7" fill="#333">hydrolyse du cycle β-lactame</text>

<!-- 3 : efflux -->
<rect x="334" y="22" width="20" height="82" rx="5" fill="#6b2a78" stroke="#4a1c55" stroke-width="0.8"/>
<path d="M344,100 L344,8" stroke="#6b2a78" stroke-width="1.5" marker-end="url(#b3)"/>
<circle cx="322" cy="44" r="7.5" fill="#a02024"/><text x="322" y="47" font-size="8.6" font-weight="700" fill="#fff" text-anchor="middle">3</text>
<text x="312" y="42" font-size="7.5" font-weight="700" fill="#6b2a78" text-anchor="end">Efflux actif</text>
<text x="312" y="51" font-size="7" fill="#333" text-anchor="end">AcrAB-TolC, MexAB-OprM</text>

<!-- 4 : cible -->
<rect x="96" y="82" width="54" height="14" rx="2" fill="#2b8a4c"/><text x="123" y="93" font-size="7.8" font-weight="700" fill="#fff" text-anchor="middle">PLP</text>
<rect x="158" y="82" width="68" height="14" rx="2" fill="#d9731a" stroke="#8a5a1c" stroke-width="0.8"/>
<text x="192" y="93" font-size="7.3" font-weight="700" fill="#fff" text-anchor="middle">PLP modifiée</text>
<circle cx="240" cy="89" r="7.5" fill="#a02024"/><text x="240" y="92" font-size="8.6" font-weight="700" fill="#fff" text-anchor="middle">4</text>
<text x="252" y="87" font-size="7.5" font-weight="700" fill="#a02024">Cible modifiée</text>
<text x="252" y="96" font-size="7" fill="#333">↓ affinité pour l'ATB</text>

</svg>
<div class="cap">Numérotation = <b>ordre de fréquence</b> ; <b>2 et 3 n'existent pas chez les Gram+</b>. Mécanismes <b>cumulatifs</b> : BLSE/AmpC + perte de porines → R aux carbapénèmes sans carbapénémase.</div>
</div></div>

<div class="box fig dr"><div class="bt">Schéma 3 — Glycopeptides : substitution de la cible (opéron van)</div><div class="bb">
<svg viewBox="0 0 380 140" xmlns="http://www.w3.org/2000/svg" font-family="Liberation Sans, Arial, sans-serif">
<defs>
  <marker id="c1" markerWidth="7" markerHeight="7" refX="6.2" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z" fill="#555"/></marker>
</defs>
<!-- sensible -->
<rect x="0" y="0" width="380" height="46" rx="4" fill="#eef7f0" stroke="#2b8a4c" stroke-width="0.8"/>
<text x="6" y="12" font-size="7.8" font-weight="700" fill="#2b8a4c">SENSIBLE — précurseur se terminant par D-Ala–D-Ala</text>
<rect x="6" y="16" width="52" height="19" rx="3" fill="#cfcfcf" stroke="#888" stroke-width="0.6"/><text x="32" y="29" font-size="7.6" text-anchor="middle">…L-Lys</text>
<rect x="60" y="16" width="42" height="19" rx="3" fill="#8fb4e3" stroke="#1d4f9a" stroke-width="0.7"/><text x="81" y="29" font-size="7.8" font-weight="700" text-anchor="middle">D-Ala</text>
<rect x="104" y="16" width="42" height="19" rx="3" fill="#8fb4e3" stroke="#1d4f9a" stroke-width="0.7"/><text x="125" y="29" font-size="7.8" font-weight="700" text-anchor="middle">D-Ala</text>
<g stroke="#b3262c" stroke-width="1.1" stroke-dasharray="2 2">
<line x1="146" y1="21" x2="182" y2="21"/><line x1="146" y1="25" x2="182" y2="25"/><line x1="146" y1="29" x2="182" y2="29"/><line x1="146" y1="33" x2="182" y2="33"/><line x1="146" y1="37" x2="182" y2="37"/>
</g>
<rect x="184" y="14" width="66" height="23" rx="5" fill="#b3262c"/><text x="217" y="29" font-size="7.8" font-weight="700" fill="#fff" text-anchor="middle">Vancomycine</text>
<text x="256" y="26" font-size="7.6" font-weight="700" fill="#222">5 liaisons hydrogène</text>
<text x="256" y="37" font-size="7.4" fill="#222">→ encombrement : TG + TP bloquées</text>

<!-- résistant -->
<rect x="0" y="44" width="380" height="46" rx="4" fill="#fdeaea" stroke="#a02024" stroke-width="0.8"/>
<text x="6" y="60" font-size="7.8" font-weight="700" fill="#a02024">RÉSISTANT — VanA / VanB : D-Ala–D-Lac (VanC : D-Ala–D-Ser)</text>
<rect x="6" y="66" width="52" height="19" rx="3" fill="#cfcfcf" stroke="#888" stroke-width="0.6"/><text x="32" y="71" font-size="7.6" text-anchor="middle">…L-Lys</text>
<rect x="60" y="66" width="42" height="19" rx="3" fill="#8fb4e3" stroke="#1d4f9a" stroke-width="0.7"/><text x="81" y="71" font-size="7.8" font-weight="700" text-anchor="middle">D-Ala</text>
<rect x="104" y="66" width="42" height="19" rx="3" fill="#d9731a" stroke="#8a5a1c" stroke-width="0.7"/><text x="125" y="71" font-size="7.8" font-weight="700" fill="#fff" text-anchor="middle">D-Lac</text>
<g stroke="#b3262c" stroke-width="1.1" stroke-dasharray="2 2">
<line x1="146" y1="62" x2="182" y2="62"/><line x1="146" y1="66" x2="182" y2="66"/><line x1="146" y1="70" x2="182" y2="70"/><line x1="146" y1="74" x2="182" y2="74"/>
</g>
<path d="M156,58 L172,80 M172,58 L156,80" stroke="#a02024" stroke-width="2.2"/>
<rect x="184" y="57" width="66" height="23" rx="5" fill="#fff" stroke="#b3262c" stroke-width="0.9" stroke-dasharray="3 2"/><text x="217" y="72" font-size="7.8" font-weight="700" fill="#b3262c" text-anchor="middle">Vancomycine</text>
<text x="256" y="66" font-size="7.6" font-weight="700" fill="#222">4 liaisons H + répulsion</text>
<text x="256" y="77" font-size="7.4" fill="#222">→ affinité ÷ ≈ 1000</text>

<!-- opéron -->
<rect x="0" y="88" width="380" height="52" rx="4" fill="#f3eaf5" stroke="#6b2a78" stroke-width="0.8"/>
<text x="6" y="99" font-size="7.8" font-weight="700" fill="#6b2a78">Opéron van — inductible, 3 fonctions obligatoires</text>
<g font-size="7.4" font-weight="700" text-anchor="middle" fill="#fff">
<rect x="6" y="104" width="62" height="16" rx="3" fill="#6b2a78"/><text x="37" y="116">vanS / vanR</text>
<rect x="72" y="104" width="48" height="16" rx="3" fill="#1d4f9a"/><text x="96" y="116">vanH</text>
<rect x="124" y="104" width="48" height="16" rx="3" fill="#1d4f9a"/><text x="148" y="116">vanA</text>
<rect x="176" y="104" width="48" height="16" rx="3" fill="#a02024"/><text x="200" y="116">vanX</text>
</g>
<path d="M68,112 L72,112" stroke="#555" stroke-width="1" marker-end="url(#c1)"/>
<path d="M120,112 L124,112" stroke="#555" stroke-width="1" marker-end="url(#c1)"/>
<path d="M172,112 L176,112" stroke="#555" stroke-width="1" marker-end="url(#c1)"/>
<text x="6" y="126" font-size="7.2" font-weight="700" fill="#6b2a78">VanA : <tspan font-weight="400" fill="#222">Tn<tspan font-weight="700">1546</tspan> — induit par vancomycine ET teicoplanine → les deux R.</tspan></text>
<text x="6" y="135" font-size="7.2" font-weight="700" fill="#a02024">VanB : <tspan font-weight="400" fill="#222">Tn1547 / Tn5382 / Tn1549 — induit par la vancomycine seule → <tspan font-weight="700">teicoplanine S</tspan>.</tspan></text>
</svg>
<div class="cap">C'est la <b>différence d'inducteur</b>, non le niveau de CMI, qui explique le phénotype teicoplanine-S de VanB.</div>
</div></div>
</div>

<div class="cols">

<!-- COLONNE GAUCHE -->
<div class="col">

<div class="box rd"><div class="bt">Mécanismes d'action — points discriminants</div><div class="bb"><ul>
<li><span class="h">β-lactamines</span> : acyl-enzyme <b>stable</b> sur la sérine de la PLP → TP bloquée + <b>autolysines</b> → lyse. <b>Bactéricide temps-dépendant (T &gt; CMI)</b>, actif seulement sur les bactéries <b>en croissance</b>.</li>
<li><span class="h">Glycopeptides</span> : ≈ 1450 Da, fixent le <b>substrat</b> (5 liaisons H), pas une enzyme → TG <b>et</b> TP bloquées. <span class="r">Trop volumineux pour la membrane externe → inactifs sur Gram–.</span></li>
<li><span class="h">Fosfomycine</span> : analogue du PEP, <b>liaison covalente</b> Cys115 de MurA. Entrée par <b>UhpT</b> (<b>induit par le G6P</b>) et <b>GlpT</b> (induit par le G3P — <span class="r">pas par le G6P</span>).</li>
<li><span class="h">D-cyclosérine</span> : inhibe Alr <b>et</b> Ddl. <span class="h">Bacitracine</span> : complexe C55-PP + Zn<sup>2+</sup>.</li>
</ul></div></div>

<div class="box br"><div class="bt">Spectres et résistances naturelles</div><div class="bb"><ul>
<li><b>β-lactamines</b> : inactives sans paroi (<i>Mycoplasma</i>). <span class="r">Entérocoques et <i>Listeria</i> : R naturelle à <b>toute la classe des céphalosporines</b></span> (CLSI Appendix B).</li>
<li><b>Glycopeptides</b> : Gram+ seulement (SARM, entérocoques, <i>Clostridioides difficile</i> per os). R naturelle : Gram–, <i>Leuconostoc</i>, <i>Pediococcus</i>, la plupart des <i>Lactobacillus</i>, <i>E. gallinarum</i> / <i>E. casseliflavus</i>.</li>
</ul></div></div>

<div class="box db"><div class="bt">Détection au laboratoire — CLSI M100</div><div class="bb">
<table class="mt">
  <tr><th>Cible</th><th>Méthode et seuil CLSI</th></tr>
  <tr><td>BLSE · AmpC</td><td>Disques combinés céfotaxime <i>et</i> ceftazidime 30 µg ± clav. → <b>Ø ≥ +5 mm</b> (<i>E. coli</i>, <i>Klebsiella</i>, <i>P. mirabilis</i>). <span class="r">Non requis pour interpréter les C3G (M100-S20)</span>. <b>AmpC</b> : <span class="r">aucune méthode ni critère standardisé</span> ; céfoxitine R ni sensible ni spécifique</td></tr>
  <tr><td>Carbapé-némases</td><td><b>Carba NP</b> (3B, moins sensible pour OXA-48-like) ou <b>mCIM</b> (3C) ; <b>eCIM</b> pour les MBL, <span class="r">Enterobacterales seulement</span></td></tr>
  <tr><td>SARM</td><td>Céfoxitine 30 µg (35 °C ± 2) : <b><i>S. aureus</i>/<i>S. lugdunensis</i> ≤ 21 mm = R</b> ; <b>SCN ≤ 24 mm = R</b>. <span class="r">Latex PLP2a et PCR <i>mecA</i> ratent <i>mecC</i></span></td></tr>
  <tr><td>Vanco-mycine</td><td><i>S. aureus</i> : <span class="r">pas de Ø critique → CMI</span> (S ≤ 2 · VISA 4–8 · R ≥ 16) ± BHI-vanco 6. <b>Entérocoque</b> : diffusion <b>valide</b> 30 µg (S ≥ 17 · I 15–16 · R ≤ 14), lecture 24 h en lumière transmise. <span class="r">Teicoplanine : critères retirés (M100-Ed36)</span></td></tr>
  <tr><td>Fosfo-mycine</td><td>Gélose MHA + G6P 25 µg/mL ; disque 200 µg + G6P 50 µg. <span class="r">Bouillon proscrit ; critères limités aux urines à <i>E. coli</i> et <i>E. faecalis</i></span></td></tr>
</table>
</div></div>

</div>

<!-- COLONNE DROITE -->
<div class="col">

<div class="box dr"><div class="bt">Résistance aux β-LACTAMINES — du plus fréquent au plus rare</div><div class="bb">
<table class="mt">
  <tr><th class="c">N°</th><th>Mécanisme</th><th>Exemples et conséquences</th></tr>
  <tr><td class="c">1</td><td>Inactivation enzymatique</td><td><b>A</b> : pénicillinases (<i>blaZ</i>, TEM-1), <b>BLSE = CTX-M</b> ++, KPC · <b>C</b> : AmpC · <b>D</b> : OXA-48 · <b>B = MBL</b> (NDM, VIM, IMP)</td></tr>
  <tr><td class="c">2</td><td>Cible modifiée (PLP de faible affinité)</td><td><b>PLP2a</b> (<i>mecA</i>) / <b>PLP2c</b> (<i>mecC</i>) = SARM · mosaïques = pneumocoque · PLP5 = <i>E. faecium</i> · PLP3 mutée = BLNAR</td></tr>
  <tr><td class="c">3</td><td>Imperméabilité (↓ porines)</td><td>OmpK35/36, <b>OprD</b> (imipénème). Seule : bas niveau ; <b>+ BLSE ou AmpC → R aux carbapénèmes sans carbapénémase</b></td></tr>
  <tr><td class="c">4</td><td>Efflux actif</td><td>AcrAB-TolC, MexAB-OprM. <span class="r">Exceptionnellement seul en cause</span> : amplifie 1 et 3</td></tr>
</table>
</div></div>

<div class="box dr"><div class="bt">Résistance aux GLYCOPEPTIDES — du plus fréquent au plus rare</div><div class="bb">
<table class="mt">
  <tr><th class="c">N°</th><th>Mécanisme</th><th>Exemples et conséquences</th></tr>
  <tr><td class="c">1</td><td>Cible substituée acquise (D-Ala-D-Lac)</td><td><b>VanA</b> (Tn<i>1546</i>) : vanco <b>et</b> teico R · <b>VanB</b> : vanco R, <b>teico S</b>. ERV, surtout <i>E. faecium</i></td></tr>
  <tr><td class="c">2</td><td>Cible substituée intrinsèque (D-Ala-D-Ser)</td><td><b>VanC</b> chromosomique constitutif : <i>E. gallinarum</i>, <i>E. casseliflavus</i> — bas niveau</td></tr>
  <tr><td class="c">3</td><td>Paroi épaissie (cibles « leurres »)</td><td><b>hVISA / VISA</b> (<i>S. aureus</i>) : ↑ progressive de la CMI, pas de gène acquis</td></tr>
  <tr><td class="c">4</td><td>Transfert de <i>vanA</i> au staphylocoque</td><td><b>VRSA</b> : exceptionnel, à déclarer</td></tr>
</table>
</div></div>

<div class="box dr"><div class="bt">Résistance aux AUTRES inhibiteurs de la paroi</div><div class="bb">
<table class="mt">
  <tr><th>ATB</th><th class="c">N°</th><th>Mécanisme</th></tr>
  <tr><td rowspan="3">Fosfomycine</td><td class="c">1</td><td>Mutation des transporteurs <b>GlpT</b> ou <b>UhpT</b> — <span class="r">sélection rapide en monothérapie</span></td></tr>
  <tr><td class="c">2</td><td>Inactivation : <b>FosA</b> (Gram–), <b>FosB</b> (<i>S. aureus</i>)</td></tr>
  <tr><td class="c">3</td><td>Mutation de <b>MurA</b> (Cys115) — rare</td></tr>
  <tr><td>Bacitracine · D-cyclosérine</td><td class="c">1</td><td>Efflux ABC (BceAB, BcrABC) et surproduction de C55-P · surexpression d'<i>alr</i> / <i>ddl</i></td></tr>
</table>
</div></div>

<div class="box gr"><div class="bt">Implications thérapeutiques</div><div class="bb">
<p><b>BLSE</b> → carbapénème · <b>AmpC</b> → céfépime ou carbapénème · <b>KPC / OXA-48</b> → ceftazidime-avibactam (<span class="r">inactif sur MBL</span>) · <b>MBL</b> → aztréonam + ceftazidime-avibactam (CLSI Table 3D : élution de disques en bouillon) · <b>SARM</b> → vancomycine, daptomycine, linézolide, ceftaroline · <b>ERV</b> → linézolide, daptomycine. Inhibiteurs : clavulanate, tazobactam, sulbactam, avibactam, vaborbactam, relebactam.</p>
</div></div>
</div>
</div>

<div class="box key"><div class="bt">À retenir / pièges d'examen</div><div class="bb"><ul>
<li><span class="r">β-lactamines : cible = une enzyme (PLP) ; glycopeptides : cible = le substrat (D-Ala-D-Ala)</span> → résistances opposées. <b>Hiérarchie</b> : β-lactamines = enzyme ≫ cible ≫ porines &gt; efflux ; glycopeptides = <i>van</i> acquis ≫ épaississement pariétal.</li>
<li><span class="r">Le G6P induit UhpT, pas GlpT</span> (induit par le G3P) · <span class="r">VanB reste teicoplanine-S parce que la teicoplanine n'induit pas l'opéron</span>, non par conservation de l'affinité.</li>
</ul></div></div>
