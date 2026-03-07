# AutoTrack API

AutoTrack é uma API RESTful desenvolvida em Spring Boot para o gerenciamento e rastreamento de veículos e seus registros de abastecimento. A aplicação permite aos usuários cadastrar veículos, adicionar históricos de combustível e gerar estatísticas automáticas de consumo e custos.

## 🚀 Funcionalidades

- **Gerenciamento de Veículos (CRUD)**: Cadastro, listagem, atualização e remoção de veículos (Marca, Modelo, Ano).
- **Registro de Abastecimento (CRUD)**: Controle de abastecimentos vinculados a veículos (Data, Odômetro, Litros, Preço/Litro).
- **Cálculo Automático de Consumo**: Quando um abastecimento é sinalizado como "tanque cheio", a API calcula o consumo em Km/L e o custo por Km rodado desde o último abastecimento cheio.
- **Estatísticas do Veículo**: Geração de um resumo de performance contendo:
  - Consumo médio geral
  - Custo médio por quilômetro
  - Distância total percorrida
  - Custo total com combustível

## 🛠️ Tecnologias Utilizadas

- **Java 21**
- **Spring Boot 3.x**
- **Spring Data JPA** (Hibernate)
- **Spring Boot Validation**
- **PostgreSQL** (Banco de dados principal)
- **Lombok** (Redução de boilerplate)
- **Maven** (Gerenciamento de dependências)

## ⚙️ Configuração e Execução

### Pré-requisitos
- JDK 21 instalado
- Maven instalado (ou você pode usar o `mvnw` incluído no projeto)
- PostgreSQL em execução

### Variáveis de Ambiente
A aplicação exige a configuração das seguintes variáveis de ambiente para conectar ao PostgreSQL:
- `SPRING_DATASOURCE_URL` (Ex: `jdbc:postgresql://localhost:5432/autotrack_db`)
- `SPRING_DATASOURCE_USERNAME` (Ex: `postgres`)
- `SPRING_DATASOURCE_PASSWORD` (Ex: `sua_senha`)

### Como rodar a aplicação

1. Clone o repositório:
   ```bash
   git clone <url-do-repositorio>
   cd autotrack_mvp

📌 Principais Endpoints
🚗 Veículos (/vehicles)
POST /vehicles - Cria um novo veículo.

GET /vehicles - Retorna todos os veículos cadastrados.

GET /vehicles/{id} - Retorna um veículo por ID.

GET /vehicles/{id}/details - Retorna os detalhes do veículo junto com seu histórico de abastecimento resumido.

GET /vehicles/{id}/stats - Retorna as estatísticas gerais de consumo e custos do veículo.

PUT /vehicles/{id} - Atualiza todos os dados de um veículo.

PATCH /vehicles/{id} - Atualiza dados parciais de um veículo.

DELETE /vehicles/{id} - Deleta um veículo.

⛽ Abastecimentos (/fuelrecords)
POST /fuelrecords - Registra um novo abastecimento (é necessário informar o vehicleId).

GET /fuelrecords - Lista todos os abastecimentos.

GET /fuelrecords/{id} - Retorna um abastecimento por ID.

PUT /fuelrecords/{id} - Atualiza todos os dados de um abastecimento.

PATCH /fuelrecords/{id} - Atualiza dados parciais de um abastecimento.

DELETE /fuelrecords/{id} - Deleta um registro de abastecimento.

📁 Estrutura do Projeto
O projeto segue a arquitetura padrão baseada em camadas (Layered Architecture):

controller/: Expõe os endpoints REST e lida com as requisições HTTP.

service/: Contém as regras de negócio e cálculos de performance.

repository/: Interfaces do Spring Data JPA para comunicação com o banco de dados.

model/: Entidades JPA mapeadas para as tabelas do banco de dados.

dto/: Objetos de Transferência de Dados (Data Transfer Objects) para formatar entradas e saídas.

util/: Classes utilitárias, como os Mappers (conversão entre Modelos e DTOs).

exception/: Tratamento global de exceções (ControllerAdvice) para padronizar respostas de erros.

📄 Licença
Este projeto é de uso livre e acadêmico/pessoal.
