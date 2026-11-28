Adota Pet — Plataforma Web para Adoção de Animais

<p align="center">
  **Conectando animais resgatados a novos lares.**
</p>

O Adota Pet é uma plataforma web desenvolvida com o objetivo de facilitar e incentivar a adoção responsável de animais resgatados. O sistema conecta ONGs, protetores independentes e pessoas interessadas em adotar, oferecendo um ambiente digital para divulgação de animais, gerenciamento de cadastros e acompanhamento de processos de adoção.

O projeto foi desenvolvido como parte de uma atividade acadêmica de extensão do curso de Engenharia de Software, buscando aplicar conhecimentos de desenvolvimento web, modelagem de sistemas, banco de dados e segurança da informação em uma solução com impacto social.

* Objetivos do projeto

Facilitar o acesso a animais disponíveis para adoção.

Oferecer às ONGs e protetores uma plataforma para divulgação e gerenciamento dos animais resgatados.

Permitir que interessados encontrem animais de acordo com suas preferências.

Digitalizar o processo de candidatura para adoção.

Promover a adoção responsável e contribuir para a redução do abandono de animais.

* Funcionalidades

* Cadastro e autenticação

Cadastro de usuários interessados em adotar.

Cadastro de ONGs.

Login e autenticação de usuários.

Autenticação utilizando JWT.

Controle de acesso conforme o tipo de usuário.

* Vitrine de animais

Listagem pública de animais disponíveis para adoção.

Visualização dos detalhes de cada animal.

Filtros para facilitar a busca.

Exibição de informações como espécie, idade, porte e sexo.

Divulgação de fotos dos animais.

* Processo de adoção

Preenchimento de formulário de interesse em adoção.

Questionário com perguntas voltadas à avaliação do interessado.

Envio de candidaturas para adoção.

Acompanhamento dos formulários enviados.

Aprovação ou reprovação de candidaturas pelas ONGs.

Atualização do status do processo de adoção.

* Painel das ONGs

Gerenciamento dos animais cadastrados.

Cadastro e edição de animais.

Gerenciamento das candidaturas recebidas.

Atualização da situação dos animais.

Edição das informações institucionais da ONG.

Gerenciamento de foto e descrição do perfil.

* Painel do adotante

Visualização e edição dos dados pessoais.

Acompanhamento dos formulários enviados.

Consulta das candidaturas realizadas.

Gerenciamento das informações do próprio perfil.

* Tecnologias utilizadas

* Backend

-Java — Linguagem de programação.

-Spring Boot — Desenvolvimento da API REST.

-Spring Security — Autenticação e autorização.

-JWT (JSON Web Token) — Autenticação baseada em tokens.

-Spring Data JPA / Hibernate — Persistência e mapeamento objeto-relacional.

-MySQL — Banco de dados relacional.

-Lombok — Redução de código repetitivo.

* Frontend

-React — Construção da interface.

-TypeScript — Tipagem estática.

-Vite — Ferramenta de desenvolvimento e build.

-Tailwind CSS — Estilização da interface.

-Axios — Comunicação com a API REST.

* Ferramentas e serviços

-Git e GitHub — Versionamento e hospedagem do código.

-Postman — Testes e validação dos endpoints.

-MySQL Workbench — Administração do banco de dados.

-Figma — Prototipação das interfaces.

-Vercel — Hospedagem do frontend.

-Render — Hospedagem do backend.

-Aiven — Hospedagem do banco de dados.

* Arquitetura do sistema

O projeto utiliza uma arquitetura cliente-servidor, separando a aplicação frontend da API backend.

Frontend (React + TypeScript)

Responsável pela interface gráfica, navegação, formulários e interação dos usuários com a plataforma.

Backend (Java + Spring Boot)

Responsável pelas regras de negócio, autenticação, autorização, processamento das solicitações e comunicação com o banco de dados.

Banco de dados (MySQL)

Responsável pelo armazenamento das informações dos usuários, ONGs, animais e processos de adoção.

O frontend realiza requisições HTTP para a API REST, que processa as operações e retorna os dados necessários para a interface.

* Segurança

A aplicação conta com mecanismos de segurança para proteger os dados e controlar o acesso às funcionalidades:

Autenticação utilizando JWT.

Senhas armazenadas com hash BCrypt.

Spring Security para gerenciamento de autenticação e autorização.

Controle de permissões de acordo com o tipo de usuário.

Proteção de rotas e endpoints.

Configuração de CORS para comunicação entre frontend e backend.

* Testes

Foram realizados testes automatizados para validar o funcionamento das funcionalidades implementadas.

Resultado registrado em setembro de 2026:

24 testes executados.

24 testes aprovados.

Nenhuma falha registrada.

Também foram realizados testes manuais utilizando Postman e validações dos fluxos principais da aplicação.

* Execução local

Para executar o projeto localmente, é necessário ter instalado:

Java (versão compatível com a configuração do projeto).

Maven.

Node.js e npm.

MySQL.

1. Clone o repositório

git clone URL_DO_REPOSITORIO
cd AdotaPet

2. Configure o banco de dados

Crie um banco de dados MySQL para a aplicação e configure as credenciais de acesso no arquivo de configuração do Spring Boot (application.properties ou application.yml).

Configure também as demais propriedades necessárias para execução, incluindo a chave secreta JWT.

3. Execute o backend

Acesse a pasta do backend e execute:

./mvnw spring-boot:run

No Windows, também é possível utilizar:

mvnw.cmd spring-boot:run

4. Execute o frontend

Acesse a pasta do frontend e instale as dependências:

npm install

Em seguida, inicie o servidor de desenvolvimento:

npm run dev

O Vite disponibilizará o endereço local para acessar a aplicação pelo navegador.

Observação: Os caminhos das pastas e as configurações de ambiente devem corresponder à organização atual do repositório.

* Publicação

O projeto foi desenvolvido com aplicações e serviços hospedados separadamente:

Frontend: Vercel.

Backend: Render.

Banco de dados: Aiven.

Essa separação permite que cada parte do sistema seja mantida e publicada de maneira independente.

* Contexto acadêmico

O Adota Pet foi desenvolvido como um projeto de extensão universitária do curso de Engenharia de Software.

Além de aplicar conhecimentos técnicos adquiridos durante a graduação, o projeto busca contribuir com uma questão social importante: a necessidade de incentivar a adoção responsável e ampliar a visibilidade de animais resgatados que procuram um novo lar.

A plataforma representa a aplicação prática de conceitos de engenharia de software, desenvolvimento full stack, modelagem de dados, segurança, testes e implantação de sistemas.

* Contribuição

Sugestões e contribuições para a melhoria do projeto são bem-vindas.

Caso queira contribuir:

Faça um fork do repositório.

Crie uma branch para sua alteração.

Realize as modificações.

Envie um Pull Request descrevendo as melhorias.

👨‍💻 Desenvolvedor

Projeto desenvolvido por Luis Filipe Anklan Resende, estudante de Engenharia de Software.

<p align="center">
  🐾 **Adota Pet — Todo animal merece um lar cheio de amor!** 💙
</p>
