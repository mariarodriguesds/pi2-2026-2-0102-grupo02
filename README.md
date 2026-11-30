# Sistema de Atendimentos de Pronto-Socorro

Sistema web para gerenciamento do atendimento em um pronto-socorro, permitindo o cadastro de pacientes, abertura e acompanhamento de atendimentos, realização da triagem, classificação de prioridade pelo Protocolo de Manchester e registro do atendimento médico.

## Integrantes

- Maria Fernanda Marques Rodrigues
- Ricardo Verissimo Borges
- Samantha Dell Vecchio Esteves
- Theo Monteiro Olino Noia Agunso

## Passo a passo de como subir o sistema em uma máquina limpa.

### 1. Tecnologias utilizadas

- **Front-end:** HTML, CSS e JavaScript.
- **Back-end:** Node.js.
- **Banco de dados:** MySQL.



### 2. Como obter o projeto

#### Opção 1 — Download pelo GitHub

Acesse o repositório do projeto no GitHub.

Clique em Code → Download ZIP.

Extraia o arquivo ZIP baixado.

Abra a pasta extraída e localize a pasta sistema-pronto-socorro.

#### Opção 2 — Clonar o repositório

Caso tenha o Git instalado, abra o terminal no local em que deseja salvar o projeto e execute:

```text
git clone https://github.com/mariarodriguesds/pi2-2026-2-0102-grupo02.git
cd pi2-2026-2-0102-grupo02
```

Após obter os arquivos, siga as etapas abaixo. Os comandos partem da pasta raiz do repositório.

### 3. Pré-requisitos

Antes de executar o sistema, é necessário ter:

- Node.js 18 ou mais novo (o npm vem junto).
- MySQL 8.0.16 ou mais novo, ou MariaDB 10.2.1 ou mais novo, instalado e em execução, diretamente ou por meio de uma ferramenta como o XAMPP. Versões mais antigas não aceitam o `CHECK` das cinco cores da triagem.
- Opcional: uma ferramenta para administrar o banco de dados, como o MySQL Workbench ou o phpMyAdmin.
- Opcional: Git, para clonar o repositório.

### 4. Configuração do banco de dados

- Inicie o serviço do MySQL.
- Pelo terminal, na pasta raiz do repositório, execute o comando abaixo e digite a senha do seu usuário do MySQL:

```text
mysql -u root -p < sistema-pronto-socorro/create.sql
```

- Ou, pelo MySQL Workbench ou phpMyAdmin, abra e execute o arquivo `sistema-pronto-socorro/create.sql`.
- O script cria o banco `pronto_socorro`, as quatro tabelas e os dados fictícios de exemplo. Ele pode ser executado mais de uma vez sem erro e sem duplicar os dados.

### 5. Configuração e execução

#### 5.1. Teste de conexão com o banco de dados

Essa etapa permite verificar se a conexão com o MySQL está funcionando.

Abra o terminal na pasta sistema-pronto-socorro/teste-conexao.

Instale as dependências:

```text
npm install
```

Crie o arquivo ```config.js``` a partir do arquivo ```config.example.js```.

Abra o arquivo config.js e preencha as informações de conexão com o MySQL, conforme a configuração do seu ambiente.

Inicie o servidor:

```text
node servidor.js
```

Com o servidor em execução, acesse no navegador:

```text
http://localhost:3000/api/teste
```

Se necessário, consulte a mensagem retornada para verificar se a conexão foi estabelecida.

#### 5.2. Instalação das dependências do sistema

Abra outro terminal na pasta sistema-pronto-socorro/pronto-socorro.

Instale as dependências:

```text
npm install
```

#### 5.3. Configuração do sistema principal

Na pasta sistema-pronto-socorro/pronto-socorro, crie o arquivo ```config.js``` a partir do ```config.example.js```:

```text
cp javascript/config.example.js javascript/config.js
```

No Windows (Prompt de Comando), use:

```text
copy javascript\config.example.js javascript\config.js
```

Abra o arquivo ```javascript/config.js``` e troque `SUA_SENHA_AQUI` pela senha do seu MySQL. Se o seu usuário não for `root`, troque também o `user`. O banco já se chama `pronto_socorro` e a porta do sistema é 3000.

