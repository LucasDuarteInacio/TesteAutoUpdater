# GarageERP

Sistema de Gestão para Oficinas Mecânicas

## 🚀 Funcionalidades

- **👥 Gestão de Clientes**: Cadastro e controle de clientes (pessoas físicas e jurídicas)
- **🚗 Gestão de Veículos**: Controle dos veículos dos clientes
- **🛍️ Gestão de Produtos**: Cadastro de peças e produtos com categorias
- **📦 Gestão de Fornecedores**: Controle de fornecedores
- **🔧 Gestão de Serviços**: Cadastro de serviços oferecidos
- **📊 Controle de Estoque**: Entrada, saída e controle de produtos
- **💰 Gestão de Vendas**: Controle de vendas de produtos e serviços
- **🌱 Seed de Dados**: Sistema para popular o banco com dados de exemplo

## 📋 Funcionalidades a serem adicionadas:

- Validar quantidade mínima de estoque (quando o estoque estiver abaixo da quantidade mínima configurada para o produto deve se enviar uma notificação lembrando de repor o estoque)

## 🗄️ Banco de Dados

O sistema utiliza PouchDB (IndexedDB) para armazenamento local dos dados. Cada módulo possui seu próprio banco:

- `customers_db`: Clientes
- `products_db`: Produtos
- `suppliers`: Fornecedores
- `vehicle_db`: Veículos
- `stocks`: Estoque
- `sales`: Vendas
- Serviços (dados mockados temporariamente)

## 🌱 Seed de Dados

Para facilitar testes e demonstrações, o sistema inclui um seeder automático que popula todos os bancos com dados de exemplo.

### Como usar:

1. **Interface Gráfica**: Acesse a página inicial e use os botões de "Popular Banco de Dados" e "Limpar Dados"
2. **Console**: Execute `seedAllData()` ou `clearAllData()` no console do navegador
3. **Programático**: Use o `DataSeederService` em seus componentes

### Dados incluídos:
- 5 clientes (pessoas físicas e jurídicas)
- 4 fornecedores
- 8 produtos (óleos, filtros, freios, etc.)
- 6 veículos
- 8 serviços
- Registros de estoque para todos os produtos
- 3 vendas de exemplo

Veja a documentação completa em [DATABASE_SEEDING.md](./DATABASE_SEEDING.md)

## 🛠️ Tecnologias

- **Frontend**: Angular 17
- **Banco de Dados**: PouchDB (IndexedDB)
- **UI Components**: PrimeNG
- **Estilização**: CSS3 com design responsivo

## 📁 Estrutura do Projeto

```
src/
├── app/
│   ├── core/
│   │   ├── components/     # Componentes reutilizáveis
│   │   ├── database/       # Serviços de banco de dados
│   │   ├── model/          # Modelos de dados
│   │   ├── service/        # Serviços core
│   │   └── utils/          # Utilitários
│   └── modules/
│       ├── customer/       # Módulo de clientes
│       ├── product/        # Módulo de produtos
│       ├── supplier/       # Módulo de fornecedores
│       ├── vehicle/        # Módulo de veículos
│       ├── service/        # Módulo de serviços
│       ├── stock/          # Módulo de estoque
│       └── sale/           # Módulo de vendas
```

## 🚀 Como Executar

1. Clone o repositório
2. Instale as dependências: `npm install`
3. Execute o projeto: `npm start`
4. Acesse: `http://localhost:4200`

## 📖 Documentação

- [Seed de Dados](./DATABASE_SEEDING.md) - Como usar o sistema de seed
- [Estrutura de Dados](./src/app/core/model/) - Modelos e entidades
- [Serviços de Banco](./src/app/core/database/) - Configuração do PouchDB

