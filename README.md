# 💰 Sistema de Gestão Financeira (Personal Finance Web App)

Um sistema robusto para controle de finanças pessoais focado em boas práticas de engenharia de software no back-end. Desenvolvido para gerenciar receitas, despesas e fornecer um panorama claro da saúde financeira do usuário.

## 🎯 Objetivo do Projeto
Este projeto foi desenvolvido com o objetivo de aplicar e consolidar conhecimentos avançados em desenvolvimento Back-end com o ecossistema Microsoft, focando em arquitetura limpa, segurança de dados e padrões de projeto (Design Patterns).

## 🚀 Tecnologias e Arquitetura

O projeto foi construído sobre a plataforma **.NET Framework** e utiliza as seguintes tecnologias:

* **Linguagem:** C#
* **Framework Web:** ASP.NET MVC 5
* **Acesso a Dados (ORM):** Entity Framework 6 (Code-First Migrations)
* **Banco de Dados:** SQL Server / LocalDB
* **Injeção de Dependência (DI):** Ninject (Gerenciamento de ciclo de vida e inversão de controle)
* **Front-end:** Razor Pages (HTML/CSS com componentização via Partial Views)

## ⚙️ Padrões e Boas Práticas Aplicadas

* **Padrão MVC (Model-View-Controller):** Separação clara de responsabilidades entre regras de negócio, interface do usuário e controle de fluxo.
* **Injeção de Dependência (IoC):** Desacoplamento de classes utilizando o container `IKernel` do Ninject, garantindo a testabilidade e manutenção do código (ex: `InRequestScope` para otimização de memória do Contexto do Banco).
* **Padrão PRG (Post-Redirect-Get):** Implementado nos fluxos de formulários para evitar dupla submissão acidental de transações financeiras.
* **Code-First:** Modelagem do banco de dados orientada ao domínio (Domain-Driven) direto no código C#.

## 🛠️ Como executar o projeto localmente

### Pré-requisitos
* Visual Studio 2022 ou superior (com a carga de trabalho de *Desenvolvimento Web e ASP.NET* instalada).
* SQL Server Express ou LocalDB (geralmente incluso no Visual Studio).

### Passo a Passo
1. Clone este repositório:
   ```bash
   git clone [https://github.com/Arthurpereiraa/FinancasWeb-DotNetFramework.git](https://github.com/Arthurpereiraa/FinancasWeb-DotNetFramework.git)
