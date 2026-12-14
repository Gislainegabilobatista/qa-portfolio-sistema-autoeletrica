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

**História de Usuário (RF-05 a RF-08):**  
**Como** atendente da oficina autoelétrica,  
**Quero** cadastrar empresas e frotas com dados básicos para orçamento inicial, exigindo dados fiscais (CNPJ, Inscrição Estadual e Endereço) apenas na aprovação do serviço,  
**Para** agilizar cotações corporativas e separar informações operacionais (motorista/apelido) dos dados fiscais da NF-e.

### Requisitos Funcionais e Regras de Negócio
* **RF-05 (Dados para Orçamento - Obrigatórios `*` vermelho):** Razão Social, Nome do Contato/Responsável, Telefone/WhatsApp e E-mail (Nome Fantasia é opcional).
* **RF-06 (Veículo da Frota - Obrigatórios `*` vermelho):** Marca, Modelo, Ano, Cor e Placa. Os campos *ID Frota* e *Motorista Responsável / Apelido* são opcionais e exibidos **apenas na Ordem de Serviço**, nunca na Nota Fiscal.
* **RF-07 (Dados Fiscais - Obrigatórios apenas na aprovação/NF-e `*` azul):** CNPJ, Inscrição Estadual (IE) ou opção *Isento de IE*, e Endereço Completo (CEP, Rua, Número, Bairro, Cidade, UF).
* **RF-08 (Validações):** O sistema deve validar os dígitos verificadores do CNPJ e bloquear o campo de texto da Inscrição Estadual caso a opção *Isento de IE* seja marcada.

### Protótipo Validado — Módulo 02 (Pessoa Jurídica)
![Tela de Cadastro PJ](Layout_cadastro_cliente_oficina_autoeletrica_pj.png)

### Cenários e Casos de Teste (CT-06 a CT-11)

| ID | Cenário de Teste | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- |
| **CT-06** | Cadastro PJ válido apenas para orçamento | Salva pré-cadastro sem exigir CNPJ e endereço | 🟢 Passou |
| **CT-07** | Tentativa de salvar orçamento PJ sem Contato ou Placa | Bloqueia salvamento e alerta campo obrigatório | 🟢 Passou |
| **CT-08** | Aprovação de serviço PJ com CNPJ válido e IE | Libera Ordem de Serviço e emissão de NF-e | 🟢 Passou |
| **CT-09** | Aprovação marcando "Isento de IE" | Bloqueia campo de IE e permite aprovar o serviço | 🟢 Passou |
| **CT-10** | Aprovação com CNPJ inválido | Bloqueia aprovação e alerta erro nos dígitos verificadores | 🟢 Passou |
| **CT-11** | Segregação operacional vs. fiscal (Motorista/Apelido) | Exibe motorista/apelido na OS, mas omite na NF-e | 🟢 Passou |
