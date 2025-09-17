# 📱 Aplicativo de Cadastro (Room & Fragments)

## 📄 Sobre o Projeto
Este é um aplicativo Android nativo desenvolvido como um projeto de estudo para demonstrar a implementação de uma arquitetura robusta e moderna utilizando componentes do **Android Jetpack**.  

A aplicação permite o **cadastro e listagem** de duas entidades distintas (**Usuários** e **Produtos**), com todos os dados persistidos localmente no dispositivo.  

O foco principal foi seguir as melhores práticas recomendadas pelo Google, incluindo:
- Arquitetura **MVVM**
- Navegação com **Fragments**
- Persistência de dados com **Room**

---

## ✨ Funcionalidades
- ✅ **Listagem de Usuários**: Exibe todos os usuários cadastrados.  
- ✅ **Cadastro de Usuários**: Permite adicionar novos usuários ao banco de dados.  
- ✅ **Listagem de Produtos**: Exibe todos os produtos cadastrados.  
- ✅ **Cadastro de Produtos**: Permite adicionar novos produtos ao banco de dados.  
- ✅ **Persistência de Dados**: As informações salvas não são perdidas ao fechar o aplicativo.  
- ✅ **Interface Responsiva**: Layout adaptável a diferentes tamanhos de tela.  

---

## 🛠️ Tecnologias e Arquitetura
Este projeto foi construído utilizando as seguintes tecnologias e padrões:

- **Linguagem**: Kotlin  
- **Arquitetura**: MVVM (Model-View-ViewModel)  
- **Android Jetpack**:
  - **Room** → Persistência de dados local, robusta e segura  
  - **Lifecycle (ViewModel & LiveData)** → Gerenciamento do estado da UI consciente do ciclo de vida  
  - **Navigation Component** → Gerencia o fluxo de navegação entre telas de forma centralizada e visual  
  - **View Binding** → Acesso seguro e eficiente aos componentes do layout XML  
- **UI**:
  - **RecyclerView** para exibição otimizada de listas  
  - **Material Components** para um design moderno e consistente  

---

## 🚀 Como Baixar e Executar o Projeto

### Parte 1: Baixando o Código (Arquivo ZIP)
1. Acesse a página principal do repositório do projeto.  
2. Clique no botão verde **< > Code**.  
3. No menu, selecione **Download ZIP**.  
4. Salve e extraia o arquivo `.zip` em seu computador.  

### Parte 2: Abrindo e Executando no Android Studio
1. Abra o **Android Studio**.  
2. Clique em **Open** (ou vá em *File > Open*).  
3. Selecione a pasta do projeto extraído.  
4. Aguarde a sincronização do **Gradle** ser concluída.  
5. Configure um **emulador (AVD)** ou conecte um **dispositivo físico** com Depuração USB ativada.  
6. Clique no botão verde **Run 'app' (▶️)**.  

Pronto! O aplicativo será compilado e instalado no dispositivo.  

---

## 📂 Estrutura do Projeto

com.example.aplicacao
│

├── data # Camada de Dados (Modelos, DAOs, Banco de Dados)

│ ├── local

│ └── model

│

├── ui # Camada de UI (Fragments, ViewModels, Adapters)

│ ├── adapter

│ ├── product

│ └── user

│

└── MainActivity.kt # Ponto de entrada único da UI
