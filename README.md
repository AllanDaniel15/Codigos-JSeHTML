# Codigos-JSeHTML

# Exercicio 1

<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Contador de Cliques</title>
</head>
<body>

<h2>Total de cliques: <span id="contador">0</span></h2>

<button id="botao">Gostei 👍</button>

<script src="script.js"></script>
</body>
</html>

let cliques = 0;

const botao = document.getElementById("botao");
const contador = document.getElementById("contador");

botao.addEventListener("click", function () {
    cliques++;
    contador.textContent = cliques;
});

# Exercicio 2


<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Porteiro Digital</title>
</head>
<body>

<input type="number" id="idade" placeholder="Digite sua idade">
<button onclick="verificar()">Verificar</button>

<p id="resultado"></p>

<script src="script.js"></script>
</body>
</html>


function verificar() {

    let idade = document.getElementById("idade").value;
    let resultado = document.getElementById("resultado");

    if (idade >= 18) {
        resultado.textContent = "Entrada permitida";
        resultado.style.color = "green";
    } else {
        resultado.textContent = "Entrada proibida";
        resultado.style.color = "red";
    }
}

# Exercicio 3

<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Calculadora</title>
</head>
<body>

<input type="number" id="num1" placeholder="Número 1">
<input type="number" id="num2" placeholder="Número 2">

<select id="operacao">
<option value="+">+</option>
<option value="-">-</option>
<option value="*">*</option>
<option value="/">/</option>
</select>

<button onclick="calcular()">Calcular</button>

<p id="resultado"></p>

<script src="script.js"></script>
</body>
</html>

function calcular(){

    let n1 = Number(document.getElementById("num1").value);
    let n2 = Number(document.getElementById("num2").value);
    let operacao = document.getElementById("operacao").value;
    let resultado;

    if(operacao === "+"){
        resultado = n1 + n2;
    }else if(operacao === "-"){
        resultado = n1 - n2;
    }else if(operacao === "*"){
        resultado = n1 * n2;
    }else{
        resultado = n1 / n2;
    }

    document.getElementById("resultado").textContent = "Resultado: " + resultado;
}

# Exercicio 4 

<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Média do Aluno</title>
</head>
<body>

<input type="number" id="nota1" placeholder="Nota 1">
<input type="number" id="nota2" placeholder="Nota 2">

<button onclick="calcularMedia()">Calcular Média</button>

<p id="situacao"></p>

<script src="script.js"></script>
</body>
</html>

function calcularMedia(){

    let n1 = Number(document.getElementById("nota1").value);
    let n2 = Number(document.getElementById("nota2").value);
    let media = (n1 + n2) / 2;

    let situacao = document.getElementById("situacao");

    if(media >= 7){
        situacao.textContent = "Aprovado";
        situacao.style.color = "green";
    }else if(media >= 5){
        situacao.textContent = "Recuperação";
        situacao.style.color = "orange";
    }else{
        situacao.textContent = "Reprovado";
        situacao.style.color = "red";
    }
}

# Exercicio 5

<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Tabuada</title>
</head>
<body>

<input type="number" id="numero" placeholder="Digite um número">

<button onclick="gerarTabuada()">Gerar Tabuada</button>

<ul id="tabuada"></ul>

<script src="script.js"></script>
</body>
</html>

function gerarTabuada(){

    let numero = Number(document.getElementById("numero").value);
    let lista = document.getElementById("tabuada");

    lista.innerHTML = "";

    for(let i = 1; i <= 10; i++){
        let item = document.createElement("li");
        item.textContent = numero + " x " + i + " = " + (numero * i);
        lista.appendChild(item);
    }
}

# Exercicio 6

<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Missões do Jogo</title>
</head>
<body>

<input type="text" id="missao" placeholder="Digite a missão">
<button onclick="adicionarMissao()">Adicionar</button>

<ul id="lista"></ul>

<script src="script.js"></script>
</body>
</html>

function adicionarMissao(){

    let campo = document.getElementById("missao");
    let lista = document.getElementById("lista");

    let texto = campo.value;

    if(texto === "") return;

    let item = document.createElement("li");
    item.textContent = texto;

    item.addEventListener("click", function(){
        item.style.textDecoration = "line-through";
        item.style.color = "gray";
    });

    lista.appendChild(item);

    campo.value = "";
}

# Exercicio 7

<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Cadastro</title>
</head>
<body>

<form id="formulario">

<label>Nome</label><br>
<input type="text" id="nome">
<p id="erroNome"></p>

<label>Email</label><br>
<input type="text" id="email">
<p id="erroEmail"></p>

<button type="submit">Cadastrar</button>

</form>

<script src="script.js"></script>
</body>
</html>

