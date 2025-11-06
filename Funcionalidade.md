#  Como Funciona

O programa lê todos os arquivos .txt do diretório docs/.

Para cada arquivo:

Extrai palavras e as normaliza (remove caracteres especiais e converte para minúsculas).

Armazena as palavras como palavras-chave no nó da árvore.

Cada documento é inserido em uma Árvore Binária de Busca (BST) usando o nome do arquivo como chave.

O usuário pode buscar por uma palavra-chave (ex: “programacao”), e o sistema retorna todos os documentos que a contêm.