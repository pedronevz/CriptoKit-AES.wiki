Essa é a **documentação oficial** do projeto de LP 2025.1, um utilitário de linha de comando para criptografia/descriptografia de arquivos construído em Rust.

O projeto demonstra a implementação do algoritmo AES-128 com práticas de segurança modernas, incluindo derivação de chave robusta, gerenciamento seguro de memória e autenticação de dados com HMAC.

***

## 1. Visão Geral e Funcionalidades
O objetivo principal deste projeto é fornecer uma ferramenta de linha de comando segura e eficiente para criptografar e descriptografar arquivos.

### Principais Funcionalidades:

* Criptografia AES-128: Utiliza o padrão AES (Advanced Encryption Standard) com chaves de 128 bits para garantir a confidencialidade dos dados.

* Derivação de Chave Segura (KDF): As chaves de criptografia não são armazenadas. Elas são derivadas de uma senha fornecida pelo usuário usando um algoritmo lento de hash (SHA-256 com várias iterações e salt), dificultando ataques de força bruta.

* Autenticação Encrypt-then-MAC: Cada arquivo criptografado inclui um Código de Autenticação de Mensagem (HMAC-SHA256). Isso garante que a senha usada para descriptografar está correta e que o arquivo não foi corrompido/alterado após a criptografia.

* Gerenciamento Seguro de Memória: Utiliza as melhores práticas de Rust e a crate zeroize para limpar senhas e chaves da memória RAM assim que não são mais necessárias, prevenindo vazamento de dados sensíveis.

## 2. Como Compilar e Usar
### Pré-requisitos
[Rust e Cargo](https://www.rust-lang.org/tools/install) instalados.

### Compilação e Execução
Na raiz, rode `cargo build --release`

O programa segue o padrão: **programa <operação> <arquivo_de_entrada> <arquivo_de_saida>**

#### Criptografia:
`cargo run -- -v e <arquivo_a_criptografar> <nome_do_arquivo_de_saida>`

#### Descriptografia:
`cargo run -- -v d <arquivo_criptografado> <nome_do_arquivo_restaurado>`

## 3. Arquitetura do Projeto
O código é organizado em módulos, cada um com uma responsabilidade clara:

* main.rs: Ponto de entrada da aplicação.
    * interpreta os argumentos da linha de comando
    * organiza o fluxo de chamadas para os outros módulos
    * gerencia o ciclo das chaves (derivação, separação e limpeza)

* auth.rs: Módulo de autenticação e derivação de chave
    * auth_menu(): Pede a senha ao usuário e executa a KDF (Key Derivation Function) para gerar uma chave mestra de 32 bytes de forma segura

* key_expansion.rs: Responsável pela expansão da chave AES
    * expand_key(): Recebe a chave de criptografia de 16 bytes e a expande para as 11 chaves de rodada (44 palavras) necessárias para o algoritmo AES
    * RoundKeys: Uma struct especial que usa ZeroizeOnDrop para garantir que as chaves de rodada sejam limpas da memória automaticamente quando não estiverem mais em uso

* aes128.rs: Módulo central de criptografia
    * encrypt(): Implementa a lógica Encrypt-then-MAC. Criptografa os dados e anexa um MAC para autenticação
    * decrypt(): Lógica de verificação. Primeiro, valida o MAC. Se a validação for bem-sucedida, prossegue com a descriptografia. Caso contrário, retorna um erro, prevenindo a geração de arquivos corrompidos

* funcoes.rs: Contém as funções primitivas e matemáticas do algoritmo AES
    * Implementa as quatro operações do AES: SubBytes, ShiftRows, MixColumns e AddRoundKey
    * Manuseia uma matriz de estado para evitar alocações de memória desnecessárias

## 4. Detalhes de Segurança e Gerenciamento de Memória

### Ciclo de Vida de uma Chave

* Uma chave mestra de 32 bytes é gerada em auth.rs a partir da senha do usuário

* Em main.rs, essa chave é dividida em:
    1. Chave de Criptografia (16 bytes): Usada para a expansão de chave do AES
    2. Chave de Autenticação (16 bytes): Usada para o HMAC

* A chave de criptografia é "emprestada" (usando uma referência &) para key_expansion.rs, em quee as chaves de rodada são geradas e armazenadas na struct RoundKeys

* Após a expansão, a chave mestra original e a chave de criptografia são explicitamente limpas da memória usando key.zeroize()

* Limpeza Automática (RAII): As round_keys (o dado mais sensível) e a mac_key são limpas automaticamente no final da execução da função main, quando saem de escopo. A struct RoundKeys garante isso através do ZeroizeOnDrop

### Ferramentas de Segurança do Rust Utilizadas
* Ownership e Borrowing: Para evitar cópias desnecessárias e garantir unicidade dos dados sensíveis

* RAII (Resource Acquisition Is Initialization): Garantir que a limpeza da memória seja automática e prevenir erros

* Crate zeroize: Limpeza de memória com zeros escritos na memória física