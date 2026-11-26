# Mandaladaka

Sistema web de gerenciamento de restaurantes, desenvolvido como projeto acadêmico da disciplina de Engenharia de Software da Universidade Federal do Rio Grande do Norte (UFRN).

O projeto tem como objetivo auxiliar na organização de mesas, pedidos, comandas e cardápios, centralizando as operações de atendimento e cozinha em uma única aplicação.

**Next.js · React · TypeScript · Python · Flask · MySQL**

## Funcionalidades

- Autenticação de usuários.
- Gerenciamento de mesas e ocupação.
- Visualização do cardápio por categorias.
- Criação e gerenciamento de pedidos.
- Acompanhamento do status de preparo.
- Visualização de comandas.
- Gerenciamento de produtos e usuários.
- Interface de pagamento.

## Telas da aplicação

| Login | Lista de mesas | Cardápio |
| :---: | :---: | :---: |
| ![Login](docs/screenshots/tela-login.png) | ![Mesas](docs/screenshots/tela-mesas.png) | ![Cardápio](docs/screenshots/tela-menu.png) |

| Pedidos pendentes | Comandas | Pagamentos |
| :---: | :---: | :---: |
| ![Pedidos](docs/screenshots/tela-pedidos.png) | ![Comandas](docs/screenshots/tela-comandas.png) | ![Pagamentos](docs/screenshots/tela-pagamento.png) |

## Tecnologias utilizadas

| Camada | Tecnologias |
|---|---|
| Frontend | Next.js, React, TypeScript, CSS Modules |
| Backend | Python, Flask |
| Banco de dados | MySQL |
| Comunicação | API REST |
| Autenticação | JWT |
| Testes | Pytest |
| Automação | Makefile |
| Modelagem | UML |

## Arquitetura

A aplicação é dividida em frontend e backend, que se comunicam por meio de uma API REST.

### Backend

O backend utiliza a **Arquitetura Hexagonal (Portas e Adaptadores)**, com o objetivo de separar as regras de negócio das dependências de infraestrutura.

- **Domínio:** entidades, modelos e regras de negócio.
- **Casos de uso:** operações e comportamentos da aplicação.
- **Portas:** contratos que definem as interfaces utilizadas pelo domínio.
- **Adaptadores:** implementações responsáveis pela comunicação HTTP e persistência de dados.
- **Injeção de dependências:** integração entre casos de uso e implementações concretas.

Documentação complementar:

- [Arquitetura do backend](backend/README.md)
- [Documentação da API REST](backend/API_DOC.md)

### Frontend

O frontend foi desenvolvido utilizando Next.js com App Router, React e TypeScript.

A organização da interface utiliza roteamento baseado em arquivos, componentes reutilizáveis, layouts compartilhados e estilização com CSS Modules.

- [Documentação do frontend](frontend/frontend.md)

## Modelagem e documentação

Durante o desenvolvimento, foram aplicados conceitos de engenharia de software, incluindo levantamento de requisitos, histórias de usuário, modelagem UML, princípios de projeto e testes automatizados.

### Diagramas e requisitos

- [Documentação dos diagramas UML](Diagramas.md)
- [Diagrama de classes do domínio](Diagrams/core_domain.png)
- [Código do diagrama de classes](Diagrams/DIAGRAMA_CORE_DOMAIN.md)
- [Backlog e histórias de usuário](backlog_user_stories.md)

### Relatórios técnicos

- [Relatório de princípios de projeto](RELATORIO_DE_PRINCIPIOS_DE_PROJETO.md)
- [Relatório de testes unitários](RELATORIO_TESTES_UNITARIOS.md)

## Testes automatizados

Os testes unitários foram desenvolvidos com Pytest, com foco inicial na entidade `Order` e em suas regras de negócio:

- Transições de status.
- Adição e remoção de itens.
- Cálculo do valor total.
- Validação de operações inválidas.
- Tratamento de exceções.

Conforme registrado no relatório de testes do projeto:

| Métrica | Resultado |
|---|---:|
| Testes aprovados | 17 |
| Cobertura da entidade Order | 100% |
| Cobertura geral | 12% |

## Estrutura do projeto

```text
Mandaladaka/
├── backend/
├── frontend/
├── database/
├── docs/
│   └── screenshots/
├── Diagrams/
├── Makefile
├── config.mk.example
├── Diagramas.md
├── backlog_user_stories.md
├── RELATORIO_DE_PRINCIPIOS_DE_PROJETO.md
├── RELATORIO_TESTES_UNITARIOS.md
├── LICENSE
└── README.md
```

## Como executar

### Pré-requisitos

- Python
- Node.js e npm
- MySQL
- GNU Make
- Git

### 1. Clonar o repositório

```bash
git clone https://github.com/Sgnsilv/Mandaladaka.git
cd Mandaladaka
```

### 2. Configurar o ambiente

```bash
cp config.mk.example config.mk
```

Edite o arquivo `config.mk` com as configurações locais do ambiente e do banco de dados.

### 3. Instalar as dependências

```bash
make install-all
```

### 4. Inicializar o banco de dados

Na primeira execução, crie e popule as tabelas:

```bash
make init-db
```

### 5. Iniciar a aplicação

Em um terminal, execute o backend:

```bash
make run-back
```

Em outro terminal, execute o frontend:

```bash
make run-front
```

## Contexto acadêmico

O Mandaladaka foi desenvolvido com finalidade educacional, buscando aplicar na prática os conceitos estudados na disciplina de Engenharia de Software.

O projeto contempla diferentes etapas do desenvolvimento de software, desde a definição de requisitos e modelagem do domínio até a implementação, integração, documentação e testes.

## Equipe

- Gabriel Sebastião do Nascimento Neto
- Sara Gabrielly do Nascimento Silva
- Icaro Bruno Silbe Cortês

[Repositório original do projeto](https://github.com/gabriel26077/Mandaladaka)

## Licença

Este projeto está licenciado sob a [Licença MIT](LICENSE).
