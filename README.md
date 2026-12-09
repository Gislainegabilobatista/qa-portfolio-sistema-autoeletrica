# 📋 Especificação de Requisitos — Módulo 01: Cadastro de Cliente (Pessoa Física)

## 1. Requisitos Funcionais (RF)
* **RF-01 (Dados do Cliente):** O sistema deve permitir o cadastro de clientes Pessoa Física contendo: `Nome*`, `CPF*`, `RG` (opcional), `Telefone/WhatsApp*` e `Endereço completo*` (`Rua*`, `Número*`, `CEP*`, `Bairro*`, `Cidade*`, `UF*`).
* **RF-02 (Dados do Veículo):** O sistema deve permitir vincular veículos ao cliente contendo: `Tipo de Veículo*`, `Marca*`, `Modelo*`, `Cor*`, `Ano*` e `Placa*`.
* **RF-03 (Múltiplos Veículos):** O sistema deve disponibilizar a opção `+` para adicionar mais de um veículo ao mesmo cadastro de cliente.
* **RF-04 (Ações do Cadastro):** A tela deve disponibilizar as funções de `Salvar`, `Alterar`, `Excluir`, `Consultar` e `Gerar OS`.

## 2. Regras de Negócio (RN)
* **RN-01 (Campos Obrigatórios):** Campos marcados com `*` são obrigatórios. O sistema deve bloquear o salvamento caso qualquer campo obrigatório esteja vazio.
* **RN-02 (Segurança na Exclusão):** A exclusão de um cadastro de cliente só pode ser concluída mediante a inserção de uma senha de autorização.
* **RN-03 (Integridade com a OS):** Não é permitido gerar uma Ordem de Serviço (OS) sem que haja um cliente previamente cadastrado e vinculado.


