# 🧩 Disciplina UML — Modelagem de Sistemas Orientados a Objetos

Este repositório reúne as atividades desenvolvidas ao longo da disciplina **UML (Unified Modeling Language)**, parte do curso de **Pós-Graduação em Tecnologia Java**.  

A disciplina tem como objetivo capacitar o aluno a **analisar, projetar e documentar sistemas de software orientados a objetos**, utilizando os principais **diagramas UML** e boas práticas de modelagem.

---

## 🧠 Conceitos-chave

- **Análise e levantamento de requisitos:** identificação de atores, casos de uso e funcionalidades.  
- **Modelagem orientada a objetos:** representação de classes, objetos, atributos, métodos e relacionamentos.  
- **Principais diagramas UML:**
  - 📘 **Diagrama de Casos de Uso:** mostra as interações entre usuários (atores) e o sistema.  
  - 🧱 **Diagrama de Classes:** estrutura principal do sistema (entidades, heranças e associações).  
  - 🔁 **Diagrama de Sequência:** fluxo de mensagens e chamadas entre objetos em um cenário.  
  - ⚙️ **Diagrama de Atividades:** fluxo de ações e decisões de um processo.  
  - 📦 **Diagrama de Pacotes:** organização lógica e modular do sistema.  
- **Relacionamentos UML:** associação, agregação, composição, herança e dependência.  
- **Boas práticas de modelagem:** coesão, baixo acoplamento, clareza visual e consistência entre diagramas.

---

## 🛠️ Ferramentas utilizadas

| Ferramenta | Descrição |
|-------------|------------|
| 🧭 **Astah UML** | Ferramenta de modelagem utilizada em todas as atividades |
| ☕ **Java (conceitual)** | Linguagem de apoio para mapeamento de classes |
| 🧾 **PlantUML / Mermaid** | Alternativas textuais opcionais para documentação de diagramas |

---

## 📚 Atividades da Disciplina UML

### 1️⃣ Identificação de Atores e Casos de Uso
**Resumo:**  
Análise de requisitos e definição dos **atores** (usuários e sistemas externos) e **casos de uso** que representam as interações principais.  

**Exemplo prático:**  
Modelagem de um sistema de biblioteca com casos como *Cadastrar Livro*, *Emprestar Livro*, *Registrar Devolução*.

---

### 2️⃣ Criação do Diagrama de Casos de Uso
**Resumo:**  
Representação visual dos **casos de uso e seus relacionamentos** (`include`, `extend`).  

**Exemplo prático:**  
Casos de uso de um sistema de vendas com *Realizar Pedido*, *Emitir Nota Fiscal* e *Gerar Pagamento*.

---

### 3️⃣ Diagrama de Classes
**Resumo:**  
Modelagem das **classes principais**, atributos, métodos e relacionamentos (`associação`, `herança`, `composição`).  

**Exemplo prático:**  
Classes `Cliente`, `Pedido`, `Produto`, `ItemPedido` e seus relacionamentos.

---

### 4️⃣ Diagrama de Objetos
**Resumo:**  
Visualização de **instâncias concretas** das classes em um cenário de execução.  

**Exemplo prático:**  
`cliente1:Cliente`, `pedido1:Pedido`, `produtoA:Produto`.

---

### 5️⃣ Diagrama de Sequência
**Resumo:**  
Modelagem da **troca de mensagens** entre objetos para representar o fluxo de execução de um caso de uso.  

**Exemplo prático:**  
Fluxo *Registrar Venda*: `Cliente → Sistema → Pedido → Pagamento`.

---

### 6️⃣ Diagrama de Atividades
**Resumo:**  
Representação do **fluxo de controle e decisões** dentro de um processo.  

**Exemplo prático:**  
Fluxo *Cadastro de Usuário*: preencher dados → validar informações → salvar no banco → exibir confirmação.

---

### 7️⃣ Diagrama de Pacotes
**Resumo:**  
Organização das classes e componentes em **módulos lógicos**.  

**Exemplo prático:**  
Pacotes `model`, `controller`, `repository`, `service`.

---

### 8️⃣ Atividade Final — Modelo UML Completo
**Resumo:**  
Integração de todos os diagramas em um modelo único e consistente.  
- Casos de uso conectados a classes e fluxos de sequência.  
- Diagrama de classes com relacionamentos e pacotes.  
- Coerência entre análise e projeto.  

**Exemplo prático:**  
Modelagem completa de um sistema de pedidos, desde a análise de requisitos até a estrutura de classes implementáveis.

---

## 🧾 Resumo Final

> Todas as atividades foram desenvolvidas com o **Astah UML**, consolidando a prática de modelagem de sistemas orientados a objetos.  
> Ao final da disciplina, o aluno é capaz de transformar **requisitos de negócio em modelos técnicos precisos**, conectando a análise de sistemas à implementação Java, servindo como base para frameworks e arquitetura corporativa.

---
