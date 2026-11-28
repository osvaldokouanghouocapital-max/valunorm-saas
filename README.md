<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ValuNorm - BAIIA Normalisé</title>
<style>
*{box-sizing:border-box;font-family:Inter,system-ui,Arial} body{margin:0;background:#0F2A44;color:#0F2A44}
header{background:#0F2A44;color:#fff;padding:18px 22px;display:flex;justify-content:space-between;align-items:center}
header b{font-size:26px;letter-spacing:1px} header span{font-size:12px;opacity:.7}
.wrap{max-width:1100px;margin:0 auto;padding:18px}
.card{background:#fff;border-radius:16px;padding:18px;margin-bottom:14px;box-shadow:0 10px 30px rgba(0,0,0,.15)}
h2{margin:0 0 6px} .sub{color:#64748B;font-size:13px;margin-bottom:14px}
.grid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px} @media(max-width:800px){.grid{grid-template-columns:1fr}}
label{font-size:12px;font-weight:700;color:#475569;display:block;margin:12px 0 4px}
input{width:100%;padding:11px;border:1.5px solid #E2E8F0;border-radius:10px;font-size:15px}
input:focus{outline:none;border-color:#4F46E5}
.row{display:flex;gap:10px;align-items:end} .row input{flex:1}
.btn{background:#4F46E5;color:#fff;border:0;padding:13px 18px;border-radius:10px;font-weight:800;cursor:pointer;width:100%;font-size:15px}
.btn2{background:#0F2A44} .btn3{background:#fff;color:#0F2A44;border:1.5px solid #E2E8F0}
.kpi{display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px} .kpi div{background:#EEF2F6;border-radius:12px;padding:14px;text-align:center}
.kpi b{font-size:22px} .kpi span{font-size:11px;color:#64748B;font-weight:700}
table{width:100%;border-collapse:collapse;font-size:14px} th{background:#0F2A44;color:#fff;padding:10px;text-align:left} td{padding:10px;border-bottom:1px solid #E2E8F0}
.total{background:#EEF2F6;font-weight:800}
.norm{border:1px solid #E2E8F0;border-radius:12px;padding:12px;margin-bottom:10px}
.badge{display:inline-block;background:#DCFCE7;color:#166534;padding:4px 10px;border-radius:20px;font-size:11px;font-weight:800}
@media print{body{background:#fff} header,.no-print{display:none!important} .wrap{padding:0} .card{box-shadow:none;border:0;border-radius:0;page-break-inside:avoid}}
</style>
</head>
<body>
<header><div><b>VALU NORM</b><br><span>RAPPORT DE BAIIA NORMALISÉ • CONFIDENTIEL</span></div><div style="text-align:right"><b>CPA / CBV</b><br><span>ValuNorm V1</span></div></header>
<div class="wrap">
<div class="card no-print">
<h2>1. Entreprise</h2><div class="sub">C'est toi qui entre les chiffres, ValuNorm calcule tout.</div>
<label>Nom de l'entreprise</label><input id="nom" value="Les Délices de Marie Inc.">
<label>Période - Année la plus récente</label><input id="annee" type="number" value="2025">
</div>
<div class="card no-print"><h2>2. Chiffres des 3 années</h2><div class="sub">Mets les chiffres des états financiers.</div><div class="grid" id="annees"></div></div>
<div class="card no-print"><h2>3. Normalisations - Année la plus récente</h2><div class="sub">Ajoute chaque normalisation avec sa justification.</div><div id="norms"></div><button class="btn btn3" onclick="addNorm()">+ Ajouter une normalisation</button></div>
<div class="card no-print"><button class="btn" onclick="calculer()">⚡ CALCULER & GÉNÉRER LE RAPPORT COMPLET</button><br><br><button class="btn btn2" onclick="window.print()">🖨️ TÉLÉCHARGER / IMPRIMER EN PDF (11 pages)</button><p style="font-size:12px;color:#64748B;text-align:center">Astuce : Dans l'impression, choisis "Enregistrer au format PDF"</p></div>
<div id="printArea"></div>
</div>
<script>
let normes=[
{nom:"Salaire du propriétaire sous le marché",montant:45000,just:"Propriétaire se verse 35 000$. Salaire de marché 80 000$. Différence 45 000$.",source:"PDF p.4 Note 8"},
{nom:"Dépenses personnelles - Véhicule",montant:18500,just:"Véhicule utilisé à 70% pour usage personnel. Partie personnelle passée en dépense.",source:"PDF p.5 Compte 5120"},
{nom:"Loyer supérieur au marché (lié)",montant:22000,just:"Loyer payé 78 000$. Loyer marché 56 000$. Excédent versé à société liée.",source:"PDF p.6 Bail"},
{nom:"Frais non récurrents - Litige",montant:13000,just:"Frais d'avocat ponctuels, litige réglé en 2025. Ne se reproduira pas.",source:"PDF p.7 Note 12"},
];
function fmt(n){return n.toLocaleString('fr-CA',{maximumFractionDigits:0})+' $';}
function buildYears(){
let y=parseInt(document.getElementById('annee').value)||2025;let h='';
[y-2,y-1,y].forEach(yr=>{
h+=`<div style="background:#F8FAFC;padding:14px;border-radius:12px;border:1px solid #E2E8F0"><b style="font-size:18px">${yr}</b><br><span style="font-size:11px;color:#64748B">Exercice ${yr}</span>
<label>Revenus</label><input type="number" id="rev${yr}" value="${yr==y?2248000:yr==y-1?2015000:1842000}">
<label>Coût des marchandises (CMV)</label><input type="number" id="cmv${yr}" value="${yr==y?1102400:yr==y-1?985000:902000}">
<label>Charges d'exploitation</label><input type="number" id="chg${yr}" value="${yr==y?624300:yr==y-1?577600:527500}">
<label>Amortissement</label><input type="number" id="amo${yr}" value="42000">
<label>Intérêts</label><input type="number" id="int${yr}" value="18000">
<label>Impôts</label><input type="number" id="imp${yr}" value="35000"></div>`;});
document.getElementById('annees').innerHTML=h;}
function renderNorms(){
document.getElementById('norms').innerHTML=normes.map((n,i)=>`
<div class="norm"><div class="row">
<input value="${n.nom}" oninput="normes[${i}].nom=this.value" placeholder="Ex: Salaire propriétaire">
<input type="number" value="${n.montant}" oninput="normes[${i}].montant=+this.value||0">
<button onclick="normes.splice(${i},1);renderNorms()" style="background:#FEE2E2;border:0;padding:11px 14px;border-radius:10px;cursor:pointer">✕</button></div>
<label>Justification</label><input value="${n.just}" oninput="normes[${i}].just=this.value">
<label>Source - PDF page / Note</label><input value="${n.source}" oninput="normes[${i}].source=this.value"></div>`).join('');}
function addNorm(){normes.push({nom:"",montant:0,just:"",source:""});renderNorms();}
function calculer(){
let y=parseInt(document.getElementById('annee').value)||2025;
let nom=document.getElementById('nom').value||'Entreprise';
let years=[y-2,y-1,y].map(yr=>{
let rev=+document.getElementById('rev'+yr).value||0;
let cmv=+document.getElementById('cmv'+yr).value||0;
let chg=+document.getElementById('chg'+yr).value||0;
let amo=+document.getElementById('amo'+yr).value||0;
let intr=+document.getElementById('int'+yr).value||0;
let imp=+document.getElementById('imp'+yr).value||0;
let benefice=rev-cmv-chg-amo-intr-imp;
let baiia=benefice+amo+intr+imp;
return {yr,rev,cmv,chg,amo,intr,imp,benefice,baiia};});
let totalNorm=normes.reduce((a,b)=>a+b.montant,0);
let baiiaNorm=years[2].baiia+totalNorm;
let croissance=((years[2].baiia-years[0].baiia)/years[0].baiia*100).toFixed(1);
let marge=(baiiaNorm/years[2].rev*100).toFixed(1);
let html=`
<div class="card"><span class="badge">PAGE 1 / 11 - RÉSUMÉ</span><h2 style="margin-top:10px">${nom}</h2><p class="sub">Exercices ${y-2} • ${y-1} • ${y} • Réf : VN-${y}-0142</p>
<div class="kpi">${years.map(v=>`<div><span>BAIIA NORMALISÉ • ${v.yr}</span><br><b>${fmt(v.yr==y?baiiaNorm:v.baiia)}</b><br><span>Revenus : ${fmt(v.rev)}</span></div>`).join('')}</div>
<h3>Sommaire - Année ${y}</h3><table><tr><th>Poste</th><th style="text-align:right">Montant</th></tr>
<tr><td>Revenus totaux</td><td style="text-align:right">${fmt(years[2].rev)}</td></tr>
<tr><td>Moins : CMV</td><td style="text-align:right">(${fmt(years[2].cmv)})</td></tr>
<tr><td>Moins : Charges d'exploitation</td><td style="text-align:right">(${fmt(years[2].chg)})</td></tr>
<tr class="total"><td>BAIIA non ajusté</td><td style="text-align:right">${fmt(years[2].baiia)}</td></tr>
<tr><td>+ Normalisations totales</td><td style="text-align:right">+ ${fmt(totalNorm)}</td></tr>
<tr class="total"><td>= BAIIA NORMALISÉ ${y}</td><td style="text-align:right">${fmt(baiiaNorm)}</td></tr></table></div>
<div class="card"><span class="badge">PAGE 2 / 11 - DÉTAIL DES NORMALISATIONS</span><h2 style="margin-top:10px">Détail des normalisations - ${y}</h2>
<table><tr><th>#</th><th>Normalisation</th><th>Justification</th><th>Source</th><th style="text-align:right">Montant</th></tr>
${normes.map((n,i)=>`<tr><td>${i+1}</td><td><b>${n.nom}</b></td><td>${n.just}</td><td>${n.source}</td><td style="text-align:right"><b>+ ${fmt(n.montant)}</b></td></tr>`).join('')}
<tr class="total"><td colspan="4">TOTAL NORMALISATIONS</td><td style="text-align:right">+ ${fmt(totalNorm)}</td></tr></table></div>
<div class="card"><span class="badge">PAGE 3 / 11 - NOTES & MÉTHODE</span><h2>Méthode</h2>
<p><b>1. Définition :</b> BAIIA = Bénéfice Avant Intérêts, Impôts et Amortissement.</p>
<p><b>2. Sources :</b> États financiers ${y-2}-${y} fournis par le client.</p>
<p><b>3. Règle ValuNorm :</b> Si une normalisation n'a pas de justification, elle n'apparaît pas.</p>
<p><b>4. Limites :</b> Ce rapport ne constitue pas une évaluation formelle. Il prépare le travail du CPA / CBV.</p></div>
<div class="card"><span class="badge">PAGE 4 / 11 - TABLEAU 3 ANS COMPLET</span><h2>Tableau comparatif 3 ans</h2>
<table><tr><th>Poste</th>${years.map(v=>`<th style="text-align:right">${v.yr}</th>`).join('')}</tr>
<tr><td>Revenus</td>${years.map(v=>`<td style="text-align:right">${fmt(v.rev)}</td>`).join('')}</tr>
<tr><td>CMV</td>${years.map(v=>`<td style="text-align:right">(${fmt(v.cmv)})</td>`).join('')}</tr>
<tr><td>Charges</td>${years.map(v=>`<td style="text-align:right">(${fmt(v.chg)})</td>`).join('')}</tr>
<tr><td>Amortissement</td>${years.map(v=>`<td style="text-align:right">(${fmt(v.amo)})</td>`).join('')}</tr>
<tr><td>Intérêts</td>${years.map(v=>`<td style="text-align:right">(${fmt(v.intr)})</td>`).join('')}</tr>
<tr><td>Impôts</td>${years.map(v=>`<td style="text-align:right">(${fmt(v.imp)})</td>`).join('')}</tr>
<tr class="total"><td>
