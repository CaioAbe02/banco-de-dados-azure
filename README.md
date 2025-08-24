# Desafio DIO: Criação de um Banco de Dados SQL no Azure

## 1. Introdução

Este projeto faz parte do Lab "Tipos de Serviço de Nuvem" da GFT Start #7 .NET. O objetivo foi aplicar os conceitos de Platform as a Service (PaaS) através da criação e configuração de uma instância de Banco de Dados SQL na Microsoft Azure. O foco foi documentar o processo técnico, destacando as principais configurações e aprendizados.

## 2. Processo de Criação do Banco de Dados SQL

Os passos a seguir detalham a criação de um Banco de Dados SQL no Portal do Azure.

### Passo 1: Configurações Básicas

* **Grupo de Recursos:** `rg-dio-lab-sql`
* **Nome do Banco de Dados:** `sqldb-gft-desafio-01`
* **Servidor:** Um novo servidor foi criado com o nome `sqlsrv-gft-dotnet-2025`, que precisa ser globalmente único.
    * **Nome de logon do administrador:** `diotestadmin`
    * **Localização:** `(Brazil) South`

### Passo 2: Computação e Armazenamento

* **Modelo de Compra:** `vCore`
* **Nível de Serviço:** `Uso Geral (General Purpose)` com a camada de computação `Serverless`, ideal para cargas de trabalho com pausas de inatividade, economizando custos.
* **Redundância do Armazenamento:** `Zone-redundant storage (ZRS)`

### Passo 3: Configurações de Rede

* **Método de Conectividade:** `Ponto de extremidade público`
* **Regras de Firewall:**
    * A opção "Permitir que os serviços e recursos do Azure acessem este servidor" foi marcada como **Sim**.
    * A opção "Adicionar o endereço IP do cliente atual" foi marcada como **Sim**, criando uma regra para que minha máquina pudesse se conectar ao banco de dados.

### Passo 4: Revisão e Criação

* Antes de finalizar, a tela de revisão foi utilizada para validar todas as configurações. O custo mensal estimado foi analisado, confirmando os benefícios do modelo Serverless para um ambiente de laboratório com uso intermitente.

### Passo 5: Verificação e Acesso

* Após a criação, o banco de dados foi acessado através do **Editor de Consultas (Query Editor)** no portal do Azure.
* As credenciais do usuário `diotestadmin` foram usadas para autenticar e executar a consulta de teste `SELECT DB_NAME();`, que retornou `sqldb-gft-desafio-01`, confirmando que a conexão foi bem-sucedida.

## 3. Conclusão e Reflexões

Este laboratório prático foi essencial para entender o modelo PaaS na prática. Ao contrário de uma VM (IaaS), onde eu seria responsável por gerenciar o sistema operacional, no Banco de Dados SQL do Azure a Microsoft gerencia toda a infraestrutura subjacente. Meu foco foi apenas na configuração, segurança e, claro, nos dados. Documentar o processo ajudou a solidificar conceitos como regras de firewall e níveis de serviço, que são cruciais para a otimização de custos e desempenho na nuvem.

---