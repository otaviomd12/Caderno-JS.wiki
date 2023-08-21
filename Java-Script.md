## Tutorial Criando "Olá Mundo" JS

1. Cruie uma pasta nova no gerenciador de arquivos
1. Abra o VS Code e coloque sua pasta recem criada la
1. crie um novo arquivo dentro do VS com o nome "index.html"
1. digite htnl e escolha a opcao html 5
1. Aps isso cole o codigo do W3school:

 `<h2>Meu primeiro JavaScript Data e Hora!</h2>`

`<button type="button"`
`onclick="ola()">`
`Aperte meu botão.</button>`

`<p id="ola">...</p>`

1. depois crie uma nova pasta "script.js" e adicione o seguinte codigo:

`function ola(){
    document.getElementById('ola').innerHTML = "Ola Mundo";
}`

1. apos isso link o script.js ao index.html com o codigo:

`<script src="script.js"></script>`
