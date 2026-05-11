const formulario = document.getElementById("formulario");

formulario.addEventListener("submit", function(event){

  event.preventDefault();

  const nome = document.getElementById("nome").value;
  const email = document.getElementById("email").value;
  const mensagem = document.getElementById("mensagem").value;

  const resultado = document.getElementById("resultado");

  // VALIDAÇÃO

  if(nome === "" || email === "" || mensagem === ""){

    resultado.innerHTML = "Preencha todos os campos!";
    resultado.style.color = "red";

    return;
  }

  if(!email.includes("@")){

    resultado.innerHTML = "Digite um email válido!";
    resultado.style.color = "orange";

    return;
  }

  resultado.innerHTML = "Mensagem enviada com sucesso!";
  resultado.style.color = "#00ff88";

  formulario.reset();

});