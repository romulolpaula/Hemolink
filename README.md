# Projeto Hemolink

## Objetivo
O projeto **Hemolink**, desenvolvido como projeto pessoal durante a faculdade, teve como objetivo criar um **sistema de doações de sangue**. A aplicação permite o **registro e gerenciamento de doadores, hospitais e agendamentos de doações**, proporcionando prática em **C# e Banco de Dados (CRUD)**, além de consolidar conhecimentos em programação orientada a objetos e manipulação de dados.

## Tecnologias Utilizadas

- **Linguagens**:
  - **C#**: Para desenvolvimento da aplicação e lógica de negócio.
- **Banco de Dados**:
  - **SQL Server / MySQL**: Para armazenar informações de doadores, hospitais e agendamentos.
- **Interface**:
  - **Windows Forms**: Para construção de telas e interação com o usuário.

## O que foi Abordado

1. **Gerenciamento de Dados**:
   - Implementação completa de **CRUD** para doadores, hospitais e agendamentos.
2. **Objetos Compostas**:
   - Uso de objetos compostos para relacionar entidades, como vincular doadores a hospitais ou agendamentos.
3. **Interface Gráfica**:
   - Criação de telas intuitivas com Windows Forms, incluindo botões, formulários e DataGridViews para visualização e edição de informações.
4. **Validações e Boas Práticas**:
   - Implementação de validações nos formulários (ex.: CPF, e-mail, datas) para garantir integridade dos dados.

## Estrutura do Projeto

- `FrmDoadores.cs` / `FrmHospitais.cs` / `FrmAgendamentos.cs`: Telas para gerenciamento das entidades.  
- `Doadores.cs`, `Hospitais.cs`, `Agendamentos.cs`: Classes do modelo com encapsulamento e métodos de acesso.  
- `DoadoresDAO.cs`, `HospitaisDAO.cs`, `AgendamentosDAO.cs`: Classes de acesso ao banco, implementando métodos CRUD e consultas.  
- `Program.cs`: Arquivo principal para inicialização da aplicação.

- ## Colaboradores

Este projeto foi desenvolvido de forma colaborativa.  
Agradecimentos especiais a:  

- **Mariah Cesar** – colaboração no desenvolvimento e implementação das funcionalidades.

## Resultado Final

| Interface do Hemolink |
|:--------------------:|
| <img src="https://i.imgur.com/ZJfThZG.jpeg" alt="Interface Hemolink" width="600" /> |
