# Patas & Cia — Sistema de Gestão de Pet Shop

Aplicação desktop desenvolvida em **JavaFX** com persistência em **SQLite** via **JPA/Hibernate** para gerenciar tutores, pets, serviços e agendamentos de um pet shop.

---

## Descrição do problema
Pequenos e médios pet shops muitas vezes controlam o cadastro de clientes, fichas de animais, tabela de serviços e agenda de atendimentos de forma manual (papel ou planilhas soltas). Isso gera conflitos de horários, dificuldade para localizar o histórico do pet, erros no cálculo de múltiplos serviços e risco de perda de dados.

## Objetivo da aplicação
Centralizar a operação do pet shop em uma aplicação desktop organizada, intuitiva e confiável, permitindo:
- Manter cadastros estruturados de **Tutores**, **Pets** e **Serviços**;
- Realizar **Agendamentos** vinculando tutor, pet e múltiplos serviços em uma única transação;
- Acompanhar indicadores operacionais e o status dos atendimentos em tempo real.

---

## Integrantes
- **[Michel Felipe Keller]**

---

## Principais funcionalidades
- **Dashboard Operacional**:
  - Cards com indicadores em tempo real (total de tutores, pets cadastrados, agendamentos ativos e faturamento concluído);
  - Gráfico de pizza (`PieChart`) com distribuição de agendamentos por status;
  - Tabela com os atendimentos recentes e próximos.
- **CRUD Completo de Tutores**:
  - Cadastro, consulta, edição e exclusão de tutores;
  - Pesquisa em tempo real por nome, CPF ou telefone;
  - Validação de CPF único e bloqueio de exclusão caso existam pets vinculados.
- **CRUD Completo de Pets**:
  - Cadastro, consulta, edição e exclusão de pets vinculados a um tutor;
  - Registro de espécie, raça, idade, peso e observações;
  - Filtro em tempo real por pet, espécie, raça ou nome do tutor.
- **CRUD Completo de Serviços**:
  - Cadastro de nome, descrição, preço, duração estimada (em minutos) e status (ativo/inativo);
  - Filtro por nome e opção para exibir apenas serviços disponíveis.
- **Fluxo Principal — Agendamento de Atendimentos**:
  - Seleção encadeada: ao escolher o **Tutor**, o sistema carrega automaticamente apenas os **Pets** daquele tutor;
  - Adição de múltiplos serviços com quantidade (`Spinner` + `ListView`);
  - Cálculo dinâmico do **valor total** e da **duração estimada** por meio de bindings e listeners;
  - Persistência de `Agendamento` e seus `ItemAgendamento` na mesma transação com rollback automático em caso de falha;
  - Controle do ciclo de vida do atendimento (`AGENDADO` → `EM_ANDAMENTO` → `CONCLUIDO` ou `CANCELADO`) e filtros por busca e status.

---

## Tecnologias utilizadas
- **Java 17**
- **JavaFX 21** (FXML, Scene Builder, CSS, `ObservableList`, Bindings, Listeners e `PieChart`)
- **JPA / Hibernate ORM 6.5**
- **SQLite** (`sqlite-jdbc`)
- **Maven**
- **Git e GitHub**

---

## Estrutura geral do projeto

```text
patas-e-cia-petshop/
├── pom.xml
├── .gitignore
├── README.md
├── docs/
│   ├── diagrama-classes.png
│   └── imagens/
│       ├── dashboard.png
│       ├── agendamentos.png
│       ├── tutores.png
│       ├── pets.png
│       └── servicos.png
└── src/
    └── main/
        ├── java/
        │   └── com/petshop/
        │       ├── App.java
        │       ├── model/          # Entidades JPA e Enums (Tutor, Pet, Servico, Agendamento, ItemAgendamento)
        │       ├── persistencia/   # Gerenciamento do EntityManagerFactory (JpaUtil)
        │       ├── repository/     # Acesso a dados, JPQL e controle transacional com rollback
        │       ├── service/        # Regras de negócio, validações e BusinessException
        │       ├── util/           # AlertUtil e DataSeed (carga inicial)
        │       └── controller/     # Controladores FXML, filtros com Streams e bindings
        └── resources/
            ├── META-INF/
            │   └── persistence.xml
            └── com/petshop/view/
                ├── main.fxml
                ├── dashboard.fxml
                ├── agendamentos.fxml
                ├── tutores.fxml
                ├── pets.fxml
                ├── servicos.fxml
                └── styles.css
