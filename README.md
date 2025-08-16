# 📊 Modelo Conceitual - Sistema de Ordem de Serviço (Oficina)

Este repositório contém o **modelo conceitual** de banco de dados para um sistema de **oficina mecânica**, cujo objetivo é gerenciar clientes, veículos, ordens de serviço, equipes, mecânicos, peças, serviços e mão de obra.

---

## 📌 Diagrama ER (conceitual)

O diagrama abaixo resume o modelo. Ele está disponível em alta resolução no arquivo `oficina.png`.

![Diagrama ER - Oficina](./oficina.png)

---

## 🧭 Visão Geral do Domínio

- **Cliente**: armazena dados de clientes (PF ou PJ), como `nome`, `CPF/CNPJ`, `telefone`, `e-mail` e `endereço`.  
- **Veículo**: vinculado a um cliente, com dados de `placa`, `marca`, `modelo`, `ano` e `cor`.  
- **Ordem de Serviço (OS)**: entidade principal que contém informações como `número`, `datas de emissão/entrega/conclusão`, `status`, `valor total` e vínculos com cliente, veículo e equipe responsável.  
- **Equipe**: grupos de mecânicos que atuam nas ordens de serviço.  
  - **Equipe_has_Mecânico**: relacionamento que define quais mecânicos pertencem a quais equipes.  
- **Mecânico**: profissionais da oficina, com `código`, `nome`, `endereço` e `especialidade`.  
- **Peça**: catálogo de peças disponíveis, com `código`, `descrição`, `valor unitário`, `peso` e `fornecedor`.  
  - **OS Peça**: peças utilizadas em cada ordem de serviço, com `quantidade` e `valor da peça`.  
- **Tipo de Serviço**: serviços oferecidos pela oficina, com `descrição` e `duração padrão`.  
- **Tabela de Mão de Obra**: tabela de referência com `especialidade`, `valor por hora` e período de vigência.  
- **OS Serviço**: associação entre ordens de serviço e tipos de serviço executados, registrando `quantidade de horas` e `valor da mão de obra`.

---

## 🔗 Cardinalidades e Decisões de Modelagem

- **Cliente ↔ Veículo**: um cliente pode possuir vários veículos, mas cada veículo pertence a apenas um cliente.  
- **Cliente ↔ Ordem de Serviço**: um cliente pode abrir várias OS.  
- **Veículo ↔ Ordem de Serviço**: um veículo pode ter várias OS ao longo do tempo.  
- **Ordem de Serviço ↔ Equipe**: uma OS é atendida por uma equipe.  
- **Equipe ↔ Mecânico**: relação **N:N** representada por **Equipe_has_Mecânico**.  
- **Ordem de Serviço ↔ Peça**: relação **N:N** via **OS Peça**, registrando quantidade e valor.  
- **Ordem de Serviço ↔ Serviço**: relação **N:N** via **OS Serviço**, com quantidade de horas e custo de mão de obra.  
- **Tipo de Serviço ↔ Tabela de Mão de Obra**: um serviço está vinculado a uma especialidade da tabela vigente.  

---

## 🔑 Chaves e Atributos (Resumo)

- Todas as entidades possuem **chave primária** (`IdCliente`, `IdVeiculo`, `IdOS`, `IdEquipe`, etc.).  
- Relacionamentos associativos trazem as respectivas **chaves estrangeiras** (ex.: `Ordem_de_servico_IdOS`, `Equipe_IdEquipe`).  
- Alguns atributos adicionais garantem detalhamento, como `status`, `quantidade`, `valor`, `datas` e `especialidade`.

---

## 📂 Estrutura do Repositório

```
.
├── README.md          # Este arquivo (descrição conceitual)
└── oficina.png        # Diagrama ER em alta resolução
```

---

## 📝 Observações

- O modelo segue o padrão do desafio de projeto no GitHub [valladaofabricio/ordem_de_servico](https://github.com/valladaofabricio/ordem_de_servico).  
- A nomenclatura foi mantida em português para facilitar a leitura.  
- Este modelo conceitual pode servir de base para derivar o **modelo lógico** (DDL em SQL).  
