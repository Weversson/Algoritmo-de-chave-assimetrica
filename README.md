# Implementação de Criptografia Simétrica e Assimétrica em Python

Este projeto consiste em um conjunto de scripts em Python que implementam primitivas criptográficas modernas utilizando a biblioteca `cryptography`. O objetivo é demonstrar a aplicação prática e as diferenças arquiteturais entre algoritmos de chave simétrica (AES) e de chave assimétrica (RSA), operando diretamente na manipulação de arquivos e strings em nível de bytes.

## Arquitetura e Detalhes de Implementação

O projeto é dividido em dois módulos independentes que abordam problemas criptográficos distintos.

### Criptografia Simétrica (Módulo AES)



O módulo simétrico foi projetado para a cifragem de arquivos arbitrários, independentemente do seu tamanho. A implementação utiliza o Advanced Encryption Standard (AES) com chaves de 256 bits (32 bytes).

* **Modo de Operação (CBC):** Utilizamos o modo Cipher Block Chaining (CBC). Neste modo, cada bloco de texto plano é submetido a uma operação XOR com o bloco de texto cifrado anterior antes de ser processado pelo algoritmo AES. Isso garante que blocos de dados idênticos no arquivo original não resultem em blocos cifrados idênticos, mitigando análises de padrões.
* **Vetor de Inicialização (IV):** Para o primeiro bloco no modo CBC, geramos um IV de 16 bytes de forma criptograficamente segura via `os.urandom`. O IV não é secreto e é anexado em texto claro no início do arquivo final (`.enc`). Durante a decifragem, os primeiros 16 bytes são lidos para inicializar o decifrador.
* **Preenchimento (Padding PKCS7):** Como o AES opera em blocos de tamanho fixo (128 bits ou 16 bytes), arquivos que não são múltiplos exatos desse tamanho precisam de preenchimento. A implementação utiliza o padrão PKCS7, que adiciona bytes ao final do arquivo, onde o valor de cada byte adicionado corresponde ao número de bytes adicionados.

### Criptografia Assimétrica (Módulo RSA)

O módulo assimétrico foca na troca segura de informações curtas e na infraestrutura de chaves públicas, gerando pares de chaves matematicamente vinculadas.

* **Geração de Chaves:** O algoritmo gera chaves RSA com um módulo de 2048 bits e um expoente público padrão de 65537. As chaves são serializadas e exportadas no formato PEM (Privacy-Enhanced Mail), separando a infraestrutura em `chave_privada.pem` e `chave_publica.pem`.
* **Esquema de Preenchimento (OAEP):** O RSA puro (Textbook RSA) é determinístico e vulnerável a diversos ataques. Para garantir a segurança semântica, o script utiliza o esquema de preenchimento OAEP (Optimal Asymmetric Encryption Padding).
* **Função de Hash (SHA-256):** Dentro do OAEP, utilizamos o SHA-256 tanto como algoritmo de hash principal quanto na Função de Geração de Máscara (MGF1). Isso adiciona aleatoriedade ao texto plano antes da operação de exponenciação modular, garantindo que a mesma mensagem cifrada múltiplas vezes resulte em textos cifrados completamente diferentes.
* **Limitação Estrutural:** A implementação respeita os limites físicos do RSA. Uma chave de 2048 bits com padding OAEP e hash SHA-256 só pode cifrar, no máximo, 190 bytes de dados por vez. Este módulo destina-se a cifrar senhas, hashes ou chaves simétricas, não arquivos completos.

## Requisitos de Ambiente

A execução requer Python 3 e a instalação da biblioteca de primitivas criptográficas. A biblioteca padrão `os` é utilizada para interações com o sistema de arquivos e geração de entropia.

Comando de instalação da dependência:
pip install cryptography

## Fluxo de Operação

Para utilizar o módulo AES:
1.  Inicie o script e selecione a opção de cifragem.
2.  Forneça o caminho absoluto ou relativo do arquivo alvo. O sistema gerará uma chave de 256 bits, processará o arquivo em memória aplicando o padding PKCS7, e gravará a saída com a extensão `.enc`.
3.  A chave hexadecimal gerada no terminal deve ser armazenada externamente. A perda desta chave resulta em perda criptográfica permanente dos dados.
4.  Para decifrar, forneça a chave hexadecimal e o caminho do arquivo `.enc`. O sistema removerá o IV, processará os blocos e removerá o padding antes de gravar o arquivo restaurado.

Para utilizar o módulo RSA:
1.  Inicie o script e execute a rotina de geração de chaves. Os arquivos `.pem` serão gravados no diretório de trabalho atual.
2.  A opção de cifragem requer a presença de `chave_publica.pem` e aceita strings curtas de texto. A saída será a representação hexadecimal dos bytes cifrados.
3.  A opção de decifragem requer a presença de `chave_privada.pem` e processará a variável mantida na memória do menu iterativo para restaurar a string original.

## Considerações de Segurança

O armazenamento da chave privada gerada pelo módulo RSA está configurado sem criptografia em repouso (`NoEncryption()`) para fins de demonstração acadêmica e facilidade de teste. Em ambientes de produção, a serialização da chave privada deve ser protegida por uma passphrase utilizando algoritmos de derivação de chave (como PBKDF2 ou Scrypt).