Importante: os arquivos config.js devem conter as configurações locais de cada ambiente. Não compartilhe nem envie esses arquivos ao GitHub quando contiverem senhas ou outras informações privadas.

#### 5.4. Execução do sistema principal

Certifique-se de que o servidor de teste, caso esteja em execução, foi encerrado com Ctrl + C.

Abra o terminal na pasta sistema-pronto-socorro/pronto-socorro.

Execute:

```text
node javascript/servidor.js
```

Abra o navegador e acesse:

```text
http://localhost:3000
```

#### 5.5. Dados de teste

O sistema não tem login nesta versão: qualquer pessoa acessa as telas de Recepção, Triagem e Médico pela página inicial. O `create.sql` já carrega dados fictícios para testar:

- Pacientes com CPF `00000000001`, `00000000002` e `00000000003`.
- Atendimentos `AT0001` e `AT0002` aguardando médico (classificação amarela), `AT0003` aguardando triagem e `AT0004` já confirmado, com uma medicação.


### 6. Estrutura do projeto

```text
README.md
docs/
├── escopo.pdf
├── modelos-banco.md
├── modelo-logico-triagem.md
└── estados-atendimento.md
sistema-pronto-socorro/
├── create.sql
├── pronto-socorro/
│   ├── index.html
│   ├── recepcao.html
│   ├── cadastro-paciente.html
│   ├── editar-paciente.html
│   ├── paciente-nao-encontrado.html
│   ├── consulta-atendimento.html
│   ├── alterar-atendimento.html
│   ├── triagem.html
│   ├── triar-paciente.html
│   ├── reclassificar.html
│   ├── medico.html
│   ├── atendimento-medico.html
│   ├── css/
│   │   ├── geral.css
│   │   ├── inicio.css
│   │   ├── recepcao.css
│   │   ├── triagem.css
│   │   └── medico.css
│   ├── javascript/
│   │   ├── servidor.js
│   │   ├── script.js
│   │   ├── config.example.js
│   │   └── config.js (local, não versionado)
│   ├── package.json
│   ├── package-lock.json
│   └── .gitignore
└── teste-conexao/
    ├── servidor.js
    ├── config.example.js
    ├── config.js (local, não versionado)
    ├── package.json
    ├── package-lock.json
    └── .gitignore
```



### 7. Observações

- O serviço do MySQL deve estar em execução para que o sistema possa acessar o banco de dados.
- As credenciais informadas nos arquivos ```config.js``` devem corresponder às configurações do ambiente utilizado.
- O arquivo ```config.js``` deve permanecer fora do versionamento para proteger as credenciais.
- Os dois servidores utilizam a porta 3000. Por isso, não devem ser executados simultaneamente na mesma porta.
- O arquivo ```config.example.js``` deve permanecer no repositório para orientar a configuração em outros computadores.


## Como usar

- **Recepção:** busque o paciente pelo CPF. Se ele não existir, cadastre; se existir, edite os dados ou abra o atendimento. O número do atendimento (AT0001, AT0002...) aparece na tela e o atendimento vai para a fila de triagem.
- **Consulta de atendimento (recepção):** busque pelo número do atendimento ou pelo CPF. Por ela a recepção cancela o atendimento informando o motivo ou altera o paciente e a data e hora de chegada.
- **Triagem (enfermagem):** clique em Triar, registre os sinais vitais, as queixas e a cor do Protocolo de Manchester. O atendimento vai para Aguardando médico, onde a cor ainda pode ser reclassificada enquanto o médico não abriu o atendimento.
- **Médico:** o painel mostra os atendimentos pela cor e, na mesma cor, por quem foi triado primeiro. Em Acessar, o médico vê os dados do paciente e da triagem, registra medicações e orientações e confirma o atendimento com a alta.
- **Teste rápido da prioridade:** em uma base nova, registre a triagem de `AT0003` como vermelho e confira no painel do médico que ele aparece antes de `AT0001` e `AT0002`, que são amarelos.

## Documentação

- [Modelos conceitual, lógico e físico do banco](docs/modelos-banco.md)
- [Modelo lógico da triagem](docs/modelo-logico-triagem.md)
- [Estados do atendimento](docs/estados-atendimento.md)
