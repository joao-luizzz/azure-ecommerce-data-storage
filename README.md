# 🛒 Armazenando Dados de um E-Commerce na Nuvem (Microsoft Azure)

Este repositório documenta o projeto prático e o desenho de arquitetura para a camada de persistência de dados de um E-Commerce, desenvolvido durante o bootcamp da Digital Innovation One (DIO).

> **Nota de Implementação:** Devido à ausência de uma assinatura de faturamento ativa no momento, o escopo desta entrega foca no **Desenho de Arquitetura**, **Racional de Escolha de Serviços** e **Infraestrutura como Código (IaC)**, validando os conceitos aprendidos sobre armazenamento em nuvem.

## 🎯 Objetivo do Projeto
Projetar uma infraestrutura de dados escalável, segura e de alta disponibilidade para suportar as operações de um E-Commerce (catálogo de produtos, transações de clientes e armazenamento de mídias), utilizando os serviços gerenciados da Microsoft Azure.

## 🏗️ Arquitetura de Dados Escolhida
Para atender à demanda variável de um comércio eletrônico, foi adotada uma arquitetura de dados poliglota (usando o melhor banco para cada tipo de dado):

1. **Azure SQL Database (Relacional):** * **Uso:** Gerenciamento de dados transacionais estruturados, como perfis de Clientes, Pedidos, Pagamentos e Estoque.
   * **Por que:** Garante a integridade referencial (ACID) necessária para transações financeiras.

2. **Azure Storage Account - Blob Storage (Não-estruturado):**
   * **Uso:** Armazenamento de imagens de produtos, vídeos de vitrine e geração de Notas Fiscais em PDF.
   * **Por que:** Custo baixíssimo para grande volume de arquivos e facilidade de integração com CDN para carregamento rápido das fotos no site.

3. **Azure Cosmos DB (NoSQL) - *Opcional/Avançado*:**
   * **Uso:** Catálogo de produtos com atributos dinâmicos e carrinho de compras.
   * **Por que:** Latência na casa dos milissegundos e escala global automática.

*(Local para inserir o diagrama da arquitetura de dados - você pode buscar por "Azure E-commerce Architecture" no Google Imagens)*


## ⚙️ O Processo de Implantação (Racional via CLI)
O fluxo de provisionamento lógico seguiria estes passos utilizando o Azure CLI:

1. **Criação do Grupo de Recursos:**
   `az group create --name ECommerce-Data-RG --location eastus`

2. **Provisionamento do Banco SQL:**
   `az sql server create --name ecommercesqlserver --resource-group ECommerce-Data-RG --admin-user myadmin --admin-password MySecretPassword123`
   `az sql db create --resource-group ECommerce-Data-RG --server ecommercesqlserver --name PedidosDB --service-objective S0`

3. **Criação do Storage Account (Armazenamento de Imagens):**
   `az storage account create --name ecommerceblobstore --resource-group ECommerce-Data-RG --location eastus --sku Standard_LRS`

## 💡 Insights e Aprendizados
* **Separação de Responsabilidades:** Entendi que não se deve guardar imagens de produtos dentro de bancos relacionais (SQL). O ideal é guardar a imagem no Blob Storage e salvar apenas a URL (link) da imagem no banco de dados. Isso barateia o custo e melhora a performance.
* **Segurança:** A importância de configurar firewalls no nível do banco de dados (Azure SQL) para permitir que apenas a aplicação web (App Service) acesse os dados dos clientes.
* **Resiliência:** Serviços PaaS de dados na Azure já oferecem redundância nativa (como LRS ou GRS), garantindo que os dados do e-commerce não sejam perdidos em caso de falha de hardware.

## 🚀 Possibilidades Futuras
Para evoluir esta arquitetura de dados, os próximos passos seriam: 
* Implementar o **Azure Cache for Redis** para armazenar as sessões dos usuários e o catálogo de produtos mais acessados, tirando a carga do banco SQL.
* Utilizar o **Azure Data Factory** para extrair os dados de vendas e criar dashboards de Business Intelligence (BI).
* Implementar o **Azure Cache for Redis** para armazenar as sessões dos usuários e o catálogo de produtos mais acessados, tirando a carga do banco SQL.
* Utilizar o **Azure Data Factory** para extrair os dados de vendas e criar dashboards de Business Intelligence (BI).
