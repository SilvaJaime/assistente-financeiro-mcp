# assistente-financeiro-mcp
# Assistente Financeiro Integrado com MCP (VoeFácil Pay)

> **Aviso de Segurança e Privacidade:** Este projeto é um protótipo educacional desenvolvido para fins de portfólio. Todos os dados financeiros, saldos, contas e transações exibidos na aplicação são **100% fictícios** (ambiente Plaid Sandbox) e **nenhuma chave de API, token ou credencial real** foi versionada neste repositório.

🔗 **Acesse o Web App Publicado:** https://balance-whisper-compass.lovable.app

---

## 1. Onde o cliente está e como o assistente funciona

* **Cenário escolhido:** O assistente financeiro está integrado diretamente dentro do aplicativo da **VoeFácil Viagens** (setor de turismo), atuando no momento exato da decisão de compra de um pacote ou passagem aérea. Em vez de o cliente sair do app para abrir o aplicativo do banco e fazer contas manualmente, ele consulta sua saúde financeira ali mesmo.
* **O que o assistente responde:**
  * Consulta de saldos disponíveis em conta corrente, reserva de viagem e fatura atual do cartão de crédito;
  * Análise estruturada em tabela dos **3 principais padrões de gasto** por categoria (Viagens, Alimentação e Transporte);
  * Recomendação prática sobre a viabilidade de compra de uma nova viagem com base na liquidez disponível;
  * Explicação técnica sobre o conceito de **Item** e consentimento no Open Finance brasileiro.
* **De onde vem cada dado (Arquitetura MCP):**
  * **Documentação Pluggy (`pluggy-docs`):** Fornece o embasamento conceitual e regulatório sobre o Open Finance no Brasil (como o ciclo de vida de um *Item*, consentimento e sincronização).
  * **Plaid Sandbox (`mcp-server-plaid`):** Fornece a estrutura de dados fictícios de contas (`/accounts/balance/get`) e transações (`/transactions/get`). *(Nota: Na convenção da Plaid, valores positivos representam saídas/débitos e, em cartões de crédito, indicam o saldo devedor da fatura atual).*
  * **Camada de IA / Aplicação:** Interpreta a pergunta em linguagem natural, aciona a ferramenta correspondente via MCP e traduz o JSON técnico em linguagem simples e visual.

---

## 2. Como configurar os servidores MCP (Pluggy e Plaid)

Para reproduzir a integração dos servidores MCP no ambiente de desenvolvimento (Claude Desktop, Cursor ou Codex):

### A. Servidor da Pluggy (Documentação Viva - Streamable HTTP)
1. Abra as configurações de servidores MCP do seu cliente de IA.
2. Adicione um servidor remoto do tipo **Streamable HTTP** apontando para:
   ```text
   https://mcp.pluggy.ai/mcp
   ```
3. Não é necessário informar chave de API para consultar a documentação pública.
4. Valide a conexão executando `/mcp` e perguntando à IA o que é um *Item* na Pluggy com citações das fontes.

### B. Servidor da Plaid (Dados Fictícios - STDIO)
1. Crie uma conta gratuita no portal de desenvolvedores da Plaid e acesse **Developers > Keys** para obter o `PLAID_CLIENT_ID` e o `PLAID_SECRET` (ambiente **Sandbox**).
2. Instale o gerenciador de pacotes Python `uv` em sua máquina.
3. Configure o servidor local do tipo **STDIO** apontando para o executável `uvx` rodando o pacote `mcp-server-plaid`, passando as credenciais exclusivamente via variáveis de ambiente locais (nunca no código-fonte):
   ```json
   {
     "mcpServers": {
       "plaid": {
         "command": "uvx",
         "args": ["mcp-server-plaid"],
         "env": {
           "PLAID_CLIENT_ID": "seu_client_id_sandbox",
           "PLAID_SECRET": "seu_secret_sandbox",
           "PLAID_ENV": "sandbox"
         }
       }
     }
   }
   ```

---

## 3. Especificação enviada ao Lovable e ajustes realizados

* **Especificação (OpenSpec):** Foi enviado ao Lovable um prompt estruturado definindo a persona do app de viagens (*VoeFácil Pay*), o painel lateral com contas Sandbox, o chat interativo com suporte a tabelas e o componente didático de **Rastro MCP** em cada resposta.
* **Ajustes pós-geração:**
  * Inclusão do banner fixo no topo da interface alertando que os dados são fictícios;
  * Explicação explícita na resposta de saldos sobre o motivo de o cartão de crédito exibir valor positivo como dívida/fatura (padrão da API da Plaid);
  * Adição de botões de perguntas rápidas na barra lateral para facilitar o teste por qualquer visitante do portfólio.

---

## 4. Melhoria Implementada

Dentre as evoluções propostas no desafio, foi implementada a **Conversão Monetária Declarada (USD → BRL)**:
* Como a Plaid Sandbox retorna os valores originalmente em Dólar Americano (`USD`), a interface realiza a conversão automática para Real Brasileiro (`BRL`) utilizando uma taxa de câmbio declarada e visível no cabeçalho e nas respostas (`US$ 1,00 = R$ 5,85`), facilitando o entendimento do usuário brasileiro.

---

## 5. Estrutura do Projeto

```text
├── src/
│   ├── App.tsx          # Interface principal, lógica do chat, dados Sandbox e Rastro MCP
│   └── main.tsx         # Ponto de entrada da aplicação React
├── index.html           # Estrutura HTML base
├── package.json         # Dependências (React, Tailwind CSS, Lucide Icons)
└── README.md            # Documentação completa do projeto
```

---

## 6. Evidências de Funcionamento


<img width="1043" height="575" alt="image" src="https://github.com/user-attachments/assets/6b8e4f2c-a353-4c35-bee3-8d94f8b01c17" />

