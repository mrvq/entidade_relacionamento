# 🚗 Sistema de Controle de Ordens de Serviço — Oficina Mecânica

## 📘 Descrição do Projeto
Este projeto apresenta o **esquema conceitual** de um sistema para gerenciamento de ordens de serviço em uma **oficina mecânica**.  
O objetivo é permitir o **controle completo de clientes, veículos, equipes, serviços e peças utilizadas** nas ordens de serviço.

---

## 🧩 Estrutura Conceitual

### Entidades Principais
- **Cliente:** responsável por um ou mais veículos.
- **Veículo:** objeto do serviço, vinculado a um cliente.
- **Equipe:** grupo responsável pela execução dos serviços.
- **Mecânico:** integrante de uma equipe, com especialidade definida.
- **Ordem de Serviço (OS):** documento que registra os serviços e peças aplicados em um veículo.
- **Serviço:** item de mão de obra, com valor de referência.
- **Peça:** item físico utilizado durante o serviço.

---

## 🔗 Relacionamentos
- Um **cliente** possui **vários veículos**  
- Um **veículo** possui **várias ordens de serviço**  
- Uma **ordem de serviço** é executada por **uma equipe**  
- Uma **equipe** é composta por **vários mecânicos**  
- Uma **ordem de serviço** contém **vários serviços** e **várias peças**  

---

## 🧮 Cálculo de Valor da OS
O valor total da OS é composto por:
- **Soma dos valores de mão de obra** (baseados na tabela de referência de serviços)  
- **Soma dos valores das peças utilizadas**

---

## ⚙️ Suposições e Decisões de Projeto
- A tabela de referência de mão de obra é representada pela entidade **SERVIÇO**.  
- A relação entre **OS** e **SERVIÇO**, assim como entre **OS** e **PEÇA**, é do tipo **M:N**.  
- O **status da OS** indica o estágio atual: *Aberta, Em Execução, Concluída, Cancelada*.  
- O valor total da OS é calculado a partir dos subtotais das tabelas associativas.

---

## 🧠 Próximos Passos
- Criar o modelo lógico (MER → Modelo Relacional)
- Implementar em um SGBD (ex: MySQL ou SQLite)
- Criar API de integração para CRUD de OS

---

## 🖼️ Diagrama Conceitual (MER)

![](diagrama_oficina.png)
