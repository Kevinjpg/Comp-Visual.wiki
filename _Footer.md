# Computação Visual

## Grupo 

* Kevin Yao Ji, RA: 10364636 

script
// console.log("Hello")
var aluno = { //criou objeto aluno
    nome: "Kevin",
    ra: 10364636,
    email: "10364636@mackenzista.com.br"
}

var turma = [ //lista
    {
        nome: "Joao",
        ra: 132456,
        email: "email@mackenzista.con.br"
    },
    {
        nome: "Cleitu",
        ra:654321,
        email: "cleitu@mackenzista.com.br"
    }
]

console.log(aluno.nome,aluno.ra,aluno.email)
console.log(aluno.nome, turma)


window.onload = function(){
    var conteudoTAG = document.getElementById("conteudo")

    for(var i=0; i<turma.length; i++){
        conteudoTAG.innerHTML += `<article>
                                <h1>Nome: ${turma[i].nome}</h1>
                                <h2>RA: ${turma[i].ra}</h2>
                                <p>Email: ${turma[i].email}</p>
                            </article>`                      //cifrao e chaves só funciona nas crases ``
        conteudoTAG.style.backgroundColor = "#f0f0f0" //como alterar o style pelo js
        conteudoTAG.style.padding = "20px"             
    }
    

}
index
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aula 04 - JS</title>
    <link rel="stylesheet" type="text/css" href="style.css"/>
    <script src="script.js"></script>
</head>
<body>
    <!-- <button onclick="alert('oi')"></button> -->

    <div id="conteudo"></div>
</body>
</html>
