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

### Protótipo Validado — Módulo 01 (Pessoa Física)
![Tela de Cadastro PF](Layout_cadastro_cliente_oficina_autoeletrica.png)

### Cenários e Casos de Teste (CT)
* **CT-01:** Cadastro PF válido apenas para orçamento (salva apenas com os campos obrigatórios `*` vermelho preenchidos) — 🟢 Passou
* **CT-02:** Bloqueio ao tentar salvar orçamento PF sem campo obrigatório (ex: *Placa* ou *Telefone* em branco) — 🟢 Passou
* **CT-03:** Aprovação de serviço PF com dados fiscais e endereço completos (`*` azul preenchidos) — 🟢 Passou
* **CT-04:** Bloqueio ao tentar aprovar serviço PF sem CPF ou Endereço preenchidos — 🟢 Passou
* **CT-05:** Cadastro PF completo deixando o campo opcional *RG* em branco (deve salvar normalmente) — 🟢 Passou
---

## 📋 Especificação de Requisitos — Módulo 02: Cadastro de Cliente (Pessoa Jurídica / Frotas)

### História de Usuário
**Como** atendente da oficina autoelétrica,  
**Quero** registrar empresas e frotas com dados básicos para orçamento inicial, exigindo dados fiscais apenas na aprovação do serviço,  
**Para** agilizar cotações corporativas e separar informações operacionais do motorista dos dados fiscais da NF-e.

### Requisitos Funcionais (RF)
* **RF-05 (Dados da Empresa para Orçamento):** O sistema deve permitir o pré-cadastro rápido exigindo apenas *Razão Social*, *Contato/Responsável da Empresa*, *Telefone/WhatsApp* e *E-mail* (*Nome Fantasia* é opcional).
* **RF-06 (Veículos da Frota e Múltiplos Vínculos):** O sistema deve exigir *Marca*, *Modelo*, *Ano*, *Cor* e *Placa* para cada veículo, permitindo os campos opcionais *ID Frota*, *Motorista Responsável / Apelido* e *Telefone do Motorista*. Deve disponibilizar o botão `+ Adicionar Veículo` para vincular múltiplos veículos ao mesmo CNPJ.
* **RF-07 (Dados Fiscais para Aprovação/NF-e):** O sistema deve exigir *CNPJ*, *Inscrição Estadual (IE)* (ou opção *Isento de IE*) e *Endereço Completo* (CEP, Rua, Número, Bairro, Cidade, UF) para liberar a Ordem de Serviço e a Nota Fiscal.
  
### Regras de Negócio (RN)
* **RN-04 (Segregação Operacional vs. Fiscal):** O campo *Motorista Responsável / Apelido* deve ser exibido exclusivamente na Ordem de Serviço e no orçamento interno, nunca sendo enviado para a Nota Fiscal Eletrônica (NF-e).
* **RN-05 (Isenção de Inscrição Estadual):** Ao marcar a opção *Isento de IE*, o sistema deve bloquear automaticamente o campo de texto da Inscrição Estadual e permitir a aprovação da OS.
* **RN-06 (Validação de CNPJ):** O sistema deve validar o formato e os dígitos verificadores do CNPJ antes de concluir a aprovação fiscal.

### Protótipo Validado (Layout PJ)
![Tela de Cadastro PJ](Layout_cadastro_cliente_oficina_autoeletrica_pj.png)

### Cenários e Casos de Teste (CT)
* **CT-06:** Cadastro PJ válido apenas para orçamento (salva sem CNPJ e sem endereço) — 🟢 Passou
* **CT-07:** Bloqueio ao tentar salvar orçamento PJ sem Contato ou Placa — 🟢 Passou
* **CT-08:** Aprovação de serviço PJ com CNPJ válido, IE e endereço completos — 🟢 Passou
* **CT-09:** Aprovação marcando *Isento de IE* (bloqueia campo IE e libera OS) — 🟢 Passou
* **CT-10:** Bloqueio ao tentar aprovar serviço com CNPJ inválido — 🟢 Passou
* **CT-11:** Segregação de dados: *Motorista / Apelido* exibido na OS e omitido na NF-e — 🟢 Passou
* **CT-12:** Adicionar múltiplos veículos (ex: 3 caminhões com placas e motoristas/apelidos distintos) dentro de um único cadastro de CNPJ — 🟢 Passou
