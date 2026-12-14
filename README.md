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

---

## 📋 Especificação de Requisitos — Módulo 02: Cadastro de Cliente (Pessoa Jurídica / Frotas)

### História de Usuário (RF-05 a RF-08)
**Como** atendente da oficina autoelétrica,  
**Quero** registrar empresas e frotas com dados básicos para orçamento inicial, exigindo dados fiscais apenas na aprovação do serviço,  
**Para** agilizar cotações corporativas e separar informações operacionais do motorista dos dados fiscais da NF-e.

### Requisitos Funcionais
* **RF-05 (Orçamento PJ — Obrigatórios `*` vermelho):** Razão Social, Contato/Responsável, Telefone/WhatsApp e E-mail (Nome Fantasia é opcional).
* **RF-06 (Veículo da Frota — Obrigatórios `*` vermelho):** Marca, Modelo, Ano, Cor e Placa. Os campos *ID Frota* e *Motorista Responsável / Apelido* são opcionais e aparecem **somente na Ordem de Serviço**, nunca na NF-e.
* **RF-07 (Dados Fiscais — Obrigatórios na aprovação/NF-e `*` azul):** CNPJ, Inscrição Estadual (IE) ou opção *Isento de IE*, e Endereço Completo (CEP, Rua, Número, Bairro, Cidade, UF).
* **RF-08 (Validações):** Validar dígitos verificadores do CNPJ e bloquear o campo de texto da IE quando *Isento de IE* estiver marcado.

### Casos de Teste Executados (CT-06 a CT-11)
* **CT-06:** Cadastro PJ válido apenas para orçamento (salva sem CNPJ e sem endereço) — 🟢 Passou
* **CT-07:** Bloqueio ao tentar salvar orçamento PJ sem Contato ou Placa — 🟢 Passou
* **CT-08:** Aprovação de serviço PJ com CNPJ válido, IE e endereço completos — 🟢 Passou
* **CT-09:** Aprovação marcando *Isento de IE* (bloqueia campo IE e libera OS) — 🟢 Passou
* **CT-10:** Bloqueio ao tentar aprovar serviço com CNPJ inválido — 🟢 Passou
* **CT-11:** Segregação de dados: *Motorista / Apelido* exibido na OS e omitido na NF-e — 🟢 Passou
Use o código com cuidado.

### Protótipo Validado — Módulo 02 (Pessoa Jurídica)
![Tela de Cadastro PJ](Layout_cadastro_cliente_pj_oficina_autoeletrica.png)
