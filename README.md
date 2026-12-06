# Conecta Inclusão

**Plataforma web para promover inclusão social, acessibilidade e oportunidades para pessoas com deficiência (PcD).**

O Conecta Inclusão é um projeto Full Stack desenvolvido com o propósito de aproximar pessoas com deficiência de oportunidades de emprego, recursos de saúde e bem-estar e comunidades de apoio.

A proposta é contribuir para uma sociedade mais inclusiva, conectando pessoas, oportunidades e informações por meio da tecnologia.

## Objetivos do projeto

O projeto está alinhado aos Objetivos de Desenvolvimento Sustentável (ODS) da Organização das Nações Unidas:

- **ODS 3 — Saúde e Bem-estar:** facilitar o acesso a informações e recursos relacionados à saúde e ao bem-estar.
- **ODS 8 — Trabalho Decente e Crescimento Econômico:** incentivar a inclusão profissional e o acesso a oportunidades de trabalho.
- **ODS 16 — Paz, Justiça e Instituições Eficazes:** contribuir para uma sociedade mais inclusiva e com igualdade de oportunidades.

## Tecnologias utilizadas

O projeto possui uma arquitetura dividida em backend e frontend.

### Backend

- Java 17
- Spring Boot 3
- Spring MVC
- Spring Data JPA
- Spring Security
- Spring Validation
- PostgreSQL
- Maven

### Frontend

- React 19
- Vite
- JavaScript
- Axios
- React Router DOM
- Tailwind CSS

### Ferramentas

- Docker
- Postman
- Git e GitHub

## Arquitetura do projeto

A aplicação utiliza uma estrutura separada entre backend e frontend, permitindo a comunicação entre as camadas por meio de serviços e requisições HTTP.

```text
conecta-inclusao-projeto-social/
│
├── backend/
│   ├── src/
│   └── pom.xml
│
├── conectainclusao-frontend/
│   ├── src/
│   └── package.json
│
└── README.md
```

## Pré-requisitos

Para executar o projeto localmente, é necessário ter instalado:

- Java JDK 17
- Maven
- Node.js 18 ou superior
- npm
- Docker Desktop

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/fisiofaz/conecta-inclusao-projeto-social.git

cd conecta-inclusao-projeto-social
```

### 2. Configurar o banco de dados

Com o Docker em execução, crie um container PostgreSQL:

```bash
docker run --name conecta-inclusao-db \
  -e POSTGRES_USER=seu_usuario \
  -e POSTGRES_PASSWORD=sua_senha \
  -e POSTGRES_DB=conecta_inclusao \
  -p 5432:5432 \
  -d postgres:17
```

Substitua as credenciais pelos valores desejados.

### 3. Configurar o backend

Acesse a pasta do backend:

```bash
cd backend
```

Configure as propriedades de conexão com o banco de dados no arquivo `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/conecta_inclusao
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha
```

Utilize as mesmas credenciais configuradas no container PostgreSQL.

Execute o backend:

```bash
mvn spring-boot:run
```

O endereço padrão será:

```text
http://localhost:8080
```

### 4. Configurar o frontend

Em outro terminal, acesse a pasta:

```bash
cd conectainclusao-frontend
```

Instale as dependências:

```bash
npm install
```

Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

O Vite exibirá no terminal o endereço local para acessar a aplicação.

## Contribuição

Este projeto foi desenvolvido como iniciativa de aprendizado e aplicação prática de conhecimentos em desenvolvimento Full Stack.

Sugestões e contribuições são bem-vindas.

## Licença

Este projeto está disponível sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para mais informações.

---

**Desenvolvido por Fábio André Zatta**

[GitHub](https://github.com/fisiofaz)