document.getElementById("formulario").addEventListener("submit", function(event){

    event.preventDefault();

    let nome = document.getElementById("nome").value;
    let email = document.getElementById("email").value;

    let erroNome = document.getElementById("erroNome");
    let erroEmail = document.getElementById("erroEmail");

    erroNome.textContent = "";
    erroEmail.textContent = "";

    if(nome === ""){
        erroNome.textContent = "Nome obrigatório";
        erroNome.style.color = "red";
    }

    if(!email.includes("@")){
        erroEmail.textContent = "Email inválido";
        erroEmail.style.color = "red";
    }

});

# Exercicio 8

<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Jogo de Adivinhação</title>
</head>
<body>

<input type="number" id="palpite" placeholder="Número de 1 a 20">

<button onclick="tentar()">Tentar</button>

<p id="mensagem"></p>
<p id="tentativas"></p>

<script src="script.js"></script>
</body>
</html>

let numeroSecreto = Math.floor(Math.random() * 20) + 1;
let tentativas = 0;

function tentar(){

    let palpite = Number(document.getElementById("palpite").value);
    let mensagem = document.getElementById("mensagem");

    tentativas++;

    if(palpite > numeroSecreto){
        mensagem.textContent = "Muito alto";
    }
    else if(palpite < numeroSecreto){
        mensagem.textContent = "Muito baixo";
    }
    else{
        mensagem.textContent = "Acertou!";
    }

    document.getElementById("tentativas").textContent = 
    "Tentativas: " + tentativas;
}

# Exercicio 9

<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Votação</title>
</head>
<body>

<button onclick="votar('Ana')">Ana</button>
<button onclick="votar('Carlos')">Carlos</button>
<button onclick="votar('Maria')">Maria</button>

<p>Ana: <span id="v1">0</span></p>
<p>Carlos: <span id="v2">0</span></p>
<p>Maria: <span id="v3">0</span></p>

<button onclick="resultado()">Ver resultado</button>

<p id="ganhador"></p>

<script src="script.js"></script>
</body>
</html>

let votosAna = 0;
let votosCarlos = 0;
let votosMaria = 0;

function votar(candidato){

    if(candidato === "Ana"){
        votosAna++;
        document.getElementById("v1").textContent = votosAna;
    }
    else if(candidato === "Carlos"){
        votosCarlos++;
        document.getElementById("v2").textContent = votosCarlos;
    }
    else{
        votosMaria++;
        document.getElementById("v3").textContent = votosMaria;
    }

}

function resultado(){

    let vencedor = "";

    if(votosAna > votosCarlos && votosAna > votosMaria){
        vencedor = "Ana está ganhando";
    }
    else if(votosCarlos > votosAna && votosCarlos > votosMaria){
        vencedor = "Carlos está ganhando";
    }
    else{
        vencedor = "Maria está ganhando";
    }

    document.getElementById("ganhador").textContent = vencedor;
}
# Exercicio 10 

<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Cadastro Completo</title>
</head>
<body>

<form id="cadastro">

<input type="text" id="nome" placeholder="Nome">
<p id="erroNome"></p>

<input type="text" id="email" placeholder="Email">
<p id="erroEmail"></p>

<input type="number" id="idade" placeholder="Idade">
<p id="erroIdade"></p>

<input type="password" id="senha" placeholder="Senha">
<p id="erroSenha"></p>

<input type="password" id="confirmar" placeholder="Confirmar senha">
<p id="erroConfirmar"></p>

<button type="submit">Cadastrar</button>

</form>

<p id="sucesso"></p>

<script src="script.js"></script>
</body>
</html>

document.getElementById("cadastro").addEventListener("submit", function(event){

event.preventDefault();

let nome = document.getElementById("nome").value;
let email = document.getElementById("email").value;
let idade = document.getElementById("idade").value;
let senha = document.getElementById("senha").value;
let confirmar = document.getElementById("confirmar").value;

let valido = true;

function erro(id, mensagem){
    let campo = document.getElementById(id);
    campo.textContent = mensagem;
    campo.style.color = "red";
}

erro("erroNome","");
erro("erroEmail","");
erro("erroIdade","");
erro("erroSenha","");
erro("erroConfirmar","");

if(nome === ""){
    erro("erroNome","Nome obrigatório");
    valido = false;
}

if(!email.includes("@")){
    erro("erroEmail","Email inválido");
    valido = false;
}

if(idade < 18){
    erro("erroIdade","Precisa ser maior de 18");
    valido = false;
}

if(senha.length < 8){
    erro("erroSenha","Senha precisa de 8 caracteres");
    valido = false;
}

if(senha !== confirmar){
    erro("erroConfirmar","Senhas diferentes");
    valido = false;
}

if(valido){

document.getElementById("sucesso").textContent = 
"Cadastro realizado com sucesso!";

document.getElementById("cadastro").reset();

}

});
