# DarkCipher

Codificador e decodificador de texto em Base64 no navegador.

Experimento de interface em HTML, CSS e JavaScript. Base64 representa dados em texto e pode ser revertido por qualquer pessoa. Evite usá-lo para proteger informações confidenciais. Sirva `index.html` localmente e compare o texto original com o texto obtido após codificar e decodificar.

A implementação atual usa `btoa` e `atob` diretamente. Use texto compatível com essas APIs, como texto ASCII, para o teste de ida e volta.
