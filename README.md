# 🛒 Projeto: Platzi Tech Store – 2º Ano TI

Bem-vindos à nossa **Squad de Desenvolvimento Web**! 🚀  
Neste segundo bimestre, vamos elevar o nível. Deixaremos de criar apenas galerias estáticas para construir um **E-commerce funcional** completo, utilizando as ferramentas que o mercado de trabalho exige: **React.js, Tailwind CSS e APIs Reais.**

---

## 🎯 O Desafio
O grupo deve construir uma loja virtual de tecnologia utilizando a **Platzi Fake Store API**. A aplicação deve permitir navegar entre produtos, ver detalhes, adicionar itens ao carrinho e simular um fechamento de compra.

**🔗 Documentação da API:** [https://fakeapi.platzi.com/](https://fakeapi.platzi.com/)

---

## 👥 Divisão da Squad (Funções por Componente)
Para que todos aprendam e o projeto funcione, dividiremos as responsabilidades. Cada aluno será o **Líder de Desenvolvimento** de uma parte do sistema:

| Aluno | Responsabilidade | O que deve entregar |
| :--- | :--- | :--- |
| **Dev 1** | **Página de Vitrine (Home)** | Listagem de produtos com `.map()`, filtros de categoria e layout Grid. |
| **Dev 2** | **Página de Detalhes** | Exibição de informações específicas de um produto ao clicar nele (usando o ID). |
| **Dev 3** | **Gerenciamento de Carrinho** | Listagem de itens escolhidos, botão de remover e lógica de "Carrinho Vazio". |
| **Dev 4** | **Checkout & Finalização** | Resumo da compra, cálculo do valor total e formulário de conclusão. |
| **Dev 5*** | **Global UI & Navigation** | Header, Footer, Menu lateral e integração da navegação entre as páginas. |
*\*Caso o grupo tenha 5 integrantes.*

---

## 🚀 Roteiro de Desenvolvimento (As Sprints)

### 🏁 Passo 1: Design System com Tailwind CSS
O primeiro foco é visual. O site não pode parecer "antigo".
* **Atributos essenciais:** * Layout: `grid`, `flex`, `gap`, `container`.
    * Estilo: `rounded-xl`, `shadow-md`, `bg-slate-900`.
    * Interação: `hover:scale-105 transition-all`.
* **Tarefa:** Estilizar os componentes antes de colocar a lógica. Um site bonito motiva o desenvolvimento!

### 📡 Passo 2: Consumo de API & Dinâmica
Hora de dar vida aos dados. 
* Utilizar a função `getProdutos()` fornecida no `services/api.js`.
* Renderizar os cards usando `.map()`.
* **Desafio:** Garantir que cada card tenha um link/botão que leve para a rota de detalhes usando o ID correto.

### 🧠 Passo 3: Estado Central & Lógica de Negócio
O momento mais importante: fazer a informação circular.
* **Lifting State Up:** O carrinho deve morar no `App.jsx` para que todas as páginas o enxerguem.
* **Persistência:** Salvar o array do carrinho no `localStorage` para que os dados não sumam ao atualizar a página.
* **Cálculo:** Utilizar lógica de programação para somar os preços dos produtos no checkout.

### 🌍 Passo 4: Deploy (Go Live!)
Colocar o projeto no mundo.
* Subir o código para o **GitHub** da equipe.
* Conectar o repositório à **Vercel**.
* Testar se a navegação funciona no ambiente de produção.

---

## 🛠️ O que já vem no seu Starter Kit (Template)
Para ganharmos agilidade, o professor já configurou:
1.  **React Router Dom:** Rotas `/`, `/cart`, `/product/:id` e `/checkout` prontas.
2.  **Hook `useAppNavigation`:** Para você navegar entre páginas apenas chamando uma função.
3.  **Tailwind Config:** Pronto para uso.
4.  **Estrutura de Pastas:** Mantenha a organização!

---

## 📋 Critérios de Avaliação
1.  **Funcionalidade:** O carrinho adiciona e remove itens? O total está correto?
2.  **Uso de Tailwind:** O layout é responsivo e moderno?
3.  **React Avançado:** Fez uso correto de `useState`, `useEffect` e `props`?
4.  **Trabalho em Equipe:** Os componentes conversam entre si sem quebrar o projeto?

---

> **Dica do Tech Lead (Professor):** Não tentem fazer tudo de uma vez. Primeiro façam o produto aparecer na tela. Depois façam o botão de comprar funcionar. Um passo de cada vez!

**Bora codar! 💻🔥**
