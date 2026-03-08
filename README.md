# A.C.E-LYCEE-MODERNE-DE-TREICHVILLE-
Logiciel de gestion établissement 

<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Logiciel du Censeur - Lycée Moderne de Treichville</title>

<style>

body{
font-family:Arial;
background:#f4f6f7;
padding:20px;
}

h1{
text-align:center;
color:#2c3e50;
}

.container{
background:white;
padding:20px;
border-radius:10px;
max-width:1000px;
margin:auto;
box-shadow:0 0 10px rgba(0,0,0,0.2);
}

input, select{
width:100%;
padding:10px;
margin:5px 0;
border-radius:5px;
border:1px solid #ccc;
}

button{
padding:10px;
border:none;
border-radius:5px;
margin-top:10px;
width:100%;
font-size:16px;
cursor:pointer;
color:white;
}

.add{
background:#27ae60;
}

.print{
background:#2980b9;
}

table{
width:100%;
border-collapse:collapse;
margin-top:20px;
}

th,td{
border:1px solid #ccc;
padding:8px;
text-align:center;
}

th{
background:#2c3e50;
color:white;
}

@media print{
button{
display:none;
}
}

</style>

</head>

<body>

<h1>Logiciel de l'ACE</h1>
<h2 style="text-align:center">Lycée Moderne de Treichville</h2>

<div class="container">

<h2>Gestion Emploi du Temps</h2>

<input type="text" id="classeEDT" placeholder="Classe">
<input type="text" id="matiereEDT" placeholder="Matière">
<input type="text" id="profEDT" placeholder="Enseignant">
<input type="text" id="jourEDT" placeholder="Jour">
<input type="text" id="heureEDT" placeholder="Heure">

<button class="add" onclick="ajouterEDT()">Ajouter Cours</button>

<table>

<thead>
<tr>
<th>Classe</th>
<th>Matière</th>
<th>Enseignant</th>
<th>Jour</th>
<th>Heure</th>
</tr>
</thead>

<tbody id="tableEDT"></tbody>

</table>


<h2>Gestion des Notes</h2>

<input type="text" id="eleveNote" placeholder="Nom élève">
<input type="text" id="classeNote" placeholder="Classe">
<input type="text" id="matiereNote" placeholder="Matière">
<input type="number" id="note" placeholder="Note">

<button class="add" onclick="ajouterNote()">Ajouter Note</button>

<table>

<thead>
<tr>
<th>Élève</th>
<th>Classe</th>
<th>Matière</th>
<th>Note</th>
</tr>
</thead>

<tbody id="tableNotes"></tbody>

</table>


<h2>Organisation des Examens</h2>

<input type="text" id="typeExam" placeholder="Type d'examen">
<input type="text" id="classeExam" placeholder="Classe">
<input type="date" id="dateExam">

<button class="add" onclick="ajouterExam()">Ajouter Examen</button>

<table>

<thead>
<tr>
<th>Examen</th>
<th>Classe</th>
<th>Date</th>
</tr>
</thead>

<tbody id="tableExamens"></tbody>

</table>


<button class="print" onclick="genererPDF()">Générer Rapport PDF</button>

</div>

<script>

let edt=[]
let notes=[]
let examens=[]

function ajouterEDT(){

let cours={
classe:document.getElementById("classeEDT").value,
matiere:document.getElementById("matiereEDT").value,
prof:document.getElementById("profEDT").value,
jour:document.getElementById("jourEDT").value,
heure:document.getElementById("heureEDT").value
}

edt.push(cours)

afficherEDT()

}

function afficherEDT(){

let table=document.getElementById("tableEDT")
table.innerHTML=""

edt.forEach(c=>{

table.innerHTML+=`
<tr>
<td>${c.classe}</td>
<td>${c.matiere}</td>
<td>${c.prof}</td>
<td>${c.jour}</td>
<td>${c.heure}</td>
</tr>
`

})

}

function ajouterNote(){

let n={
eleve:document.getElementById("eleveNote").value,
classe:document.getElementById("classeNote").value,
matiere:document.getElementById("matiereNote").value,
note:document.getElementById("note").value
}

notes.push(n)

afficherNotes()

}

function afficherNotes(){

let table=document.getElementById("tableNotes")
table.innerHTML=""

notes.forEach(n=>{

table.innerHTML+=`
<tr>
<td>${n.eleve}</td>
<td>${n.classe}</td>
<td>${n.matiere}</td>
<td>${n.note}</td>
</tr>
`

})

}

function ajouterExam(){

let e={
type:document.getElementById("typeExam").value,
classe:document.getElementById("classeExam").value,
date:document.getElementById("dateExam").value
}

examens.push(e)

afficherExamens()

}

function afficherExamens(){

let table=document.getElementById("tableExamens")
table.innerHTML=""

examens.forEach(e=>{

table.innerHTML+=`
<tr>
<td>${e.type}</td>
<td>${e.classe}</td>
<td>${e.date}</td>
</tr>
`

})

}

function genererPDF(){

let censeur=prompt("Nom du censeur")
let date=new Date().toLocaleDateString()

let contenu=`
<h2 style="text-align:center">LYCÉE MODERNE DE TREICHVILLE</h2>
<h3 style="text-align:center">RAPPORT PÉDAGOGIQUE</h3>

<p><b>Censeur :</b> ${censeur}</p>
<p><b>Date :</b> ${date}</p>

<h3>Organisation des Examens</h3>

<table border="1" width="100%" cellspacing="0" cellpadding="6">

<tr>
<th>Type d'examen</th>
<th>Classe</th>
<th>Date</th>
</tr>
`

examens.forEach(e=>{

contenu+=`
<tr>
<td>${e.type}</td>
<td>${e.classe}</td>
<td>${e.date}</td>
</tr>
`

})

contenu+=`
</table>

<br><br>

<p style="text-align:right">
Signature du Censeur
<br><br><br>
${censeur}
</p>
`

let fenetre=window.open("")
fenetre.document.write(contenu)
fenetre.print()

}

</script>

</body>
</html>
